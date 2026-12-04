# slope

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. The coder is measured rather than
> taken on trust: an offline harness drives the real plugin class without a host and reads each
> claim back out of the picture it made. Edges climb in the number of samples they should, the
> idle pattern and the adaptive step behave as stated, a forced bit error fades on the
> integrator's time constant (fitted to 64.02 and 256.0 samples), the GPU matches a serial
> double-precision run of the same recurrence with a tolerance of **zero** where float
> arithmetic is exact, and nine broken coders prove each check can fail. In Resolume on a Mac
> it's only been driven through Arena's REST API: v0.1.1 loads in Arena 7.29, and its six
> presets are listed, recalled exactly and drawn there as stills on a test picture, never
> watched moving. On a Mac it's also loaded by [oxbow](https://github.com/stoatworks-labs/oxbow),
> which is a real FFGL host, just not Resolume. On Windows v0.1.0 ran in Arena 7.27.1 on
> software rendering; v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none. See [Status](#status).

A one-bit delta modulator run along the scan line, as an FFGL effect for
[Resolume](https://resolume.com) Arena and Avenue. It's the voice codec from military radios
and Bluetooth headsets, pointed at a picture instead, where its bad habits look a good deal
better than they ever sounded.

![A test card through the coder with bit errors: colour bars whose left edges smear rightwards into ramps, a grey ramp, and streaks that fade to the right where a received bit was wrong](docs/hero.png)

<sub>One frame, rendered by `sltest`, the offline harness, rather than captured
from Resolume: RGB, two pixels a sample, a 1/64 step adapting to 1/8, and one
received bit in a thousand flipped. Every streak is one wrong bit, fading on
the integrator's leak.</sub>

[![Slope — a one-bit delta modulator run along the scan line, for Resolume](docs/video-thumb.png)](https://www.youtube.com/watch?v=aBc61f7kMrI)

*[Watch it](https://www.youtube.com/watch?v=aBc61f7kMrI) (58 seconds): slope
overload with a fixed step, the trade-off as Adaptation Rate rises,
Pixels/Sample from 1 to 16, bit errors at one in a thousand and one in a
hundred, Leak from none to four samples, Luma, RGB and Y+C, a vertical scan
with the reconstruction filter, and Show Bits. It's all the plugin's own
output. An FFGL plugin doesn't have a window to film, so the footage comes from
this repo's offline harness (`sltest --pipe`, driven by a cue sheet) rather
than a screen recording, and the clips are Resolume's bundled demo media.*

<!-- downloads:start -->

## Download

**[v0.1.0](https://github.com/stoatworks-labs/slope/releases/tag/v0.1.0)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`slope-0.1.0-macos-universal.dmg`](https://github.com/stoatworks-labs/slope/releases/download/v0.1.0/slope-0.1.0-macos-universal.dmg) | 201 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`slope-macos-universal.zip`](https://github.com/stoatworks-labs/slope/releases/latest/download/slope-macos-universal.zip) | 164 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`slope-0.1.0-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/slope/releases/download/v0.1.0/slope-0.1.0-windows-x86_64-setup.exe) | 216 KB |
| x64 · .zip archive | [`slope-windows-x86_64.zip`](https://github.com/stoatworks-labs/slope/releases/latest/download/slope-windows-x86_64.zip) | 109 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/slope/releases](https://github.com/stoatworks-labs/slope/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## The one idea

A delta modulator sends **one bit per sample**: is the input above or below my
current guess? The decoder has only the same guess, stepped up or down by one
step per bit. CVSD (continuously variable slope delta, the codec of military
and Bluetooth voice) adapts that step: a run of identical bits means the guess
is falling behind, so the step grows, and alternating bits mean it's hunting
round a flat input, so the step shrinks back. Both integrators leak, so a
transmission error dies away.

Run it along each scan line of the picture, one sample per few pixels, and
every artefact falls out of that one rule. None of these is drawn:

- **Slope overload.** The guess can climb one step a sample, so a hard edge
  arrives as a ramp smeared along the scan. Its length is h/Δ samples for a
  step of height h, and the measurement matches exactly.
- **Granular noise.** On a flat area the bits alternate and the guess hunts one
  step around the true level: a fine two-sample dither wherever the picture is
  smooth.
- **The trade-off.** Adaptation shortens the overload and lengthens the hunt
  after the edge, because the step it grew to takes time to shrink back.
  Adaptation Rate moves the balance, and no setting removes both.
- **Bit errors** throw the decoder's guess for the rest of the line, fading on
  the leak's time constant: streaks that fade rightwards.

The decoder is the real thing: the reconstructed staircase goes through the
decoder's low-pass reconstruction filter, which is a control rather than a
separate blur. Every scan line starts its coder from the blanking level, so the left
margin of every line is itself an edge, climbing.

## Controls

| Group | | |
| --- | --- | --- |
| **Coder** | Step Size | the smallest step, one 8-bit code to sixteen; 1/64 by default |
| | Max Step | how far adaptation may grow it, up to the whole range; 1/8 by default |
| | Adaptation Rate | what a run of identical bits adds to the step; 0 is a fixed step |
| | Run Length | the run detector's window, 3 or 4 bits |
| | Leak | the integrator's time constant in samples, 4096 down to 4; 0 is no leak at all |
| **Sampling** | Pixels/Sample | 1 to 16 pixels box-averaged into one sample |
| | Scan | Horizontal (along the rows) or Vertical (down the columns) |
| | Channels | Luma (colour carried through uncoded), RGB (three coders), Y+C (chroma at half rate) |
| **Channel** | Bit Errors | the fraction of received bits flipped, one in a hundred thousand to one in ten |
| **Decoder** | Reconstruction | the decoder's low-pass, 63 samples down to none |
| | Show Bits | the received bitstream as black and white, one primary per coder |
| **Output** | Mix | |

## Presets in Resolume's preset menu

From v0.1.1, Resolume's own preset menu (the dropdown at the top of the effect's
panel) has six presets for SW Slope. Slope has no Preset control, so all six are
Arena-only. Each sets every control but Mix, and all six use a Run Length of 3 bits:

- **Channel Noise**: RGB at two pixels a sample, a 1/64 step adapting to 1/8, and
  one received bit in a thousand flipped: the settings the picture at the top of
  this page lists.
- **Bad Link**: the same with one bit in a hundred flipped and a long leak (1,024
  samples), so every streak runs far along the line.
- **Slope Overload**: Luma at four pixels a sample, a small fixed step (1/128,
  Adaptation Rate 0) and no errors. Edges can't keep up, so every one is a long ramp.
- **Bare Staircase**: RGB at eight pixels a sample, the biggest step (1/16) and no
  reconstruction filter: the raw stairs.
- **Vertical Y+C**: scanned down the picture in Y+C at three pixels a sample, with
  faster adaptation, a short leak (64 samples), a heavier filter and light errors
  (one in ten thousand).
- **Bit View**: Show Bits on, RGB at two pixels a sample, no errors: the bitstream
  itself, one primary per coder.

`presets/arena.json` has the exact names and values; the
[user guide](docs/USER-GUIDE.md) says what each control does. Some values are only
there to make the preset complete: Max Step and Run Length do nothing at Adaptation
Rate 0, Bit Errors at 0 means none, and Reconstruction at 1 means no filter.

There's nothing to install: the first time Arena or Avenue loads Slope, it writes
them into `Documents/Resolume Arena/Presets/Video Effects/SW Slope/` (Avenue's own
folders in Avenue) before Resolume reads that folder. Loaded anywhere but Resolume,
it writes nothing. No preset touches Mix or Arena's Opacity. Slope only replaces a
preset it wrote and you haven't changed: edit one and yours stays, delete one and it
stays gone. Delete the `SW Slope` folder to get them all back the next time Resolume
starts, or set `STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

## Status

**v0.1.1, and still early days.** v0.1.0 came out on 24 September 2026, built from
the fleet's templates in one session. v0.1.1 adds the presets above, and:

- Bit errors look the same in Resolume's preview, its output and its thumbnails.
  Resolume draws each moment more than once, and each draw used to get its own set
  of streaks. The plugin now reads Resolume's clock, but only to tell a second draw
  of a moment from a new frame: it never decides what unit the clock counts in, and
  with no clock every draw is a frame, as before.
- On keyed or transparent clips the coder no longer paints a faint dither, smeared
  edges or streaks into the transparent parts, which Resolume showed as a glow over
  the layer below, and Show Bits no longer fills the hole. Opaque pictures are
  byte-identical to v0.1.0.
- It no longer disturbs Resolume's drawing state, and a host that leaves blending or
  a scissor on can no longer corrupt the effect.
- Loading it no longer starts a shell (4,479 µs to 27.9 µs in the test harness), and
  the log is written even when your home folder's name has an apostrophe in it.
- Moving Pixels/Sample, Channels or Scan no longer stutters. Each change used to
  reallocate about 430 MB of buffers at 1080p in RGB (up to 19 ms at 4K). The
  buffers now only grow, and shrink back after 300 draws that need a quarter of them
  or less.

**macOS, v0.1.1 in Resolume Arena 7.29**: Resolume has only driven it through its
REST API. It loads, and every one of the six presets is listed under SW Slope and
recalls exactly the values `presets/arena.json` asks for, read back through the
API. Each was drawn there as a still on a test picture; none was watched moving, so
the fixes above are proven by the harness, not in Resolume.

Here's what `tools/verify.sh` shows on this Mac (Apple M4 Max,
macOS 26.4.1), on a fresh universal build, at **320×180 and 1280×720**:

| check | what it establishes |
| --- | --- |
| `--overload` | a step of 8.5, 13.5 and 27.5 steps climbs in 9, 14 and 28 samples from the predicted sample, at one and four pixels a sample and at every fractional edge position, and the staircase is exact; 15 cases |
| `--granular` | with no leak, a flat field at 0.25, 0.5 and 0.75 IS the idle pattern from the lock sample on — period two, one step peak-to-peak — with zero error over 2,448–10,112 samples; with a 64-sample leak the pattern converges on ±Δ/(1+β) as stated |
| `--adapt` | every step of an 11-bit run is β_s × the previous + Δ_add, recovered from the picture to 0.000 of tolerance; a 0.3 edge takes 20 samples with a fixed step and 4 adapting, both predicted exactly |
| `--tradeoff` | over Adaptation Rate 0, 1/8, 1/4, 1/2, 1 the climb goes 23, 16, 12, 10, 7 samples and the post-edge energy 0.0047 → 0.0204, rising at every step |
| `--leak` | a forced bit error moves the guess 2Δ and fades on β^k, worst 0.03 of tolerance; fitted 64.02 and 256.0 samples against 64 and 256 |
| `--reference` | 8.3 M values per setting at 720p, in two exact settings **worst 0** (tolerance 0); in three settings with leaks, filter, adaptation, errors, Y+C and a vertical scan, worst 0.06 of a per-operation float bound |
| `--vertical` | 3.7 M values, 0 differ |
| `--errors` | 27,616 and 27,627 of 2,764,800 bits flipped against 27,648 ± 662; the two frames' flips differ in 54,685 positions against 54,743 ± 936 |
| `--negative` | nine perturbed coders — 1.25 steps a bit, a leak toward black, the run detector removed (twice), a decoder that does not leak, the spec's windowed restart, chroma at full rate, an upward vertical scan, half the error rate — each **fails** its check |
| mutation | one character of the shipped GLSL (the comparator's tie, `>=` → `>`) was caught by `--granular`, `--reference` and `--errors` at both rasters, then reverted |
| `tools/sweep.py` | all **12** controls measurably change the picture |
| shaders | all 4, as the plugin compiles them, through `glslc` |
| `--pipe` | 2.5 frames in, exactly 2 out; an unknown cue refused (2); a failed render and a closed stdout (`\| head -c 1`) each exit 1. From v0.1.1, six noisy frames each drawn three times at one host time (`--repeat 3`, as Resolume draws) are the stream drawn once, byte for byte, in seconds and in milliseconds (v0.1.0: 976 bytes differed) |
| `--repeats` | from v0.1.1: six frames with bit errors, each drawn twice or three times at one host time, in seconds and in Resolume's milliseconds, are the frames drawn once: **0** values differ (v0.1.0: 879,071 and 879,639 at 320×180, 15.9 M at 720p). A stopped clock repeats the first draw 8 times (v0.1.0: 0 of 8), then every draw meets fresh errors |
| `--alpha` | from v0.1.1: a keyed picture (transparent, opaque, transparent, half coverage) in seven settings: every hole is exactly 0, no colour is above its alpha, alpha is the input's and an opaque pixel is the picture over black, to the bit. v0.1.0 failed all seven, with colour over alpha by 0.51 at the defaults, 0.83 with errors and 1.0 in Show Bits |
| `--realloc` | from v0.1.1: thirteen changes of Pixels/Sample, Channels and Scan in one session allocate 5 times, only where the need grew (v0.1.0: 13 times), and **0** of the 13 pictures differ from a fresh instance's |
| `--construct` | from v0.1.1: the slowest of twenty constructions takes 27.9 µs (v0.1.0: 4,479 µs) and makes no log folder; InitGL writes the log into a folder with a quote in its name (v0.1.0: nothing logged) |
| `--glstate` | from v0.1.1: a host state far from FFGL's default (its own framebuffers, program, vertex array, buffers and textures, blending, scissor, depth test and culling on, and in one run pixel pack and unpack buffers bound) comes back unchanged, all 26 items, after InitGL, six frames and DeInitGL, with no GL error, and **0** values of the picture differ from a clean context's. Under v0.1.0 8 to 10 of the 26 items changed a frame, 208,742 of 230,400 values were off, it returned FF_FAIL with pixel buffers bound, and it left GL error 0x0502 |
| Arena presets | from v0.1.1: the preset XML compiled in is what `presets/arena.json` says (the preset kit's `build . --check`) |
| the bundle | universal (`x86_64 arm64`), exports `plugMain`, ad-hoc signs; `oxbow` reports `SW Slope` / `SL01` / `effect` and renders 120 frames through `plugMain` |
| Windows, in Arena | v0.1.0: a CI build of this source loads from Extra Effects in Resolume Arena 7.27.1 on win-lab (Mesa llvmpipe, no GPU), registers as `SW Slope` / `SL01` / effect, all 18 host controls match the declaration, it renders, all 13 valued controls move the picture and Arena's log stays clean: 9 of the fleet gate's 9 checks. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none. |

In all, v0.1.1's `verify.sh` passes 50 checks, against v0.1.0's 38: the new host
step's nine, two new pipe lines and the Arena presets step.

Render cost at the defaults, best of three runs of 60 frames after a warm-up,
`glFinish` both sides, on a GPU shared with other builds: **0.60 ms** at 720p,
**1.21 ms** at 1080p, **2.89 ms** at 4K; with three coders at one pixel a
sample, 1.41 / 2.73 / 7.84 ms. One draw call per 32 samples of the scan is
where the time goes. Those are v0.1.0's figures, and v0.1.1 leaves the
steady-state cost unchanged. What v0.1.1 changes is the cost of a change: in RGB,
Pixels/Sample toggled between 1 and 2 every frame (the bench's fourth column)
took 3.0 / 6.6 / 25.3 ms at 720p / 1080p / 4K and now takes 1.13 / 2.21 / 6.35 ms.
macOS figures only.

### Not established

**In Resolume on macOS it's only been driven through Arena's REST API** (above):
it loads, and its presets list, recall and draw as stills. Everything in the table
but the Windows row was compiled, rendered and measured offline against the real
plugin class in a headless CGL context, plus an `oxbow` load. Footage has only been seen
through the harness's `--pipe` (Resolume's bundled demo clips, for the
release video). That's where the Y+C chroma start was found and fixed, and
it's what confirmed the defaults survive the library without flooding any
clip. I haven't tested how twelve controls read in Arena's inspector on
macOS, or watched the effect move in Arena's own window. There's no OpenFX port. The [browser demo](https://slope-demo.stoatworks-labs.com/)
runs the plugin's own shaders in the plugin's own chunks, but its draw schedule
and control laws are a hand port to JavaScript, and nothing checks a port but a
person reading it. There's a [user guide](https://stoatworks-labs.com/software/slope/guide/).

## Build

Needs CMake 3.15+, a C++17 compiler, and the FFGL SDK submodule.

```bash
git clone --recursive https://github.com/stoatworks-labs/slope
cd slope
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
cmake --install build     # into ~/Documents/Resolume Arena/Extra Effects
```

macOS builds are universal (Apple Silicon + Intel) by default; add
`-DCMAKE_OSX_ARCHITECTURES=arm64` for a faster dev build. Windows needs GLEW via vcpkg.

## Building and testing

The offline harness renders the real plugin class without a host:

```bash
./build/sltest --out /tmp/frame.png --size 1920x1080   # the moving card
./build/sltest --list                                  # every control, kind and default
./build/sltest --overload --granular --adapt --tradeoff --leak   # each claim, measured
./build/sltest --reference --vertical --errors
./build/sltest --negative                              # and the checks can fail
./build/sltest --repeats --alpha --realloc --glstate   # what Resolume does to a plugin
./build/sltest --construct                             # on its own: the log opens once per process
./build/sltest --offline                               # what needs no GL (CI)
./build/sltest --bench                                 # 720p, 1080p and 4K
python3 tools/sweep.py                                 # no control is silently dead
tools/verify.sh                                        # all of it, on a fresh universal build
```

Every check takes `--size`, so run it at 320×180 as well as at the raster you care about.
Footage goes through the real shaders with `--pipe`, in the fleet's frame format:

```bash
ffmpeg -i in.mov -f rawvideo -pix_fmt rgba - \
  | ./build/sltest --pipe --size 1920x1080 --script cues.txt \
  | ffmpeg -f rawvideo -pix_fmt rgba -s 1920x1080 -r 50 -i - out.mov
```

From v0.1.1 `--fps N` sets the host clock `--pipe` and `--out` send (frame *i* is
`SetTime(i / N)`), `--ms` sends it in milliseconds as Resolume does, and `--repeat N`
draws every frame N times at one time, as Resolume does too.

The presets in Resolume's menu are written by hand in `presets/arena.json`.
`arena_presets.py build .`, from the fleet's preset kit
(stoatworks-backend/resolume-presets), turns that into the XML under
`presets/arena/`, which is committed and compiled into the plugin, and
`tools/verify.sh` checks it is current.

See [`CLAUDE.md`](CLAUDE.md) for the full command reference and
[`AGENTS.md`](AGENTS.md) for the model and the traps.

## Browser demo

[slope-demo.stoatworks-labs.com](https://slope-demo.stoatworks-labs.com/) runs
the plugin's own sample, coder and display shaders in WebGL2, on generated clips,
with every control the plugin declares. The coder *is* the shader, so what you
see is the recurrence the plugin runs, and `demo/tools/check_shaders.py` fails
`tools/verify.sh` if the page's copy of any shader drifts from `source/Shaders.cpp`.
The draw schedule (one draw per chunk of 32 samples, ping-ponging two
two-attachment state buffers) and the control laws are a hand port of
`Slope.cpp`, `StateBuffer.cpp` and `Controls.cpp`, and only a person reading it
checks that. It isn't the plugin: there's no Resolume and no FFGL, it's GLSL ES
3.00 rather than GL 4.1, and Pixels/Sample is a dropdown because the page hasn't
got an integer control. The page says all this itself. Source in [`demo/`](demo/).

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->

## Licence

MIT — see [LICENSE](LICENSE).
