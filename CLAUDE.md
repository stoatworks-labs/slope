# slope

A 1-bit delta modulator (CVSD) run along the scan line, as an FFGL **effect**
for Resolume Arena/Avenue. C++/GLSL, CMake MODULE → universal `.bundle` (macOS) +
Windows `.dll`. MIT.

Read `AGENTS.md` before changing the recurrence (`Shaders.cpp`, the coder pass),
the chunking in `Slope.cpp`, the control laws or the harness's bounds.

## Commands (CMake)
- Configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release`
- Fast dev build: add `-DCMAKE_OSX_ARCHITECTURES=arm64`
- Universal (what ships, and what `verify.sh` builds): `cmake -B build-universal -DCMAKE_BUILD_TYPE=Release`
- Build: `cmake --build build --parallel 4`
- Install into Arena: `cmake --install build` — **not run from a session**, it writes
  into `~/Documents/Resolume Arena/Extra Effects`
- Render a frame offline: `./build/sltest --out /tmp/f.png --size 1920x1080`
- Set anything by name: `--set "Step Size=0.25" --set "Channels=1" --set "Pixels/Sample=4"`
  (0..1 for sliders, the element index for options, the integer for Pixels/Sample)
- List parameters, kinds, defaults and ranges: `./build/sltest --list`
- The exact GLSL the plugin compiles: `./build/sltest --dump-shaders DIR`
- Footage through the real shaders — **`--pipe`**, raw RGBA frames in, raw RGBA frames
  out, with `--size WxH`, `--fps N` (the host clock `--pipe` and `--out` send, frame i
  at SetTime(i / N), default 60; from v0.1.1 it matters, for the repeat guard), `--ms`
  (that clock in milliseconds, as Resolume sends it), `--repeat N` (every frame drawn N
  times at one SetTime, as Resolume draws) and an optional `--script` of
  `frame Parameter Name value` cues, linearly interpolated between a name's cues and
  held before the first and after the last — an option index interpolated passes
  through the options between, so key a cut two cues a frame apart. A cue naming no
  parameter exits 2 before any frame; a partial frame at the end of stdin ends the
  stream with exit 0; a failed render or a closed stdout exits 1 (SIGPIPE is
  ignored so a closed stdout is a failed write, not a 141):
  `ffmpeg … -f rawvideo -pix_fmt rgba - | ./build/sltest --pipe --size 1920x1080 [--script cues.txt] | ffmpeg …`

## Verify
- Everything: `tools/verify.sh` (fresh universal build + glslc + the offline checks +
  every rendered check at 320x180 AND 1280x720 + the host step + the --pipe contract and
  its repeat lines + the sweep + the bundle and oxbow + the Arena presets, ~4 min; 50
  passes from v0.1.1, 38 in v0.1.0)
- A step edge climbs in ⌈h/Δ⌉ samples, whole- and part-sample edges: `./build/sltest --overload`
- A flat field's idle pattern: period 2, one step peak-to-peak: `./build/sltest --granular`
- The step grows by the stated law per run; the climb shortens as predicted: `./build/sltest --adapt`
- Over Adaptation Rate the climb shortens and the post-edge energy rises: `./build/sltest --tradeoff`
- A forced bit error fades on the integrator's time constant: `./build/sltest --leak`
- Every pixel against a serial double run: `./build/sltest --reference`
- A vertical scan is the transposed horizontal one, exactly: `./build/sltest --vertical`
- Bits flipped at the stated rate, freshly each frame: `./build/sltest --errors`
- The checks can fail: `./build/sltest --negative`; one perturbation verbosely:
  `./build/sltest --adapt --perturb 2` (bits in `Model.h`)
- The host's habits (verify.sh's "host" step, from v0.1.1), each at both rasters:
  `--repeats` (an instant drawn 2x or 3x, seconds and ms, = drawn once, byte for byte; a
  stopped clock repeats 8 draws, then meets fresh errors), `--alpha` (a key's hole stays
  0, no colour above alpha, opaque = the picture over black, seven settings),
  `--realloc` (13 changes of Pixels/Sample, Channels and Scan: allocations only where the
  need grew, every picture a fresh instance's), `--glstate` (a dirtied host, 26 items,
  through InitGL, six frames and DeInitGL: all handed back, no GL error, the picture a
  clean context's, with and without pixel buffers bound)
- `--construct`: the slowest of 20 constructors under 1 ms, no log folder made; InitGL
  writes the log into a folder named `it's a log`. **Run it on its own**: the log opens
  once per process, so an earlier `Slope` in the same run has already paid
- verify.sh's pipe step also draws six noisy frames `--repeat 3` against once, in
  seconds and `--ms`: byte for byte
