# Chrono Trigger HD-2D · 0.313beta

**[Play HD-2D](https://ct-hd2d.pages.dev/)** · [Play Classic](https://ct-hd2d.pages.dev/classic/) · [Release trailer](https://www.youtube.com/watch?v=jvyd_4IAL4g) · [Behind the Pixels](https://www.youtube.com/watch?v=RKeQ5MaqHFk) · [Gallery](GALLERY.md) · [Performance & tests](#engineering-and-performance)

**What if sunlight reached across Crono’s bedroom, but Crono still looked exactly as you remember him?**

This unofficial browser player adds light, depth and reflections to the Japanese Super Famicom edition of *Chrono Trigger*. The original game still controls the story, movement and battles. **Bring your own Japanese ROM** (`.sfc` or ZIP). It stays on your device.

![Original and HD-2D: Crono asleep, the cat in the middle of the room and his mother at the stairs](screenshots/room-comparison.png)

*The same moment in Truce, with the original picture on the left and HD-2D on the right.*

[Start playing](#start-playing) · [What’s new in 0.313beta](#through-the-windows) · [Report a problem](#report-a-missing-background) · [Release history](#release-history)

## Start playing

> If your browser shows a security warning, close the page. Keep Safe Browsing enabled and check [Google’s site status](https://transparencyreport.google.com/safe-browsing/search?url=ct-hd2d.pages.dev) before trying again.

1. Open [HD-2D](https://ct-hd2d.pages.dev/) or [Classic](https://ct-hd2d.pages.dev/classic/) in your browser. You don’t need to download the GitHub repository.
2. Select **Open local ROM** and choose your own Japanese game file. The player reads it in your browser without uploading it. In HD-2D, press **P** to pause, then **Space** to compare the same frame in both styles. Press **V** to try the 3D camera on supported maps.
3. For offline play, wait for **Ready for offline play** before disconnecting. To update an installed copy, open it online, wait for the same message, then reopen it.

### Continue your journey

In HD-2D, open the ROM in the same browser and choose **Continue · Automatic** or **Load manual save**. After you start fresh, import a save or restore another journey, the next successful autosave keeps your last valid autosave as **Previous journey**. Only one previous journey is kept.

Before switching devices or clearing browser data, use **Settings → Saves → Export save**. Updating the player doesn’t require clearing your data.

<details>
<summary><strong>Playing on a phone</strong> · Touch controls and Theater Mode</summary>

[![Mobile Theater Mode with the directional pad on the left, the game in the centre and action buttons on the right](screenshots/mobile-theater.jpg)](https://www.youtube.com/watch?v=8PBFdJ-rOrk&t=67s)

Turn your phone sideways and enable **Theater Mode** to put the controls beside the picture. [Watch the controls at 1:07](https://www.youtube.com/watch?v=8PBFdJ-rOrk&t=67s). The trailer used touch input in an emulated mobile browser, not a physical phone.

</details>

## Inside 0.313beta

### Through the windows

**2 January 2027** · Walk past the windows in Zeal Palace. The islands drift behind the arches as Crono climbs the stairs. In Tyrano Lair, the opposite needs to happen: the chains must stay fixed to the bridge while the lava moves below.

![Zeal Palace before and after the update, with distant islands visible through the arched windows on the right](screenshots/0313-zeal.jpg)

**When a battle starts**, watch the floor as the command window opens. On confirmed maps, the player now draws the same reflections, shadows and moving scenery you saw while walking. Special boss backgrounds keep their own artwork.

[Compare four more scenes](GALLERY.md#through-the-windows) · [How we tested battle lighting](engineering/README.md#when-the-battle-menu-opens)

### Guardia Forest and Castle

In Guardia Forest, overlapping treetops now follow the path into the side clearing and stay in place as a battle begins. Visit the castle in 600 and 1000 AD to compare the banners behind the shields. Look between the thrones for a star woven into the carpet.

- **Lighting** — Lamps brighten gradually as you walk indoors. At the fair, the leader’s lantern stays lit as visitors pass.
- **Terrain** — WebGL and Software HD share painted snowdrifts, dunes and rooftops. Look for grass along the paths in the Forest Maze and bolts in the floor plates of Arris Dome.
- **Framing** — All maps keep the original 256 × 224 picture from 0.312.1. Fullscreen and Theater scale it at 8:7.

**Known issue** — Intermittent flicker at the fair and indoors still needs testing in Chrome on a physical iPhone.

**Updating an offline copy?** Save first, open the player online and wait for **Ready for offline play**. Reopen it and check for **0.313beta** on the launch screen or in [Updates](https://ct-hd2d.pages.dev/#changelog). Keep your browser data to preserve local saves.

### Depth behind the grating

In 2300 A.D., look through the steel grating as you walk. The machinery below scrolls more slowly than the deck under your feet. With reduced motion enabled, the two layers keep moving together.

In Kajar, the balcony rail casts a shadow over the bookshelves below. In Village Square, follow the last party member past a wooden post. Their shadow disappears behind the timber and returns as their boots clear the post.

### Returning from the world map

Walk from Guardia Forest to the castle in 600 A.D., talk to the guards and come back. The canopy light now returns with you. Both pictures below use HD-2D: the difference is the fix, not a change of graphics mode.

![Guardia Forest after the return trip. The previous build loses the canopy lighting; the update restores shafts of light across the path.](screenshots/0311-return-forest.png)

[See the crossing in Truce Canyon and Zeal](GALLERY.md#returning-from-the-world-map) · [How we found the bug](engineering/README.md)

### Footsteps and shadows

Droplets leave little rings in shallow water, grass springs back and powder settles around footprints in snow. Walk under a branch and one shoulder can pass into shade while the other stays in sunlight.

![The same step in three surface tests: a ripple in shallow water, bending grass and a print in snow.](screenshots/0311-footsteps.png)

[Explore lighting and terrain](GALLERY.md#light-and-terrain) · [Compare morning and moonlight](GALLERY.md#a-day-in-truce)

### Battle effects

A weapon trail follows the attacker even when a teammate’s command window opens. More of the ground stays lit as the background scrolls behind a spell. These shots show Yakra **four game ticks after damage**, with ice spreading across the floor and fire rising above it.

![Yakra on the same stone floor four ticks after each hit, surrounded by blue shards on the left and rising embers on the right.](screenshots/0311-elements.png)

For a steady view without losing the lighting, turn off **Settings → Picture → Cinematic camera motion**.

[Compare team attacks and spells](GALLERY.md#battle-effects) · [Full update log](https://ct-hd2d.pages.dev/#changelog) · [Release notes](https://github.com/squarepixels90/ct-hd2d/releases/tag/0.313beta)

## Engineering and performance

### Behind the Pixels · Technical documentary

[![Watch Behind the Pixels on YouTube: Crono crosses the same forest path in the original and HD-2D views.](screenshots/behind-the-pixels.jpg)](https://www.youtube.com/watch?v=RKeQ5MaqHFk)

**[How We Brought Chrono Trigger into 2026 Without Rewriting the Game](https://www.youtube.com/watch?v=RKeQ5MaqHFk)** · 4:30 · English captions

Why did we put hundreds of redrawn poses back in the archive? Can we draw half as many frames without slowing down a battle? Follow one game frame from the original ROM to the finished picture, or [jump to a chapter](engineering/README.md#behind-the-pixels).

### How the player works

Snes9x runs the game locally in WebAssembly. The renderer reads the live scene to distinguish ground, sprites and menus. Selected locations have custom scenery; elsewhere the player enhances the original frame. We use AI to help write code and tests. No AI service generates gameplay frames or decides battle outcomes.

**2 January 2027** · We compared the ground under the party in six battles with the walking view. All **7,466,951 exposed terrain samples** matched. [See the frame timings and what the test excludes](engineering/README.md#when-the-battle-menu-opens).

**27–30 December 2026** · We tied effects to footsteps and confirmed hits, checked that camera motion left dialogue still, and tested save recovery across offline upgrades. Then we replayed **53 routes through 79 rooms**. Crossing the world map exposed missing backgrounds on **19 routes** that direct room loads had missed.

### What did the fix cost?

![WebKit frame intervals before and after the fix. Four scenes met the 18 ms target. Forest Maze rose from 17 to 24 ms, Kajar from 18 to 23 ms and Zeal from 18 to 28 ms.](engineering/return-pacing.svg)

The older build sometimes ran faster because it skipped the lighting. After the fix, four of seven WebKit scenes met the 18 ms target. Zeal went from 18 to 28 ms. Chrome Canvas and WebGL measured 16.7–16.8 ms across the seven scenes in one paired run each.

The chart compares two development builds of 0.311beta on Linux, not phones. The 95th percentile means roughly 95% of measured frame intervals were at or below that time.

**[Read the engineering report](engineering/README.md)** · [39 timing comparisons](engineering/frame-pacing.csv) · [Route results](engineering/route-checks.csv) · [One-minute scrolling tests](engineering/README.md#one-minute-of-scrolling)

## Report a missing background

1. With the game loaded, open **Settings → Advanced → Debug → Scene check** and choose **Start check**.
2. Return to play and repeat the crossing or attack. Open the same panel and choose **Stop check → Save report** before reloading.
3. [Open an issue](https://github.com/squarepixels90/ct-hd2d/issues/new) with the location, what you did, and your browser and device. You can attach the saved report. Please don’t attach a ROM or save file.

Scene check is off by default. It records scene identifiers, timing and how the player drew each scene. Nothing is sent automatically. The report contains no pictures, audio, button presses or saves.

## Trailers

| [A Day at the Fair · 1:00](https://www.youtube.com/watch?v=jvyd_4IAL4g) | [Through the Ages · 1:30](https://www.youtube.com/watch?v=8PBFdJ-rOrk) |
| :--- | :--- |
| [![Watch A Day at the Fair on YouTube. Crono and friends gather around a campfire in the woods.](screenshots/0311-a-day-at-the-fair.jpg)](https://www.youtube.com/watch?v=jvyd_4IAL4g) | [![Watch Through the Ages — the HD-2D map of Truce beside a clock face](screenshots/through-the-ages.jpg)](https://www.youtube.com/watch?v=8PBFdJ-rOrk) |
| Crono meets Marle at the fountain. A few minutes later, she vanishes. | Follow the world map from the prehistoric jungle to the domes of 2300 A.D. |

The trailers mix gameplay and training battles with a map montage and scenes staged for the films. For comparisons captured in the player, see the [full gallery](GALLERY.md).

## Release history

| Date | Milestone |
| :--- | :--- |
| 2 Jan 2027 | [0.313beta · Through the windows](#through-the-windows) · Moving scenery and consistent lighting across battles |
| 1 Jan 2027 | [0.313beta · Guardia Forest and Castle](https://github.com/squarepixels90/ct-hd2d/releases/tag/0.313beta) · Painted terrain and steadier lighting |
| 31 Dec 2026 | [0.312.1 · Consistent framing](https://ct-hd2d.pages.dev/#changelog) · Restored the 8:7 picture on all maps |
| 31 Dec 2026 | [0.312 · Wider world maps](https://github.com/squarepixels90/ct-hd2d/releases/tag/0.312) · Up to 50% more terrain in supported regions |
| 31 Dec 2026 | [Build 210](#depth-behind-the-grating) · Depth beneath steel walkways and shadows that follow the party behind cover |
| 30 Dec 2026 | [World-map returns](#returning-from-the-world-map), [footsteps](#footsteps-and-shadows) and [Scene check](#report-a-missing-background) |
| 29 Dec 2026 | [0.311beta · In a New Light](https://github.com/squarepixels90/ct-hd2d/releases/tag/0.311beta) — **311** honours 11 March 1995, the original Japanese release date. |
| 28 Dec 2026 | First public test, released when Manchester United climbed off the bottom of the table. |

<details>
<summary><strong>Why Manchester United?</strong> The first public release and the league table</summary>

> “Life at the bottom of the table. Day 7. Snowed.”

I [promised in the trailer](https://www.youtube.com/watch?v=8PBFdJ-rOrk) I’d release the game when Manchester United climbed off the bottom of the Premier League. A 2–0 win over Nottingham Forest took us from 20th to **17th**. I never said we had to win the league.

**As promised, I’ve decided to release the first public build of Chrono Trigger HD-2D for testing.**

**[Premier League](https://www.nbcsports.com/soccer/news/premier-league-table-for-2026-27-season) · Matchweek 17 · 27 December 2026**

| Pos | Club | P | W | D | L | GD | Pts |
| ---: | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 16 | Coventry City | 17 | 5 | 1 | 11 | −19 | 16 |
| **17** | **Manchester United** | **17** | **3** | **5** | **9** | **−12** | **14** |
| 18 | Fulham | 17 | 2 | 7 | 8 | −12 | 13 |
| 19 | Crystal Palace | 17 | 3 | 4 | 10 | −16 | 13 |
| 20 | Ipswich Town | 17 | 3 | 4 | 10 | −17 | 13 |

</details>

## About the project

This is a work in progress, not a full-game remake.

With thanks to Hironobu Sakaguchi (坂口博信), Yuji Horii (堀井雄二) and Akira Toriyama (鳥山明). **In memory of Akira Toriyama, 1955–2024.**

Independent, noncommercial fan project. Not affiliated with or endorsed by Square Enix. *Chrono Trigger* and its original artwork belong to their respective rights holders. No game ROM is included.
