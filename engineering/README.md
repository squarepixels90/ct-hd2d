# Rendering and performance notes

[Open the player](https://ct-hd2d.pages.dev/) · [Back to the gallery](../README.md#returning-from-the-world-map) · [Battle lighting · 2 January](#when-the-battle-menu-opens) · [World-map returns · 27–30 December](#the-guardia-forest-bug)

## When the battle menu opens

**0.313beta · 2 January 2027 · Player `45d0cacbb9aa`**

Our first check asked whether a background was present. It passed even when the command window opened and the metal floor lost its reflections. [Compare the same battle frame](../GALLERY.md#what-survives-the-switch-to-battle).

Once the player confirms the map against the original frame, walking and battle now share the terrain renderer. They keep separate caches. Characters and menus are protected, and attacks draw over the scenery. A dedicated boss scene still uses its own background.

- **Six encounters:** All 7,466,951 exposed terrain samples matched the walking renderer. We checked another 3,660,345 protected samples, including actors and command windows. The comparison excludes fades, full-screen overlays and temporary palette flashes where applicable.
- **Three moving rooms:** We shifted the background through 256 offsets in each room to check that bridge fittings and lift machinery followed their platforms.
- **Room survey:** The new details appeared in 264 of 2,599 camera views, covering 89 of 463 room records. These counts measure only the new layer. Story events can change a room’s layout.

### Frame timing with the new details

Desktop WebGL, 16 warm-up frames followed by 96 measured frames per case. Each build contributed 1,536 measured intervals. The table shows the highest per-scene 95th percentile, not an average across scenes.

| Scenes | Draw time, before → after | Frame interval, before → after | Intervals over 25 ms, before → after |
| :--- | ---: | ---: | ---: |
| 7 walking routes | 13.0 → 13.2 ms | 16.8 → 16.8 ms | 0 → 0 |
| 9 combat samples | 8.4 → 8.3 ms | 16.8 → 16.8 ms | 0 → 0 |

These runs compare builds 255 and 257. **Entering a scene still costs more.** The slowest initial draw rose from 109.0 to 112.8 ms. During warm-up, one draw on the lava bridge crossed 25 ms in each build (36.7 → 38.8 ms). The steady frame intervals above do not include those draws. A physical iPhone and a full story playthrough remain untested.

## Behind the Pixels

[Watch the technical documentary](https://www.youtube.com/watch?v=RKeQ5MaqHFk) · 4:30 · English narration and captions

| Jump to | What to watch for |
| :--- | :--- |
| [0:00 · The same footsteps](https://www.youtube.com/watch?v=RKeQ5MaqHFk&t=0s) | Follow Crono’s feet as the light changes around him. |
| [0:20 · The original game](https://www.youtube.com/watch?v=RKeQ5MaqHFk&t=20s) | Where game logic ends and rendering begins. |
| [0:51 · The redraw experiment](https://www.youtube.com/watch?v=RKeQ5MaqHFk&t=51s) | Why a few extra pixels changed familiar faces. |
| [1:21 · Building the light](https://www.youtube.com/watch?v=RKeQ5MaqHFk&t=81s) | How water, steel and the ground beneath a sword strike catch light. |
| [2:35 · The frame budget](https://www.youtube.com/watch?v=RKeQ5MaqHFk&t=155s) | How 30 pictures per second can still follow 60 game steps. |
| [3:26 · Between frames](https://www.youtube.com/watch?v=RKeQ5MaqHFk&t=206s) | Can the renderer still identify the room when a spell fills the screen? |
| [4:05 · The way we remember](https://www.youtube.com/watch?v=RKeQ5MaqHFk&t=245s) | A final walk home. |

The film includes development footage and staged lighting studies. The **85.4% reduction** refers to fewer game ticks with an unverified background across five staged battles, not higher FPS. The [route tests below](#what-the-tests-count) compare a different pair of builds. The phone footage is a browser simulation, not a hardware benchmark.

## The Guardia Forest bug

**0.311beta · 27–30 December 2026**

The easiest way to miss our biggest rendering bug was to load the exact room where it happened.

![The same spot in Guardia Forest after returning from the castle, before and after the fix](../screenshots/0311-return-forest.png)

These are the previous and current public players, both with HD-2D enabled. Opening the forest in isolation gave us the sunlit path on the right. Crossing the world map first could give us the picture on the left. The difference was a value left in memory by the world map. In a field, the game also uses that location for menus. Our renderer saw a nonzero value, assumed a window was open and skipped the HD scenery.

The fix checks for known menu codes, active background layers and scene brightness before deciding what to draw. It still checks the map, colour palette and tile patterns. A black transition should stay black, and a real window must still cover the scenery. On the forest–castle round trip alone, that restored the background on **1,600 of 2,301 game ticks**.

## What runs on your device

Snes9x runs the Japanese game in WebAssembly. It handles input, story events, movement, damage and rewards. The HD-2D player uses the game’s graphics data to identify surfaces, light them and keep the original sprites and interface in front. Two rooms use pre-rendered Godot scenery with live actors. When the player cannot identify a scene, it can enhance the original frame instead.

We use AI as a development tool for coding, debugging and test design. The evidence we look for is a repeatable input sequence, a matching game outcome and a measurable change in the picture or timing. The player works offline with your own ROM. The [release trailer](https://www.youtube.com/watch?v=jvyd_4IAL4g) includes staged shots and music and sound effects generated with OpenAI Sound; we didn’t use trailer footage for these measurements.

## Four days of engineering

| Date | Problem | How we checked the change |
| --- | --- | --- |
| 27 Dec | A wake could spill onto the bank. | Checked the water on each side of a moving foot separately. A ripple can continue on one side and stop on the other. |
| 28 Dec | Hit effects need to follow actual damage. | Used confirmed hits to trigger weapon trails and compared [ice and fire on the same floor](../screenshots/0311-elements.png) four ticks after impact. |
| 29 Dec | Camera motion could pull text along with the scenery. | Compared flat and tilted frames, checking the pixels inside the dialogue band separately. Tested text at both the top and bottom of the screen. |
| 29 Dec | An update must not cost someone their progress. | Installed the old player, saved, updated, closed the browser, stopped the server and resumed offline. The manual save stayed byte-identical. We also interrupted an update to check that the old player still opened. |
| 30 Dec | Direct room loads missed a bug that depended on the previous map. | Replayed the same crossings on both builds and compared the renderer’s decision at each tick against the room sequence and battle results. |

## What the tests count

A **tick** is one step of the game, not a displayed frame. A **flag** means the renderer could not confidently match a background and marked that tick for review. It does not prove that a player saw a glitch. Menus, fades and flashes have their own classifications.

| Test set | Runs | Transitions | Game ticks | Flagged in 188 | Flagged in 191 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Connected routes | 53 | 113 | 67,488 | 7,592 | 0 |
| Staged battle sequences | 5 | 4 | 106,436 | 17,291 | 4,321 |

**Connected routes.** Three runs started at home. For the others we set the initial entrance in a disposable copy, then used normal game inputs. The paths crossed 79 distinct rooms. Nineteen routes regained HD backgrounds; the other 34 kept their previous classifications. Three ordinary victories ended on the same ticks and produced the same ten reward pages across builds.

**Staged battles.** We used a temporary high-level party to reach successive encounters, not to simulate natural progression. The game chose the enemies, damage, rewards and exits. The longest remaining flagged stretch lasted 469 ticks in room 107. A flag tells us where to look. It doesn’t mean the picture was wrong for 469 ticks.

**Cross-checks.** Chromium software rendering, WebGL and WebKit agreed on the recorded timelines. We checked actual draws at transitions, event boundaries and regular intervals: 2,187 samples per rendering path for build 191. Matching decisions are not a pixel-by-pixel check of the entire game.

[Download the 58 run summaries](route-checks.csv) · Each row records one run. Subtract flagged ticks in 191 from those in 188 to get recovered ticks. Count rows with a positive difference within each test set to find improved routes.

### How to check the numbers

The timing and route comparisons use two development builds, not the two public screenshots above. The source fingerprints are `d153be02b613` (188) and `dda919cb23e1` (191). These identify the inputs to the player build, not commits in this gallery repository.

For example, filter the route data to `castle-approach`. The first build flagged 1,600 ticks and the second flagged zero. A route only counts as recovered if the new decision is HD **and** the run still matches the recorded room order, movement, battle damage and reward sequence. We reject comparisons when the underlying game outcomes differ.

## Frame pacing

![Paired WebKit frame intervals on seven world-map routes. The largest increase was in Zeal, from 18 to 28 milliseconds.](return-pacing.svg)

Builds **188** and **191** are internal snapshots of 0.311beta. The older one sometimes skipped the HD pass. The comparison measures the experience before and after the fix, not the speed of two renderers doing identical work.

We ran the tests locally on Linux. Each scene used one game step per draw, 16 warm-up draws and 96 measured draws. We sorted the 96 intervals and took the 92nd smallest for the 95th percentile (p95). WebKit figures are medians of three paired runs. Chrome Canvas and Chrome WebGL each had one pair.

- **Draw time** measures the work the player submits. It does not tell us when the GPU finishes.
- **Frame interval** measures the time between browser animation callbacks, including scheduling delays. Our 18 ms target is a diagnostic threshold, not a guarantee of 60 fps.
- **Long gaps** count intervals over 25 ms. In Zeal the WebKit count went from 0 to 12 per 96 samples. That is a better clue to visible stutter than a short average alone.

Across **all 39** measured windows, 28 met the WebKit p95 target in build 191, down from 30. The battle results window improved from 24 to 17 ms, but the battle exit window stayed at 26 ms. The renderer now recalculates shadows near changed tiles instead of across the entire map. We compared cached output with fresh draws in 1,998 cases, including 300 changes to palettes, patterns or maps. That verifies the picture, not a speedup in every scene.

[Frame-pacing data](frame-pacing.csv) · Two rows per window, one per build. The first seven pairs feed the chart. The room number alone is not a unique test: an attack and a battle exit can use the same room.

## One minute of scrolling

![Three paired WebKit runs. The new build was slower in runs one and two and faster in run three. Median displayed rate fell from 58.92 to 56.23 fps.](scrolling.svg)

A seven-second WebKit scroll measured 58.74 fps in build 191. We also ran three one-minute pairs, reversing the order for the second pair. The median fell from **58.92 to 56.23 fps**, and the median count of gaps over 25 ms rose from **49 to 76**. Both builds slowed down in the third pair, and the newer build came out ahead that time. Three pairs don’t establish the cause.

[All six scrolling runs](scrolling.csv) · These are desktop Linux results. WebKit on Linux is not a physical iPhone or iPad test. Longer runs on real devices and the remaining battle transitions are still open work.

## Try the crossing yourself

1. [Open the HD-2D player](https://ct-hd2d.pages.dev/) with your Japanese ROM. In 600 A.D., walk from Guardia Forest to the castle, talk to the guards and return.
2. Watch the path under the trees. Press **Space** to compare the live frame with the original. Check that the light returns without covering the dialogue box.
3. If it disappears, use **Settings → Advanced → Debug → Scene check → Start check**, repeat the route, then **Stop check → Save report** before reloading.
4. [Report the issue](https://github.com/squarepixels90/ct-hd2d/issues/new) with your browser, device, location and steps. The optional report stays local unless you attach it. Please don’t upload a ROM or save.

The public data here are test summaries, not raw frame traces or the private development harness. A player’s Scene check samples displayed frames and can skip game ticks, so its totals need not match an automated run.
