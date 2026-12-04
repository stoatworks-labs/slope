# Slope user guide

Slope is **a one-bit delta modulator run along the scan line, for [Resolume](https://resolume.com)
Arena and Avenue**, as an FFGL effect. It runs every scan line of your picture through a CVSD
coder, one bit per sample, and shows you what the decoder at the other end makes of the bits.

CVSD (continuously variable slope delta) is the codec of military and Bluetooth voice, which
explains a fair bit about Bluetooth voice. Slope doesn't paint smears or noise onto a clip. Hard
edges arrive as ramps smeared along the scan, flat areas carry a fine two-sample dither, an
adaptive step trades one for the other, and a flipped bit throws the rest of the line. None of it
is drawn: it all falls out of the one rule.

![A test card through the coder with bit errors: colour bars whose left edges smear rightwards into ramps, a grey ramp, and streaks that fade to the right where a received bit was wrong](hero.png)

*The repo's test card through the plugin, rendered by the offline harness rather than captured
from Resolume: RGB, two pixels a sample, a 1/64 step adapting to 1/8, and one received bit in a
thousand flipped. Every streak is one wrong bit, fading on the integrator's leak.*

> **Before you rely on this:** this is **v0.1.1**, and it's still early days. I've
> measured the coder rather than taking it on trust, with a harness that drives the real plugin
> class and reads each claim back out of the picture it made, at two rasters. A step edge of 8.5,
> 13.5 and 27.5 steps climbs in exactly 9, 14 and 28 samples from the predicted sample, at whole-
> and part-sample edge positions. A flat field's idle pattern has period two and one step
> peak-to-peak, sample for sample, with zero error over thousands of samples. Every step of an
> 11-bit run follows the stated syllabic law to 0.000 of tolerance, and a forced bit error fades on
> time constants fitted at 64.02 and 256.0 samples against 64 and 256. Every pixel of noise matches
> a serial double-precision run of the same recurrence, with a tolerance of **zero** in the settings
> where float arithmetic is exact, a vertical scan is the horizontal one transposed, bit for bit,
> and nine faults put in on purpose are shown to make those checks fail. All 12 controls are shown
> to change the picture. On macOS, Resolume has only driven v0.1.1 through Arena's REST API: it
> loads in Arena 7.29, and its six presets are listed, each recalls exactly, and each was drawn
> there as a still on a test picture, never watched moving. The fleet's own test host, `oxbow`,
> has run it for 120 frames.
> On Windows, a build of v0.1.0 loads, registers and renders in Resolume Arena 7.27.1 on
> software rendering (win-lab, Mesa llvmpipe, no GPU): all 18 host controls match the declaration
> and all 13 that take a value move the picture, which is 9 of the fleet gate's 9 checks. Software
> rendering says nothing about a GPU or about speed. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.
> Try it on a spare layer before you put it in a show.
>
> This codebase was created with AI assistance, directed and reviewed by a human author.

---

## Installing

Every download carries one effect, **SW Slope**. Drop it into Resolume's effects folder and
restart Resolume:

```
macOS    ~/Documents/Resolume Arena/Extra Effects/
Windows  %USERPROFILE%\Documents\Resolume Arena\Extra Effects\
```

Avenue uses the same layout under its own folder name. The effect then appears in the effects
browser as **SW Slope**.

The macOS download is a universal build (Apple silicon and Intel), as a `.dmg` or a `.zip`. The
Windows download is an x64 installer or a `.zip`. It isn't code-signed, so the installer trips
SmartScreen once: **More info** → **Run anyway**.

---

## One bit per sample

A delta modulator is the simplest codec there is. Every sample, the encoder asks one question (is
the input **above or below my current guess?**) and sends the answer as one bit. The decoder at
the other end has the same guess, and steps it up for a 1 and down for a 0. That's the whole
channel: one bit a sample, with no levels and no words.

The guess can only move one step per sample, and everything you see follows from that:

- **Slope overload.** A hard edge is a jump the guess can't make in one sample. It climbs one step
  a sample until it catches up, so a step of height h arrives as a **ramp h/Δ samples long**,
  smeared along the scan. Big edges smear further than small ones; a bright object on black grows
  a ramp on its left edge and falls away on its right.
- **Granular noise.** On a flat area the guess overshoots, comes back, overshoots: the bits
  alternate and the guess **hunts one step either side** of the true level. A fine two-sample dither
  wherever the picture is smooth.
- **Adaptation.** CVSD watches the last few bits. A **run** of identical bits means the guess is
  falling behind, so the step grows; alternating bits mean it's hunting, so the step shrinks back.
  A bigger step shortens the ramp and coarsens the hunt after the edge, because the step it grew to
  takes time to fall back. Adaptation Rate moves the balance, and **no setting removes both**.
- **Bit errors.** A received bit that was flipped moves only the *decoder's* guess, by two steps.
  Nothing corrects it: the rest of the line is wrong by that much, fading only as the integrator
  leaks, so a wrong bit is a **streak** trailing along the scan.

Slope runs one such coder along every line of the picture (or down every column), one sample per
`Pixels/Sample` pixels, every frame. Every line starts its coder from the blanking level with the
smallest step, so **the left edge of every line is itself an edge**, climbing, and a bright
picture against the left margin ramps in.

---

## Start here

Put SW Slope on a clip or a layer with footage that has hard edges and some flat colour. At the
defaults (two pixels a sample, a 1/64 step adapting up to 1/8, a light reconstruction filter, no
errors) a 1080p picture comes out **coded but recognisable**: a soft horizontal texture, softened
edges, a little dither in the flat areas. It's meant as a starting point rather than the look.

Then:

1. **Pixels/Sample → 4 or 6, Adaptation Rate → 0.** A fixed small step at a coarse pitch: every
   edge is now a ramp a good part of the way across the picture, and flat areas hunt. That's slope
   overload in its pure form.
2. **Adaptation Rate back up, slowly.** The ramps shorten as the step learns to grow; the hunt
   after each edge widens. Watch the trade happen.
3. **Bit Errors → 0.5.** One received bit in a thousand flipped, fresh every frame: streaks
   appear, each one fading rightwards. **0.75** is one in a hundred and the picture is full of them.
4. **Leak → 0** with errors on. No leak: a wrong bit stays wrong to the end of the line. **Leak →
   1**: four samples, and the streaks heal almost at once, but the coder can no longer hold a flat
   area's level either.
5. **Channels → RGB.** Three coders, and each primary smears on its own, so edges fringe. **Y+C**
   codes the colour difference at half the sample rate and holds it between samples.
6. **Show Bits on.** The received bitstream itself, one primary per coder.

Every slider is declared to the host as 0 to 1 (Pixels/Sample is a real integer). The value each
position stands for is given with each control below. Resolume's own preset menu has six starting
points as well: see *Presets in Resolume's preset menu*.

---

## The Coder group

The coder itself. All of it is in **samples**: one sample is `Pixels/Sample` pixels along the scan,
whatever your resolution, so the same settings give the same look in samples at 720p and at 4K,
and a different look in pixels.

**Step Size** — the smallest step, Δmin, as a fraction of the full range: **2^(−8 + 4v)**, from one
8-bit code (1/256) at 0 to sixteen codes (1/16) at 1. Default **0.5, which is 1/64**. This is the
step the coder falls back to on a flat area, so it sets the size of the dither, and it's the floor
the ramp's speed can't go below.

| Slider | step | a full-range edge takes |
| --- | --- | --- |
| 0 | 1/256 | 256 samples |
| 0.25 | 1/128 | 128 samples |
| 0.5 | 1/64 | 64 samples (the default) |
| 0.75 | 1/32 | 32 samples |
| 1 | 1/16 | 16 samples |

Those are the ramp lengths with **no adaptation**. With adaptation the step grows during the ramp
and it's shorter: the harness measures a 0.3 edge at 20 samples fixed and 4 adapting, at the
defaults.

**Max Step** — how far adaptation may grow the step: **2^(−6 + 6v)**, from 1/64 at 0 to the whole
range at 1, and never below Step Size. Default **0.5, which is 1/8**. At the default a run can
grow the step eightfold; at 1 the coder can cross the whole range in one sample once it has learnt
to.

**Adaptation Rate** — what one run of identical bits adds to the step: **v × Max Step / 8**.
Default **0.5**, a sixteenth of Max Step per run. **0 is a fixed step**: the coder is a plain
delta modulator, and Max Step and Run Length do nothing. Higher is faster adaptation: shorter
ramps, a coarser and longer hunt after each edge.

**Run Length** — the run detector's window: **3 bits** (the default) or **4 bits**. The step grows
when the last J bits are all the same. Four bits is a stricter detector: it fires later on an edge
and less often by accident on texture, so ramps are a little longer and flat areas a little
quieter.

**Leak** — the integrator's time constant, in samples: exactly **no leak at 0**, otherwise **4 ×
2^(10(1 − v))**, from 4,096 samples just above 0 down to 4 at 1. Default **0.4, which is 256
samples**. The decoder's guess leaks toward mid-grey on this time constant, and so does the
encoder's, so the two stay matched; a bit error's offset dies on it too. The step's own filter (the
syllabic filter) leaks four times faster, so the step falls back within a line while a level holds
across many.