- No GL (what CI runs first): `./build/sltest --offline` = `--laws --names`
- Every rendered check takes `--size WxH`; CI runs them at 320x180 with `--allow-no-gl`
- Shaders through glslc: `tools/check-shaders.sh build/sltest`
- No dead controls: `python3 tools/sweep.py` (`--size WxH`, `--jobs N`)
- Render cost: `./build/sltest --bench` (best of three; the GPU is shared, so run it twice);
  from v0.1.1 a fourth column, RGB with Pixels/Sample toggled 1<->2 every frame
- What a host sees: `~/Projects/resolume/oxbow/build/oxbow probe build-universal/Slope.bundle`
- The demo's shaders are still the plugin's: `python3 demo/tools/check_shaders.py`
- The Arena presets are current: verify.sh's "Arena presets" step runs the kit's
  `arena_presets.py build . --check` (kit path overridable with `ARENA_PRESETS_KIT`;
  skipped loudly without the backend checkout)

## Arena presets
- SW Slope (`presets/arena/Video Effects/SW Slope/`) has six, all Arena-only (there is
  no Preset control): Channel Noise, Bad Link, Slope Overload, Bare Staircase,
  Vertical Y+C, Bit View. All Run Length "3 bits". Ledger `SL01`
  (`arena_presets_embed(slope_core … SL01)`).
