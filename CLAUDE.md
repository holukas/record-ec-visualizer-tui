# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

A terminal UI (Textual) that plots the data acquired by **rECorD** (*Robust
Eddy Covariance Data Acquisition*) in real time. rECorD is the eddy covariance
raw data logger developed at ETH Zurich (Grassland Sciences). This repo does
**not** log data; it only consumes what rECorD already broadcasts.

Stack: Python 3.11+, uv, hatchling, textual + rich, pytest + ruff. Development
happens on 3.12 (`.python-version`), but **the supported floor is 3.11 and
should stay there**: the logging hosts this is deployed to run Debian, which
ships 3.11, and a higher floor would force a second interpreter onto a machine
that is there to do acquisition. 3.11 is also the lower limit, because the site
config is read with `tomllib`. Both ends of the range are tested.

## Architecture

**Simulated and live data must travel the same path**, so that connecting to a
real site is a change of source and nothing else.

```
simulator.py ─┐
              ├─> sources.py ──> (stream_name, payload_bytes) ──> codec.py ──> model.py ──> tui/
multicast  ───┘
```

| Module | Responsibility |
|---|---|
| `codec.py` | `LineAssembler`, the two decoders, `mean(stdev)` / buffer-fill parsing, and `VariableMap` (rECorD's `var_map`, reimplemented) |
| `simulator.py` | `RecordSimulator` — emits rECorD-format **bytes**, not objects |
| `sources.py` | `simulated_lines()` / `multicast_lines()`, both yielding `(stream, line)` |
| `model.py` | `SeriesBuffer`, `StreamHealth`, `LiveState` — rolling state, no I/O |
| `game.py` | `PuffDetector` / `EddyDerby` — the Eddy Derby's scoring and turns, no I/O |
| `tui/plot.py` | `render_braille_plot()` → `rich.text.Text`, same shape as bico's |
| `tui/derby.py` | The Eddy Derby screen |
| `tui/app.py` | The Textual app; knows only about an async iterator of lines |

Rules that keep the two paths identical:

- **The simulator must produce real wire bytes.** If it yielded dicts instead, a
  format mistake would stay hidden until the first real connection. Its tests
  assert on the bytes, including that a sonicshow payload is *not* valid JSON.
- **Stream names are the routing key**: `"sonicshow"` and `"ga:<analyzer>"`.
  The app dispatches to the right decoder by name.
- **The simulator is opt-in, behind `--demo`.** Simulated and live data are
  indistinguishable downstream, so a simulated default would let the bare
  command on the logging host display invented numbers. Without `--demo` the CLI
  expects a live site and errors if given no addresses; options belonging to the
  source that was not selected are rejected rather than ignored, so a mistyped
  address cannot turn into a demo run.
- **No multicast group or port is defaulted anywhere in the package.** They are
  CLI arguments, or read from the site's `record.toml` via `--record-config`.
- `sources.open_multicast_socket` has to work on Linux and on Windows. Linux
  binds to the group address and sets `SO_REUSEPORT`; Windows has no
  `SO_REUSEPORT` and must bind to the wildcard address. It is covered by a real
  loopback round-trip test in `tests/test_sources.py`.

The gas analyzer path applies the site's `var_map`, so the plotted variable is
named the way the site names it (`CO2` for a mixing ratio in umol mol-1). Its
**unit is read from the config too**, out of `[datafile]`'s parallel
`variables` / `units` lists, and the header prints nothing when the config
cannot answer. The unit used to be the literal `umol mol-1`, which is right for
a CO2 mixing ratio and wrong for everything else an analyzer carries — the same
`var_map` offers cell temperature, pressure, flow rate and a diagnostic code,
and a live display must not put a confident label under a number it cannot
vouch for. The
sonic `var_map` is applied to sonicshow's *raw* keys, which is how `Wc1/Wc2/Wc3`
get displayed as `U/V/W`.

When the analyzer panel has nothing to draw but records are arriving, it names
the variables the `var_map` produces (`_gas_empty_message`). That is the shape
of a mistyped `--gas-var`, and it is a silent failure otherwise: the stream
reads as live and the plot stays empty forever. The mapped names exist nowhere
else on screen, so without this the only way to find them is to stop the
display and run `--dump`.

Layout is frugal on purpose and should stay that way: no borders, no margins
between the plots, no separate readout panels. Each stream is one `StreamPanel`
that draws a single header line (current values, legend, and the rule that
separates it from the plot above) followed by braille rows. Borders would cost
four rows of plot for decoration. The header degrades by dropping parts instead
of wrapping. Each optional part is a `(text, min_width)` pair and carries its
own threshold; the thresholds are cumulative by construction, so a part is
budgeted the width of everything that outranks it plus its own cost.
Ranking, least important first: units, then per-component deviations, then
`sw`/`TKE`, then the metadata. Adding a part means recomputing the thresholds
of everything below it, or the header wraps and costs a plot row;
`TestHeaderDegradation` in `tests/test_app.py` asserts it fits at every width
down to the point where the value chips alone no longer do.

The trace colours come from a `Palette` in `tui/app.py`, cycled with `c`, and
two things about the set should survive future edits. **`classic` stays first**:
it is the only palette built from the 16 ANSI colours, and on a terminal
limited to those the hex palettes are approximated to the nearest of eight,
which merges hues chosen to be distinct. The default therefore has to be the
one that cannot degrade. And **within a palette the three wind colours are
separated by hue, not lightness** — they share a plot, they overlap, and the
renderer resolves an overlap by last writer wins, so two traces alike in hue
become one trace of ambiguous ownership. The gas has a plot to itself and only
has to be legible against the background the app never paints over.

`LiveState.sigma_w` and `LiveState.tke` are computed from data the parser
already has: sonicshow reports each component as `mean(stdev)`, so TKE is one
multiply-add over three numbers. **Any label that quotes them must mention the
averaging interval**: one second of 20 samples captures only the fastest eddies,
so both read low against properly computed values (the demo's configured
`sigma_w = 0.28` displays as ~0.14). They are a live indicator of mixing, not
flux-grade quantities. TKE stays `nan` until all three components have been
seen, instead of totalling only two.

**Render cost is a hard constraint on this project.** The intended deployment
is the logging host, where rECorD's 20 Hz loop warns as soon as a cycle exceeds
50 ms, so the TUI must stay out of its way. Four things keep it cheap. All
four should survive future edits:

- **A blank cell inherits the colour run it sits in rather than ending it.**
  This is the single largest saving on the path and it is not about drawing at
  all. Textual converts every `Span` with `Style.from_rich_style`, once per
  span per update, with no cache — that conversion was 48% of a `_refresh`. A
  trace weaving across a row leaves single coloured cells between blanks, and
  breaking the run at each blank turned one row into dozens of spans. A cell
  with no dots displays nothing, so what colour it carries cannot be seen; the
  run therefore crosses it. 756 spans a frame became 336, and 22% came off a
  frame. Never restore the break: the cost is Textual's, per span, and it
  scales with how wiggly the trace is.
- `plot._sample_points` walks each series once: it collapses anything denser
  than the dot grid to the per-column min/max envelope, and returns the axis
  bounds from the same pass. The picture is identical (a dense trace's vertical
  smear *is* its envelope), cost stops scaling with history length, and a dense
  series never materialises the points the grid could not have shown. The dense
  path walks a column at a time with the extremes in locals; tagging each
  sample with its column and filing it into a dict cost a tuple per sample and
  a lookup and store per column, which was most of the pass.
- `render_braille_plot` assembles the frame as one string plus a list of
  `Span`s and hands it to `Text` once. Appending was 29% of a frame: every call
  strips control codes and extends the span list. A row of cells is a
  `bytearray` of bit patterns turned into glyphs by one `translate`, and the
  coloured runs are slices of it. The two mappings from a sample to a dot are
  written out at the call site and `_draw_segment` writes its own dots rather
  than calling `set_dot`: both run tens of thousands of times a frame, where
  the call costs more than the arithmetic inside it. Keep the axis expressions
  in their original order — rearranging them algebraically moves a rounding
  boundary and a dot with it.
- `VisualizerApp._refresh` redraws only when the window has scrolled by a whole
  dot column, which is the smallest movement the grid can express. The rate then
  follows the range on display rather than the stream: a 15 s window steps on
  every frame, a 240 s one about twice a second.

Measure before changing anything on this path, and measure it **against a git
revision in one process, interleaved, best of many**. This machine's run-to-run
drift is larger than any of these effects: the same benchmark in two separate
runs made the same change look like a 2x win and a 36% regression. The first
guess about where the time goes has also been wrong three times — segment
drawing was not the dominant cost, neither was the per-cell loop, and the
largest single item turned out to be outside this package entirely, in
Textual's per-span style conversion. Profile a whole `_refresh` through
`App.run_test`, not `render_braille_plot` alone: half the cost of a frame is
downstream of the function under the microscope.

**Both panels are drawn from one token, or neither is.** They are stacked to be
read against each other, and two plots of the same seconds that scroll at
different moments are harder to compare than either alone. Gating each panel on
its own stream did that: the analyzer delivers at 20 Hz and stepped the lower
plot every frame, while sonicshow delivers once a second and the wind plot sat
still in between — reported from the logging host as the lower plot moving on
its own. `test_the_two_panels_step_together` counts draws rather than comparing
pictures, because two consecutive redraws can produce identical text.

The token carries the palette and window indices and each stream's first
message alongside the scroll position and both sizes. None of those changes the
scroll position, so a keypress would otherwise redraw nothing until the window
had moved on and would read as a dead key.

What the pair costs at the logging host's 230x30 geometry, measured as a whole
`_refresh` inside a running app: roughly 3.5-4 ms a frame at a 15 s window,
7 ms at 60 s and 11 ms at 240 s. Multiplied by the rate the step rule allows,
that is around 28 ms/s at 15 s, 49 ms/s at 60 s and 19 ms/s at 240 s. The
longest window is the cheapest, because it scrolls a dot column only twice a
second while a frame there is the most expensive one to draw. Figures to the
nearest few ms, for the reason above: the drift between runs is wider than the
differences.

**The worst point of the ladder is wherever the scroll step crosses the refresh
interval**, and at 230 columns and 8 Hz that is the 60 s default: the step is
about 138 ms against a 125 ms tick, so the window still redraws at very nearly
the full rate while a frame there already costs double a 15 s one. Past that
point every window is step-limited and a lower refresh rate buys nothing;
before it, the rate is what sets the cost.

What a cell is drawn from is a `plot.GlyphSet`: `BRAILLE` (2x4 dots per cell)
and `BLOCKS` (1x2, half blocks), selected with `--glyphs`. The fallback exists
because the Linux virtual console on the logging host renders with a
console-setup font of 256 or 512 glyphs containing no braille, so a braille
plot there is not merely plain but unreadable — its blank cell is U+2800, so
every empty cell of the grid becomes a replacement box and the trace vanishes
among them. Two things about it should survive future edits. **It is never
selected automatically**: nothing at this level distinguishes a terminal that
cannot draw braille from one that can, and guessing wrong would silently halve
the resolution of a display that was fine. **The console is fixable, though**,
and the README says how: `apt install console-braille` supplies
`brl-HEIGHTxWIDTH.psf`, which `setfont` combines with a 256-glyph Latin font of
the same height to fill the console's 512-glyph table. Verified on Ubuntu 24.04
with `Lat15-Fixed16.psf.gz` and `brl-16x8.psf`. So `BLOCKS` is the answer for a
console nobody wants to reconfigure, not the only answer. And **the geometry stays bound as
default arguments on `set_dot`**, not read off the dataclass per call — that
closure is the innermost operation in the renderer, and the reason the table
lookup is flattened in the first place is that attribute access there is not
free.

Two correctness rules follow from the plot's x axis being **sample-indexed**,
not time-indexed. Both are easy to undo by accident:

- Every wind component gets a sample from every sonicshow message, `nan` if
  absent or unparseable (`LiveState.ingest_sonicshow`). A series that skipped an
  entry would render shifted against the others for the rest of the run.
- A stream that goes silent must still occupy the slots it missed
  (`SeriesBuffer`, `detect_gaps=True`). Nothing is appended while nothing is
  arriving, so without this the trace closes over an outage and the axis
  silently compresses while the header still claims "last 54 s". For EC data,
  the gap is what an operator needs to see.

`SeriesBuffer` measures the cadence instead of taking it from configuration. An
analyzer's rate is a per-site value that this package does not hardcode, and the
stream itself is the most reliable source for it. Ordinary arrivals extend a
run and the estimate is that run's average; a late arrival is measured against
it, pads `round(delta / interval) - 1` slots, and never pollutes the estimate.
Use `round`, not `int`: an exact 4 s gap at 20 Hz evaluates to 79.999….

Verified end to end: a 4 s analyzer dropout produces 80 `nan` slots and renders
as a 6-column hole, against 0 blank columns for uninterrupted data.

**The estimate is bounded from below as well**, by the same `gap_factor`, and
this is not symmetry for its own sake. Arrival times describe the stream only
while this program keeps up with it. A frame that outlasts one sampling
interval blocks the event loop, and the records queued behind it are then
delivered back to back — deltas near zero from an instrument whose rate never
changed. Letting those into the average was a one-way ratchet: each burst
pulled the estimate down, which made the next ordinary arrival look like an
outage, which padded slots instead of feeding the estimate back up. It ran away
within seconds. On the logging host a minute of analyzer data became a
two-second window that was 99% padding, and it looked exactly like a failing
analyzer. `TestGapDetection` covers both directions.

**The estimate has to be steady, not merely unbiased**, and that is why it is
a run average rather than a moving average over every delta. `window_values`
turns it into a slot count and the renderer spreads that many slots across the
full width, so any change in the estimate moves every sample sideways.
Scheduling jitter is the same few milliseconds at any rate, which makes it a
large share of 50 ms and a negligible share of 1 s: with a per-delta EMA the
analyzer panel jumped up to 5.8% of its width between consecutive frames while
sonicshow sat perfectly still — reported from the logging host as the lower
plot not looking smooth. A run of consecutive in-band arrivals telescopes to
`(last - first) / (n - 1)`, so it carries the jitter of two arrivals spread
over n of them: worst frame-to-frame step 0.25%, a 23x improvement, with the
1 Hz panel unchanged at zero. A burst or a gap ends the run rather than
entering it, and the published estimate stands until a fresh run reaches
`MIN_RUN`; under delivery too broken to measure, the last trustworthy answer
beats a fresh untrustworthy one. `TestWindowValues` asserts the frame-to-frame
step, not the total spread — a slow drift of a few slots is invisible, a jump
is what the eye catches.

Warm-up is a duration (2 s), not a count of arrivals, and during it the
estimate is the overall rate rather than the last delta. Under bursty delivery
no single delta is the cadence — each is either far too short (inside a burst)
or far too long (across the stall that caused it) — while the count over enough
wall time is neither. A fixed count would only cover a stall cycle at one
particular stream rate; sonicshow at 1 Hz and an analyzer at 20 Hz need the
same guarantee.

**Both panels show one window, measured in seconds, and the window is what the
keys move.** Before that, history was a count of samples per buffer, so 240
slots of a 1 Hz sonic was four minutes while 1200 slots of a 20 Hz analyzer was
one, and the two plots could not be read against each other at all — which is
the only reason to stack them, since the question an operator asks is which
gust carried which peak. `SeriesBuffer.window_values` converts the requested
seconds into slots with the measured cadence, takes the tail, and pads with
`nan` at whichever end is short. The padding is not cosmetic: the renderer
indexes x by sample and stretches whatever list it is given across the full
width, so two panels line up only if each list covers the window exactly. A
young stream drawn without the pad would be smeared across a span it never
observed, and would appear to disagree with the other panel about when things
happened.

Four things about it are easy to undo and each one silently breaks the
alignment it exists to provide:

- **What is drawn is `visible_seconds`, not `window_seconds`.** The window
  opens as the data arrives and stops at the selected range, so a fresh start
  draws the seconds it has across the whole plot rather than a sliver pinned to
  the right edge of a mostly empty minute — which on a logging host reads as a
  stream that is not arriving. Both panels take the same figure, computed once
  from the shared clock; sizing each to its own stream would set the two plots
  to different scales exactly when they differ most. The floor
  (`MIN_WINDOW_SECONDS`) exists because two or three samples make a plot whose
  y axis rescales wildly on every frame.

- **The window ends at `now`, not at the stream's own last sample.** Slots are
  appended only when something arrives, so a stream that stops would otherwise
  sit frozen against the right edge — drawing a full, healthy trace with not
  one `nan` in it, a whole window out of phase with its neighbour, under a
  header claiming both show the same seconds. `_refresh` reads
  `LiveState.elapsed` once and hands it to both panels.
- **The whole second is in each panel's redraw token**, for the same reason: a
  silent stream delivers no messages, and the gate keys on message count, so
  without it the dead panel would never redraw and could not scroll out even in
  principle. It costs nothing — the wind panel already redraws once a second
  and the gas panel far more often.
- **Buffers are sized past `MAX_WINDOW_SECONDS`, never to it**
  (`WINDOW_HEADROOM`). The slot count comes from the *measured* cadence, so an
  estimate a few percent below nominal asks for more slots than an exact buffer
  holds, and the shortfall pads as `nan`: a gap the stream never had, drifting
  frame to frame as the estimate wanders, on the one display whose purpose is
  showing the real ones. The same headroom covers a site whose analyzer runs
  faster than the rate the buffer was provisioned for. It costs memory only —
  what reaches the renderer is the window, not the buffer.

The window's cost is the reason the ladder stops at 240 s rather than doubling
on. Measured at 90 columns, the gas panel alone costs 1.9 ms/frame at 60 s
(1200 points) and 4.4 ms at 240 s (4800), so at the 8 Hz refresh the longest
window spends ~35 ms/s against ~16 ms/s for the default. That is affordable
because it is opt-in and bounded; another doubling would not be.

**The Eddy Derby (`game.py`, `tui/derby.py`) is scored on an integral, and
that is the one thing about it that must not be simplified.** Breathe at the
analyzer's inlet and the CO2 reading jumps from a few hundred umol mol-1 to
thousands; the obvious score is the peak, and it cannot work. A breath at the
inlet pins the reading at the top of whatever range the head reports over, so
peaks tie there and the winner is whoever leaned in furthest. The score is
therefore `sum (c - threshold) dt` over the samples above the threshold, in
ppm*s: it keeps ranking blows after the reading saturates, because what is left
to vary is how long it is held there. The simulator clips at `co2_max_ppm` for
exactly this reason, since a simulated breath that ran on to 9000 unclipped
would make a peak-based score look like it worked. That constant and
`METER_MAX_PPM` are chosen ceilings, not measured instrument specifications:
what a given head reports over is a per-site figure this repo does not know.
The excess is measured **above the threshold, not above ambient**, which keeps
the score continuous where a breath begins and keeps a background that drifts
by more than 100 umol mol-1 between afternoon and night from handing out
points.

Five further rules, each of which a plausible simplification breaks:

- **The detector is fed per record, from `ingest_ga`'s return value**, not
  sampled from the display. The score is an integral over a 20 Hz stream and
  reading the latest value eight times a second throws most of a breath away.
  Nothing is integrated across a gap or a step longer than `MAX_SAMPLE_GAP_S`
  either: the analyzer drops out, and the missing seconds must not be scored as
  if the last value had held.
- **A breath ends below the threshold, not at it.** The signal is noisy on the
  falling flank, and one boundary chopped a single blow into five puffs and
  passed the turn each time. `MAX_PUFF_SECONDS` caps the other end, because
  what exhales for ten seconds is a bag over the head. The wait that buys this
  has to be on screen: scoring stops the moment the reading crosses back below
  the threshold, but the turn passes a second or more later, and a frozen
  score under a stopped animal reads as a crash. The meter says `clearing`
  through it, and `Puff.duration` measures to the last sample that scored
  rather than to the last one seen, so the number is not still climbing while
  the score stands still.
- **The finish line is a fixed `DEFAULT_GOAL`**, 20,000 ppm*s, moved by
  `--derby-goal`. It used to calibrate itself from the first breath of the
  session, which adapted to the site automatically but made the number
  unknowable before play started and left the opening lane with no scale to
  move against. A fixed line is the same every session and can be printed on a
  sign; what it gives up is the site adaptation, since how much a breath scores
  depends on how close a mouth can get to the inlet, so a mast holding the head
  out of reach makes a long derby and wants `--derby-goal`.
- **Places are ranked, not handed out at the line** (`EddyDerby._rank`):
  fewest breaths first, and a shared count settled on the higher total. P1
  blows first in every round, so ordering by the moment of crossing gave P1
  every derby that ended in a shared round, on the strength of the lane they
  were given. A lane can therefore be shown a place and then lose it, until
  the last player of that round has been scored. Two things fall out of it:
  `Racer.crossed_on` records the lane's own breath number rather than a global
  count, so a player who skips a turn is not penalised for it, and `_commit`
  refuses a breath once everybody is across, since the turn parks on the last
  finisher and their lane would otherwise keep collecting whatever the crowd
  blows afterwards, which changes the totals a tie was settled on.
- **`EddyDerby.at_the_inlet` is not `active`.** A racer crosses the line in
  the middle of a breath, and until that breath is scored it is still theirs;
  attributing the live puff by `active`, which empties as soon as a lane
  finishes, sent the winning animal back to the start line for the second
  between crossing and being committed.

The derby is a `Screen`, and `_refresh` returns early while it is up. The live
layout is frugal because every row it does not spend on decoration is a plot
row, so a track wedged into it would cost those rows permanently for a game
played at one open day; and drawing the pair of plots to a screen nobody can
see is the most expensive thing this program could do with the time. Decoding
is an app worker rather than anything a screen owns, so the buffers keep
filling behind it. `on_blow` is the only channel that runs the other way,
source-wards, and it is wired only under `--demo`: it asks the simulator for a
breath, which then reaches the game as ordinary wire bytes through the decoder
a live one would use.

Headless tests drive the real app via `App.run_test`; see `tests/test_app.py`.
Avoid `print()` inside a `run_test` block: Textual routes it through a cp1252
stream on Windows and non-ASCII output raises. For the same reason, user-facing
unit strings stay ASCII (`m s-1`, `umol mol-1`), rECorD's own notation.

## Streams and constraints

What this program relies on from rECorD, and the rules that follow:

- **Do not depend on `record`, `pygl` or `udpmulticast`.** rECorD and its two
  helper packages are in-house and not on PyPI, so the multicast subscriber and
  the parsers are our own.
- **The streams are local UDP multicast.** By default rECorD publishes them with
  TTL 0 on loopback, so the visualizer runs on the logging host unless the site
  publishes on its LAN. On Linux the loopback interface needs a multicast route;
  the README section "If nothing arrives" covers that.
- **There are two formats and two parsers.** `sonicshow` and `analyzershow` send
  a Python dict repr, read with `ast.literal_eval`. The raw analyzer streams
  send JSON, read with `json.loads`. Never assume JSON for the former.
- **Messages end with a newline and can span datagrams.** `LineAssembler`
  accumulates to a `\n` before anything is parsed.
- **`sonicshow` is the only wind source, at 1 Hz.** The components arrive as
  `Wc1`, `Wc2` and `Wc3`, each a `"mean(stdev)"` string over the last second.
  The same message carries buffer fills as `"used/max"` strings and the
  frequency of each analyzer, under `<analyzer>_buffer` and `<analyzer>_freq`.
  The raw analyzer streams are the only full-rate ones, at about 20 Hz.
- **The site's `record.toml` describes the analyzers**: `ip`, `port` and
  `var_map` in each `[gasanalyzers.<name>]` section, the sonic's `var_map` in
  `[sonic]`, and the units in `[datafile]`. A `var_map` maps the raw name to the
  site's name and may be nested like the JSON record. The sonicshow address is
  not in that file and is passed on the command line.
- **Do not write concrete multicast groups or ports into this repo**, in code or
  in documentation. They belong to the site.
- **Treat every stream as lossy.** It is UDP with no retransmit, so missing
  datagrams are normal. Show staleness rather than freezing on the last value.

rECorD's source code is not public. Do not describe its internals in tracked
files: no references to its files, lines, classes or functions, and no notes on
its bugs. Describe what arrives on the wire and what this program does with it.
The maintainer's notes on rECorD live outside this repo and are loaded through
`CLAUDE.local.md`, which git ignores.

## Conventions in this repo

Mirrors the sibling project `diive`: hatchling, GPL-3.0, ruff with
`line-length = 110` and `select = ["E4", "E7", "E9", "F", "B"]`, dependencies
pinned with lower bounds, `uv.lock` committed.

```bash
uv sync
```

```bash
uv run pytest -q && uv run ruff check .
```