| Slider | integrator | syllabic | what it does to a wrong bit |
| --- | --- | --- | --- |
| 0 | none | none | stays wrong to the end of the line |
| 0.2 | 1,024 samples | 256 | fades over most of a 1080p line at 2 px/sample |
| 0.4 | 256 samples | 64 | the default: fades over a few hundred pixels |
| 0.7 | 32 samples | 8 | a short streak |
| 1 | 4 samples | 1 | heals in a few samples — and flat areas shimmer |

The leak rests at **mid-grey**, the bias point of an AC-coupled decoder. A codec built for speech has
no DC to hold; a picture is mostly DC, so on a flat area away from mid-grey the coder spends bits
fighting the leak, and with a short Leak and a small step it can't hold black or white at all: the
step adapts and the flat area shimmers. The default holds a 1/64 step against full white with a bit
to spare. That's the physics of putting DC through CVSD, and Leak is where you decide how much of
it you want.

---

## The Sampling group

**Pixels/Sample** — how many pixels along the scan are box-averaged into one sample, **1 to 16**; a
real integer. Default **2**. This is the coder's sample rate against your picture: at 1 a 1080p
line is 1,920 samples and the ramps are short in pixels; at 16 it's 120 samples and the same ramp
in samples stretches across the frame. It's the coarsest control on the look, and the cheapest,
since fewer samples means fewer draws.