- **`presets/arena.json` is hand-written.** Edit it, then
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`
  for `presets/arena/**.xml`, compiled in by `cmake/ArenaPresets.cmake`. Commit both:
  the build only embeds the XML. Choices are by option NAME, looked up in
  `presets/arena-schema.json`.
- `keep`: Mix, Opacity (Arena's own). The About block is never carried.
- `presets/arena-schema.json` is `arena_presets.py harvest <worktree>` against a
  running Arena; redo it when a control changes. `check` and `shots` need Arena
  restarted on the new build.
- `source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are vendored by the
  kit's `sync.sh`; edit the master. The constructor calls `installBundled`, which
  writes only inside Arena/Avenue, once per process, and never deletes: keep preset
  names stable once shipped.

## Notes
- **The shader IS the coder.** The recurrence lives once, in GLSL (`Shaders.cpp`,
  the coder pass); the C++ converts sliders to its uniforms (`Controls.cpp`) and
  schedules the draws (`Slope.cpp`). The harness restates the recurrence in double
  from `Model.h`'s description and holds the shader to it.
- **One draw per chunk of 32 samples**, in scan order. Each fragment re-runs the
  recurrence from its chunk's first sample, whose state the previous draw wrote to
  the other buffer pair. Serial in fact, parallel in execution: the state at every
  chunk boundary is the serial one. Not a windowed approximation.
- **Every scan line is its own coder**, from the blanking level (0) with the minimum
  step. Nothing carries across frames except a frame counter for the bit errors'
  seed, so there is no resize check to run.
- **The host clock is read for one thing** (`SetTimeSupported(true)` from v0.1.1; it was
  `false`): to move the counter once per INSTANT. Resolume draws each instant 2+ times
  (preview, output, thumbnails) at one SetTime, and a counter stepped per draw split
  preview from output. A draw whose time moved by >= 0 and under `kRepeatSeconds`
  (0.0005) reuses the last seed, up to `kMaxRepeats` (8) in a row; more is a stopped
  clock and every draw counts again. Time is compared raw in double, so no unit is ever
  decided; with no SetTime every draw is a frame, as in v0.1.0.
- **The integrators leak toward mid-grey**, the bias point of an AC-coupled stage;
  Leak at 0 is exactly no leak. The syllabic time constant is a quarter of the
  integrator's (AGENTS.md says why).
- **The comparator's tie is +** (`x >= y`). It matters: levels on the step grid tie
  every other sample, and the harness's exact checks depend on the rule.
- **A pixel shows the decoder's guess AFTER its own bit** (y[n+1]); the harness's
  first version of `--granular` compared against y[n] and was one step out everywhere.
- **The display clamps to 0..1** (from v0.1.1, colour to 0..alpha, which is 0..1 on the
  opaque pictures every physics check uses), so a check that lets the guess overshoot
  past white reads a truncated step. `--adapt` and `--tradeoff` refuse clipped readings.
- **The coder codes premultiplied colour and can hunt above 0 in a key's hole**, so the
  display must hold the coded colour to 0..alpha (atrac's choice), Show Bits included.
  An opaque pixel is untouched: opaque pictures are byte-identical to v0.1.0.
- **`HostGLState`** (a class in `Slope.cpp`, not a header) wraps InitGL, ProcessOpenGL
  and DeInitGL: framebuffers (draw and read), viewport, program, VAO, array buffer,
  pack/unpack buffers, the active unit, 2D textures on units 0-4 and the clear colour
  saved and restored on every return; blend, scissor, depth and cull off and no pixel
  buffer bound while drawing. **Interleaved `Scoped*` bindings over five units leave
  units 1-3 bound** (they clear to 0, and interleaving is only right for two), and **a
  host's bound unpack buffer makes every allocation fail**.
- **Never call `diag::init` from the constructor**: InitGL calls it, and the folder is
  made with mkdir(2), never a shell (v0.1.0's `std::system("mkdir -p")` took ms and
  broke on a quote in the path). The constructor touches no disk; the one exception is
  the preset installer inside Arena/Avenue, whose logger (`presetLog`) calls
  `diag::init` itself.
- **The buffers' capacity only grows while it is in use**: a Pixels/Sample, Channels or
  Scan change, or a smaller input, draws into part of what is there, and every pass
  addresses texels explicitly; the sample pass sets its own viewport to the part in
  use. A capacity the need has stayed under a quarter of for `kRefitDraws` (300) draws
  is refitted, once. Ported to `demo/plugin.js`. At 4K in RGB at one pixel a sample the
  five textures are about 1.7 GB (`Diag.h` said 530 MB until v0.1.1).
- **Parameter names must be unique and 16 characters or under** — `Pixels per Sample`
  is 17, hence `Pixels/Sample`.
- `SetParamInfo` clamps a STANDARD default into 0..1; `SetParamInfof` reads its default
  out of `params[]`, so fill `params[]` first. Options are mapped by index in
  `Controls.cpp` (an option's range reads back 0..1); `Pixels/Sample` is a real
  `FF_TYPE_INTEGER` with `SetParamRange(1, 16)`.
- Override `SetTextParameter` to return FF_SUCCESS for the About block, or no host can
  instantiate the plugin at all.
- `slope_core` is an OBJECT library, not STATIC — the plugin registers itself from a
  file-scope constructor nothing references by name.
- `FFGLScopedFBOBinding.h` is not in the umbrella header; include `<ffglex/FFGLScopedFBOBinding.h>`.
- `FFGLShader::Set` has no unsigned overload: the hash seed and the error threshold go
  in with `glUniform1ui` under the pass's own shader binding.
- The coder pass needs two colour attachments (seven state values a sample); the
  SDK's FFGLFBO has one, so `StateBuffer` is its own small MRT class.
- macOS build must be universal. Verify with `lipo`, never the build log.
- FFGL id is `SL01`, display name `SW Slope`.
- Public at https://github.com/stoatworks-labs/slope, released v0.1.0 (2026-09-24);
  v0.1.1 next (the Arena presets and the host fixes).

## Not done yet
- **In Resolume on macOS, only driven through REST**: v0.1.1 loaded in Arena 7.29, all
  six presets listed and recalled exactly (`arena_presets.py check`) and drawn as stills
  (`shots`), never checked moving. Everything numeric is measured offline on macOS,
  plus an `oxbow` load. Footage only through `--pipe` (the release video). On Windows,
  v0.1.0's CI build met Arena 7.27.1 in the fleet gate on win-lab (software rendering);
  v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.
- No OpenFX port, no Preset control (the six presets are Arena-only), no audio input.
- **The browser demo's scheduling is a port**: `Controls.cpp`, `StateBuffer.cpp` and the draw order in `ProcessOpenGL` are a hand port in `demo/plugin.js`, and nothing checks it. Change any of those and change `demo/plugin.js` by hand. The shaders themselves are checked (`demo/tools/check_shaders.py`). v0.1.1's grow-only capacity is ported; the repeat guard is not (the page draws each frame once).
- `StoatworksAbout.h` and `ATTRIBUTIONS.md` are GENERATED by the backend's syncs
  (sync-about.py, sync-attributions.py); never edit them by hand.

## Browser demo

`demo/` is the page at **slope-demo.stoatworks-labs.com**, deployed from
`wrangler.toml` with `cf-run npx wrangler deploy` and by `deploy.yml` on a push to
main — no build step; what is committed is what is served. The host is a Worker
route plus a proxied `AAAA 100::` record (the zone is at its custom-domain limit).
`demo/vendor/` is copied in by
`~/Projects/infrastructure/stoatworks-backend/resolume-demo/sync.sh slope` and is not
a place to edit. The shaders in `demo/plugin.js` must stay the plugin's:
`python3 demo/tools/check_shaders.py` (run by `tools/verify.sh`). Serve it locally
with `python3 -m http.server` in `demo/`. See AGENTS.md, *The browser demo*.

## Diagnostics

`source/Diag.{h,cpp}` — log file only, no crash handler (this runs inside Resolume).
The folder and file are made by InitGL's first line, never by the constructor (from
v0.1.1; `SLOPE_LOG_DIR` redirects them for `--construct`).

    ~/Library/Logs/slope/slope.YYYY-MM-DD.log        (macOS)
    %LOCALAPPDATA%\slope\logs\slope.YYYY-MM-DD.log   (Windows)