**Scan** — **Horizontal** (the default; each row is a line, the scan runs left to right) or
**Vertical** (each column is a line, the scan runs top to bottom). The same coder, so the ramps
fall down the picture instead of along it, and the *top* margin is the edge every line climbs from.
The harness checks that a vertical scan is exactly the horizontal one transposed.

**Channels** —
- **Luma** (the default): one coder on brightness (Rec. 601 luma); the picture's own colour
  difference is carried through uncoded and added back. The picture keeps its colour clean and only
  its brightness is coded.
- **RGB**: three coders, one per primary. Each smears and hunts on its own, so edges fringe where
  one primary's ramp is longer than another's, and a bit error is a streak of one colour.
- **Y+C**: luma at the sample rate, and Cb and Cr at **half** the sample rate, each coded on the
  even samples and held on the odd ones, as a real system would. Colour edges are softer than
  luma edges and a chroma bit error is a coloured streak.

All three modes are the same coder; Channels decides what it codes.

---

## The Channel group

**Bit Errors** — the fraction of received bits flipped: **none at 0**, otherwise **10^(−5 + 4v)**,
from one in a hundred thousand just above 0 to one in ten at 1. Default **0**. The flips fall where
an integer hash of the frame, line, sample and coder says, so they're fresh every frame and the
same for the same frame. The harness counts them and finds the stated rate.

Resolume draws each moment more than once, for its preview, its output and its thumbnails. From
v0.1.1 every draw of a moment shows the same errors: the plugin reads Resolume's clock only to
tell a second draw of a moment from a new frame. Before, each draw met fresh errors, so the preview
and the output showed different streaks. If the clock stands still for more than eight draws,
every draw counts as a new frame again, so the errors never freeze; in a host with no clock every
draw is a frame, as before.

| Slider | rate | what it looks like at the defaults |
| --- | --- | --- |
| 0 | none | a clean channel |
| 0.25 | 1 in 10,000 | a streak here and there |
| 0.5 | 1 in 1,000 | a few streaks on every frame |
| 0.75 | 1 in 100 | the picture is full of streaks |
| 1 | 1 in 10 | the picture is mostly wrong |

A flipped bit moves the decoder's guess by **two steps** (it went the wrong way instead of the
right way) and nothing puts it back but the leak. So the streak's length is Leak's, and its
brightness is the step's at the moment it happened: errors on an edge, where the step has grown,
are brighter than errors on a flat area.

---

## The Decoder group

**Reconstruction** — the decoder's low-pass filter, a one-pole with a time constant of **2^(6(1 −
v)) − 1** samples: 63 samples at 0, **1.83 at the default 0.75**, and **none at 1**, the bare
staircase with every step visible. A real decoder has this filter to take the dither out of the
reconstructed signal; here it's a control. Heavier smooths the hunt and softens everything along
the scan; lighter shows the coder's steps as they are.

**Show Bits** — off by default. Instead of the decoded picture, draws **the received bitstream**:
white for a 1, black for a 0, one primary per coder (grey in Luma mode, since there is one coder).
Flat areas are an alternating pattern; a ramp is a run of one colour; a flipped bit is one wrong
sample in the pattern. It's a way to see what the channel is carrying, and a look in its own
right: the picture is in there as runs against a fine checker.

---

## The Output group

**Mix** — the coded picture against the untouched clip, 0 to 1; **1 by default**. Zero is the clip
as it arrived. The output carries the clip's own alpha, and Show Bits goes through Mix too.

On a keyed or transparent clip, the coder sees the transparent parts as black, so its dither, a
smeared edge and a bit error's streak all run into them. From v0.1.1 the coded colour is held to
each pixel's own opacity: nothing lands in a transparent area, a half-transparent pixel gets at most
half its brightness, and Show Bits leaves the hole empty. Before, all of that reached the layer
below as a faint glow. Opaque pixels are exactly what v0.1.0 made.

---

## Presets in Resolume's preset menu

From v0.1.1, Resolume's own preset menu, the dropdown at the top of the effect's panel, has six
presets for SW Slope. Slope has no Preset control of its own, so all six are Arena-only. Each sets
every control but **Mix**, and all six use a **Run Length** of 3 bits:

- **Channel Noise**: RGB at two pixels a sample, a 1/64 step adapting to 1/8, the default leak and
  filter, and one received bit in a thousand flipped (Bit Errors 0.5). Three coders, each with its
  own streaks.
- **Bad Link**: the same, with one bit in a hundred flipped (Bit Errors 0.75) and a long leak
  (Leak 0.2, 1,024 samples), so the streaks run far along the line before they fade.
- **Slope Overload**: Luma at four pixels a sample, a small fixed step (Step Size 0.25, which is
  1/128, and Adaptation Rate 0) and no errors. The step can't grow, so edges can't keep up: every
  one is a long ramp, and flat areas hunt finely.
- **Bare Staircase**: RGB at eight pixels a sample, the biggest step (Step Size 1, 1/16, adapting up
  to about 1/4) and no reconstruction filter (Reconstruction 1). The raw stairs, every step
  visible.
- **Vertical Y+C**: scanned down the picture (Scan Vertical) in Y+C at three pixels a sample, with
  faster adaptation (0.75), a short leak (Leak 0.6, 64 samples), a heavier filter (Reconstruction
  0.5, 7 samples) and light errors (Bit Errors 0.25, one in ten thousand). Ramps fall down the
  picture and colour edges lag behind brightness.
- **Bit View**: Show Bits on, RGB at two pixels a sample, no errors. The bitstream itself, one
  primary per coder.

`presets/arena.json`, in the source, has the exact names and values; the groups above say what
each value does. Some values in a preset are only there to make it complete: Max Step and Run
Length do nothing at Adaptation Rate 0, Bit Errors at 0 means none, and Reconstruction at 1 means
no filter.

There's nothing to install. The first time Arena or Avenue loads Slope, it writes them into
`Documents/Resolume Arena/Presets/Video Effects/SW Slope/` (Avenue's own folders in Avenue) before
Resolume reads that folder, so they're there on the first launch. Loaded anywhere but Resolume, it
writes nothing. They leave **Mix** and Arena's own Opacity alone. Slope only replaces a preset it
wrote and you haven't changed: edit one and yours stays, delete one and it stays gone. Delete the
whole `SW Slope` folder to get them all back the next time Resolume starts, or set the environment
variable `STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

---

## How it works

Once a frame, three passes on the GPU, nothing on the CPU:

1. **Sample.** The picture is box-averaged into one texel per sample per line: luma, the three
   primaries, or Y with Cb and Cr averaged over the pair of samples they will be coded on.
2. **Code.** The recurrence runs along every line at once. GLSL has no way for one shader to write a
   whole line, so each line is cut into **chunks of 32 samples** and there is one draw per chunk in
   scan order: every fragment re-runs the coder from its chunk's first sample (whose state the
   previous draw wrote) up to its own. The state at every chunk boundary is exactly the serial one,
   so this is the serial coder, not a windowed approximation of it. Encoder, channel, decoder and
   reconstruction all run in this pass.
3. **Display.** Each output pixel reads the decoder's guess (after its own bit) at its sample, or the
   received bit, and puts it back on the picture, held to the pixel's own opacity.

Nothing carries from one frame to the next except a frame counter that seeds the bit errors, so a
change of resolution can't lose anything. From v0.1.1 the plugin reads Resolume's clock, but only to
move that counter once per moment rather than once per draw; nothing moves with time.

The plugin also leaves Resolume's drawing state as it found it. From v0.1.1 it saves what it
changes on the way in and puts it back on the way out, and turns off blending, scissor, depth test
and culling for its own passes, so a host that leaves one of them on can't corrupt the coder's
state. Before, it could leave textures and settings changed for whatever Resolume drew next.

Why chunks rather than a window that restarts from a fixed state a few hundred samples back: the
idle pattern on a flat field is a two-cycle, and *which phase* of it a given sample is on is a
memory of the whole line before it: every edge's climb sets it, and no leak erases it. A window
restarted from a fixed state gets that phase from its own start, so on a flat field every window is
identical and the granular noise vanishes entirely. The harness carries that restart as a negative
control, and it fails.

---

## Performance

Measured by the offline harness on an M4 Max at the defaults, best of three runs of 60 frames
after a warm-up, on a GPU shared with other work:

| | ms/frame | % of a 60 fps frame | RGB, 1 pixel/sample |
| --- | --- | --- | --- |
| 1280×720 | 0.60 | 3.6% | 1.41 |
| 1920×1080 | 1.21 | 7.2% | 2.73 |
| 3840×2160 | 2.89 | 17.4% | 7.84 |

The cost is the number of draws, one per 32 samples of the scan (120 at 4K horizontally at one
pixel a sample, 30 at the default two), and each one is cheap. Vertical scan at 4K is 68. A coarser
Pixels/Sample is proportionally cheaper; RGB and Y+C run three coders in the same draws. Those
are v0.1.0's figures, and v0.1.1 leaves them unchanged.

GPU memory is five RGBA32F textures: one of samples × lines, and two pairs of samples × lines ×
coders. In RGB at one pixel a sample they come to about 430 MB at 1080p and about 1.7 GB at 4K; at
the defaults (Luma, two pixels a sample), about 83 MB and 330 MB.

Up to v0.1.0, every change of Pixels/Sample, Channels or Scan reallocated all five, so sweeping
Pixels/Sample stuttered: about 4 ms a change at 1080p in RGB and 19 ms at 4K. From v0.1.1 the
buffers only grow: a change that fits in what's already there costs nothing extra, and once 300
draws in a row have needed a quarter of the space or less, they shrink to fit, once. Toggling
Pixels/Sample between 1 and 2 every frame in RGB took 3.0, 6.6 and 25.3 ms a frame at 720p, 1080p
and 4K, and now takes 1.13, 2.21 and 6.35 ms.

Nothing was timed inside Resolume, and nothing was timed on Windows.

---

## If it looks wrong

**It barely does anything.** The defaults are gentle at 1080p. Raise Pixels/Sample, lower Step
Size, or turn Adaptation Rate to 0, and the ramps come out. Check Mix.

**Everything smears to the right and the picture is mush.** A small step at a coarse pitch with no
adaptation: that's slope overload doing what it does. Raise Step Size or Adaptation Rate,
or lower Pixels/Sample.

**Flat areas crawl or shimmer.** A short Leak, especially with a small step: the coder can't hold
a level away from mid-grey. Lengthen Leak (lower the slider) or raise Step Size.

**The left edge of everything ramps in from black.** That's intended: every line starts its coder
at the blanking level. A coarser pitch or a smaller step makes it longer.

**Streaks that weren't in the clip.** Bit Errors is above 0.

**The streaks never fade.** Leak is at 0.

**Colour fringes on edges.** Channels is RGB: each primary ramps on its own.

**The picture is a grey checker with the clip faintly in it.** Show Bits is on.

**The colours went strange in Y+C.** Chroma is coded at half rate and held, so colour edges lag
luma edges by a sample and a chroma bit error is a coloured streak. That's the mode.

**The preview and the output show different streaks.** From v0.1.1 they shouldn't. Resolume draws
the same moment again for the preview, the output and a thumbnail, and each of those used to get
its own bit errors. If you still see it, it's a bug worth reporting, with the host and version.

**A keyed clip glows over the layer below.** From v0.1.1 it shouldn't: the dither, smears and
streaks the coder runs into a transparent area are held to that area's opacity, which is none.
Before, they showed up as a faint light over whatever was underneath, and Show Bits filled the
hole.

**It stutters when you move Pixels/Sample, Channels or Scan.** From v0.1.1 it shouldn't. Each
change used to reallocate the buffers (hundreds of megabytes in RGB at one pixel a sample); now
they only grow, so a change back to a smaller setting costs nothing extra.

**Resolume stalls for a moment when you add the effect.** From v0.1.1 it shouldn't: creating the
effect used to start a shell command, a few milliseconds' work, and now takes microseconds.

**SW Slope isn't in the effects browser.** Check the folder under Installing, and that Resolume
was restarted.

**The effect does nothing at all.** A shader that won't compile looks just like that, and the
actual message is in the log:

```
macOS    ~/Library/Logs/slope/slope.YYYY-MM-DD.log
Windows  %LOCALAPPDATA%\slope\logs\slope.YYYY-MM-DD.log
```

It records the build that was loaded, the GL vendor, renderer and version at load, which pass
failed to compile if one did, and a buffer that couldn't be allocated. From v0.1.1 the folder and
the file are made when the plugin first sets up its graphics, not when Resolume creates it, and on
macOS an apostrophe in your home folder's name no longer stops the log being written.

Before v0.1.1, a host that left a pixel-upload buffer bound made every buffer allocation fail, so
the effect failed every frame. From v0.1.1 the plugin sets its own drawing state for its passes and
gives Resolume's back afterwards.

---

## Known limits

- **In Resolume, only driven through Arena's REST API.** On macOS, v0.1.1 loads in Arena 7.29
  and its six presets are listed, recalled exactly and drawn as stills on a test picture; nobody
  has watched it moving in Arena's window. I haven't tested how the twelve controls read in the
  inspector there. The v0.1.1 fixes are proven by the harness, not in Resolume. v0.1.1 on
  Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.
- **Lines are independent.** A real serial system carries its state through the blanking interval;
  here every line restarts from black with the minimum step. That's what lets the GPU run the
  lines side by side, and it's why the left (or top) margin is an edge.
- **The leak rests at mid-grey**, so flat black and white cost the coder bits to hold, and with a
  short Leak they shimmer. See the Coder group.
- **Y+C chroma is held between its samples**, not interpolated.
- **No audio input, and no Preset control**: the six presets are only in Resolume's own menu.
  No OpenFX version.
- **Only ever run on an Apple M4 Max**, although the macOS build contains an Intel slice. On
  Windows, see the note at the top of this guide.
- **There's a browser demo** at [slope-demo.stoatworks-labs.com](https://slope-demo.stoatworks-labs.com).
  It runs the plugin's own shaders in WebGL2 with the draw schedule ported to JavaScript, and the
  page lists what it doesn't reproduce.
- **Checked at up to 1920×1080**, and only timed at 4K.

---

## About

The last group, **About**, carries the plugin's name, version, licence and maker, and buttons
that open this user guide ([stoatworks-labs.com/software/slope/guide/](https://stoatworks-labs.com/software/slope/guide/)),
the project page, the source on GitHub and the support page in your browser.

## Reporting something

[github.com/stoatworks-labs/slope/issues](https://github.com/stoatworks-labs/slope/issues).
A screenshot, the Step Size, Adaptation Rate, Leak, Pixels/Sample and Channels settings, and the
composition's resolution are usually enough. If the effect did nothing, attach the log.
