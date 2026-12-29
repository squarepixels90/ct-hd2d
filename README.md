# Chrono Trigger HD-2D · 0.311beta

**[Play HD-2D](https://ct-hd2d.pages.dev/)** · [Play Classic](https://ct-hd2d.pages.dev/classic/) · [Release trailer](https://www.youtube.com/watch?v=jvyd_4IAL4g) · [Screenshots](#returning-from-the-world-map) · [Engineering notes & test data](engineering/README.md)

**Can we change the way light falls through Guardia Forest without changing a single battle outcome?** That’s the experiment behind this fan project. Bring your own Japanese ROM, load it in the browser and press **Space** to compare the original picture with HD-2D while you play.

We use AI to help write code and tests. During play, Snes9x runs the original game locally in WebAssembly. The renderer reads the live scene, works out which pixels belong to the ground, sprites and menus, and applies light and depth where they belong. No AI service generates the frames or decides what happens next.

## Engineering notes · 27–30 December

- **27–28 Dec · Footsteps and attacks.** A ripple should stop at the riverbank. A sword flash should start when damage lands, not when you select Attack. We tied the effects to the surface underfoot and the game’s hit timing.
- **29 Dec · Camera and saves.** We tested that the camera can move behind a stationary dialogue box, then upgraded an installed player and checked that the manual save stayed byte-for-byte identical and Continue worked offline.
- **30 Dec · World-map crossings.** Loading the forest directly looked fine. Walking back from the castle exposed a bug. Testing **53 routes across 79 rooms** caught missing HD backgrounds on **19 routes**. [See the same walk before and after the fix](#returning-from-the-world-map).

### What did the fix cost?

![WebKit frame intervals before and after the fix. Four scenes met the 18 ms target. Forest Maze rose from 17 to 24 ms, Kajar from 18 to 23 ms and Zeal from 18 to 28 ms.](engineering/return-pacing.svg)

The old build sometimes looked faster because it skipped the lighting. With it restored, **four of seven** WebKit scenes met our 18 ms target. Zeal was the slowest. Chrome Canvas and WebGL measured 16.7–16.8 ms across these seven scenes in a single paired run each.

These are Linux browser tests, not phone benchmarks. The chart shows the 95th percentile: roughly 95% of the measured intervals were at or below the plotted time. Builds 188 and 191 are development snapshots of **0.311beta**.

**[How we tested the game](engineering/README.md)** · [All 39 timing comparisons](engineering/frame-pacing.csv) · [Route results](engineering/route-checks.csv) · [One-minute scrolling tests](engineering/README.md#one-minute-of-scrolling)

## Returning from the world map

**30 December 2026 · 0.311beta** — In 600 A.D., walk from Guardia Forest to the castle, speak to the guards and head back. The sunlight should still reach the path when you return.

![Guardia Forest after the return trip. The previous build loses the canopy lighting; the update restores shafts of light across the path.](screenshots/0311-return-forest.png)

Both sides show the same moment with HD-2D turned on. In the previous build, the player sometimes mistook data left over from the world map for an open menu. It skipped the HD background even though you were back in control.

![Truce Canyon at the same point after re-entry. The updated build restores light on the cliffs and texture in the ravine.](screenshots/0311-return-canyon.png)

In Truce Canyon, look at the ravine to Crono’s right and the rock face above him. In Zeal, leave Enhasa and walk back in. The soft light on the tiled floor should return with you.

![The floating islands of Zeal, then the illuminated floor and bookshelves inside Enhasa after returning from the world map.](screenshots/0311-return-zeal.png)

We tested **53 routes through 79 rooms**, including 113 transitions. On 19 routes, the player now recognises backgrounds it previously missed. The other 34 kept their previous results. These checks cover specific routes, not a full playthrough.

**In battle**, more of the exposed ground stays lit when an attack changes the colours and scrolls the background at the same time. Spells, flashes and command windows stay in front. We're still checking some longer battle sequences.

### Report a missing background

1. With the game loaded, open **Settings → Advanced → Debug → Scene check** and choose **Start check**.
2. Return to play and repeat the crossing or attack. Open the same panel and choose **Stop check → Save report** before reloading.
3. [Open an issue](https://github.com/squarepixels90/ct-hd2d/issues/new) with the location, what you did, and your browser and device. You can attach the saved report. Please don’t attach a ROM or save file.

Scene check is off by default. It records scene identifiers, timing and how the player drew each scene. Nothing is sent automatically. The report contains no pictures, audio, button presses or saves.

[Earlier today: Footsteps and shadows](#footsteps-and-shadows) · [Save recovery](#continue-your-journey) · [Release trailer](#a-day-at-the-fair)

## Footsteps and shadows

**30 December 2026 · 0.311beta** — Watch water ripple behind Marle’s heel, see how the light changes under the trees, or [pick up a previous journey](#continue-your-journey).

![The same step in three surface tests: a ripple in shallow water, bending grass and a print in snow.](screenshots/0311-footsteps.png)

These close-ups show the same step on three surfaces. In shallow water, droplets fall back into the wake and leave small rings. Grass springs back behind the heel. On Death Peak, powder settles around the footprint. The marks stay where the foot landed as the camera moves.

![Sunbeams cross the rocky path in Truce Canyon. In Forest Maze, bright leaves frame a shaded clearing.](screenshots/0311-shade.png)

Follow the cliff in Truce Canyon from its sunlit rim to the darker rock below. In Forest Maze, walk under a branch and watch the light on the party. One shoulder can pass into shade while the other is still in the sun.

![Gold light on the stone steps in Enhasa and cool blue edges on the steel stairs in Arris Dome.](screenshots/0311-stairs.png)

In Enhasa, a warm line separates each stone step from the shadow beneath it. Thousands of years later in Arris Dome, the same light catches a narrow steel edge. These changes leave the original paths and collision boundaries intact.

**In battle**, weapon trails now follow the attacker even when another party member’s command window opens. Moving backgrounds keep their lighting through more attacks and fades. For a steady view during hits and story scenes, switch off **Settings → Picture → Cinematic camera motion**. The lighting stays on.

## Continue your journey

Open your Japanese ROM in the same browser and choose **Continue · Automatic** or **Load manual save**. After you start fresh, import a save or restore another journey, the next successful autosave keeps the last valid autosave under **Previous journey**.

There’s room for one previous journey. Before switching devices or clearing browser data, use **Settings → Saves → Export save**. To update an installed player, open it online, wait for **Ready for offline play**, then reopen it. You don’t need to clear your saves.

[Full update log](https://ct-hd2d.pages.dev/#changelog) · [Report a bug](https://github.com/squarepixels90/ct-hd2d/issues/new)

## A Day at the Fair

[![Watch A Day at the Fair on YouTube. Crono and friends gather around a campfire in the woods.](screenshots/0311-a-day-at-the-fair.jpg)](https://www.youtube.com/watch?v=jvyd_4IAL4g)

Crono meets Marle by a fountain. A few minutes later, she vanishes. How far would you go to find her?

[Watch the one-minute trailer](https://www.youtube.com/watch?v=jvyd_4IAL4g) for a trip from the Millennial Fair to the far side of time. It mixes gameplay and training battles with scenes staged for the film. To play, open the [browser player](https://ct-hd2d.pages.dev/) and choose your own Japanese *Chrono Trigger* ROM (.sfc or ZIP). Your file stays on your device.

**29 December 2026 · [In a New Light](#in-a-new-light)** — Our first numbered beta is here. The **311** in **0.311beta** is a nod to **March 11, 1995**, the day *Chrono Trigger* launched on Super Famicom in Japan.

[Guardia Forest and Castle](#back-to-guardia) · [Lighting and team attacks](#in-a-new-light) · [Full update log](https://ct-hd2d.pages.dev/#changelog) · [Report a bug](https://github.com/squarepixels90/ct-hd2d/issues/new)

## First public test release · 28 December 2026

> “Life at the bottom of the table. Day 7. Snowed.”

I [promised in the trailer](https://www.youtube.com/watch?v=8PBFdJ-rOrk) I’d release the game when Manchester United climbed off the bottom of the Premier League. A 2–0 win over Nottingham Forest took us from 20th to **17th**. I never said we had to win the league.

**As promised, I’ve decided to release the first public build of Chrono Trigger HD-2D for testing.** [Try it in your browser](https://ct-hd2d.pages.dev/) with your own Japanese ROM. If something looks off, [tell me what happened](https://github.com/squarepixels90/ct-hd2d/issues/new) and include the scene, your device and browser.

**[Premier League](https://www.nbcsports.com/soccer/news/premier-league-table-for-2026-27-season) · Matchweek 17 · 27 December 2026**

| Pos | Club | P | W | D | L | GD | Pts |
| ---: | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 16 | Coventry City | 17 | 5 | 1 | 11 | −19 | 16 |
| **17** | **Manchester United** | **17** | **3** | **5** | **9** | **−12** | **14** |
| 18 | Fulham | 17 | 2 | 7 | 8 | −12 | 13 |
| 19 | Crystal Palace | 17 | 3 | 4 | 10 | −16 | 13 |
| 20 | Ipswich Town | 17 | 3 | 4 | 10 | −17 | 13 |

## Back to Guardia

![Crono in the sunlit clearing in Guardia Forest, then facing two beetles beneath the canopy.](screenshots/0311-guardia.png)

Step off the main path into the small clearing. The canopy now casts the same dappled light there as in the rest of Guardia Forest. The two-beetle fight uses the full battle display, with a target for each beetle.

![Guards stop Crono in Guardia Castle in 1000 A.D. The Queen speaks from the steps in 600 A.D.](screenshots/0311-castle.png)

In Guardia Castle, the camera keeps its angle when someone speaks. The dialogue box stays flat at the top or bottom of the screen while the scene behind it keeps its depth and lighting.

## In a New Light

### A day in Truce

![The same frame of Truce in the morning and at sunset. Warm light travels along the cliffs, roofs and pier.](screenshots/0311-coast-light.png)

Start at the pier and follow the shoreline north. Morning light picks out the white surf. At sunset, the cliffs turn gold and the water beyond the pier falls into shadow. Both shots use the same game frame.

![The Millennial Fair fountain in morning sunlight, then in moonlight with Crono’s lantern on.](screenshots/0311-fair-light.png)

At the Millennial Fair, switch from **Morning** to **Moonlight** and turn on **Party lantern**. Look at the paving between the stalls: a small pool of warm light follows Crono while the fountain stays blue.

### Ice Sword and Fire Sword · Four ticks after impact

![Yakra on the same stone floor four ticks after each hit, surrounded by blue shards on the left and rising embers on the right.](screenshots/0311-elements.png)

Both strikes land on Yakra in the same room. Ice Sword sends shards out along the floor. Fire Sword throws sparks upward and lights the carpet behind him. The two shots are timed from the instant Yakra loses HP.

![Lightning forks around Yakra in the castle. Ice crystals fan out across a clearing in Guardia Forest.](screenshots/0311-spells.png)

A bolt of Lightning splits into thin branches around Yakra. In the forest, Ice spreads in a low fan beneath its target. Pause with **P**, then press **F4** to compare the hit effects.

### Team attacks · Fire Whirl and Delta Force

![Fire Whirl lifts embers and leaves around two enemies. Delta Force draws overlapping arcs beneath three targets.](screenshots/0311-techs.png)

Fire Whirl lifts leaves into the flames. Delta Force draws a coloured arc around each target. Under **Settings → Picture → Depth of field**, choose **Cinematic** for a short camera push on heavy hits. **Sharp** and **Subtle** keep the view steady.

### From the world map to the forest

![The map guide labels Home in Truce. Sunlight breaks through the canopy above Crono in Guardia Forest.](screenshots/0311-world.png)

Step onto the entrance to Crono’s house to see **Home** below the era. In **Settings → General → World map**, choose **+ Visited markers** to mark entrances you’ve used on the flat map. In Guardia Forest, look for the light catching the tops of the trees while the path stays in shadow.

**Updating from the first test?** Open the player online and wait for **Ready for offline play**, then reopen it. Look for **0.311beta** on the launch screen, in Settings or in Updates. There’s no need to clear your browser data.

## Through the Ages

What if the sunlight in Crono’s room reached all the way across the floor, but Crono still looked exactly as you remember him?

This is my unofficial HD-2D browser player for the Japanese Super Famicom edition of *Chrono Trigger*. It keeps the original character sprites and game logic, then builds light, depth and reflections around them. Your ROM (`.sfc` or ZIP) stays on your device.

[![Watch Through the Ages — the HD-2D map of Truce beside a clock face](screenshots/through-the-ages.jpg)](https://www.youtube.com/watch?v=8PBFdJ-rOrk)

The [90-second trailer](https://www.youtube.com/watch?v=8PBFdJ-rOrk) pairs each era’s map with a place worth remembering. Start in the prehistoric jungle, cross the floating kingdom of Zeal and the halls of Guardia Castle, then stop at Crono’s house before travelling on to 2300 A.D.

## What changes in HD-2D?

The earlier gallery below shows the first public test. Every **Original / HD-2D** pair shows the same instant in the player. Try it yourself: press **P** to pause, then **Space** to switch between Original and HD-2D.

### Morning in Truce

![Original and HD-2D: Crono asleep, the cat in the middle of the room and his mother at the stairs](screenshots/room-comparison.png)

When the curtains open, light from the upper window falls across the floorboards. The bedroom is rebuilt, but the game still decides when Crono wakes up and where the cat wanders. [Watch at 0:13](https://www.youtube.com/watch?v=8PBFdJ-rOrk&t=13s)

### Lanterns at the Millennial Fair

![Original and HD-2D: a brightly coloured market square and the same fountain and stalls in cool evening light](screenshots/market-comparison.png)

Look at the paving around Crono. Choose **Moonlight** to wash the fountain and awnings in blue, then switch on **Party lantern** to cast a warm pool of light between the stalls. [Watch at 0:20](https://www.youtube.com/watch?v=8PBFdJ-rOrk&t=20s)

### Along the coast

![Original and HD-2D: the harbour at Truce, with sunlit cliffs and bright ripples around the pier on the right](screenshots/coast-comparison.png)

Follow the pier out to the ship. The flat band of blue becomes a moving surface that catches the light. The camera tilts to show the rise of the cliffs behind the harbour. Press **V** to try the 3D view on supported maps. [Watch at 0:22](https://www.youtube.com/watch?v=8PBFdJ-rOrk&t=22s)

<details>
<summary><strong>Two more comparisons: the closed curtains and Guardia Forest</strong></summary>

#### Before the curtains open

![Original and HD-2D: Crono’s mother stands beside the bed while light filters through the closed curtains](screenshots/dawn-comparison.png)

The opening pendulum now swings against the original black background. In the bedroom, the light stays cool and dim until Crono’s mother opens the curtains. Compare the narrow stripes on the floor here with the broad sunbeam in [Morning in Truce](#morning-in-truce).

#### Under the canopy

![Original and HD-2D: Crono on a forest path beneath layered trees and shafts of light](screenshots/grove-comparison.png)

The angled camera separates the branches in the foreground from the path beneath them. Patches of sunlight break through the canopy. [Watch at 0:26](https://www.youtube.com/watch?v=8PBFdJ-rOrk&t=26s)

</details>

## Battle effects

These captures come from the HD-2D player’s battle previews. To see what the effects add, pause with **P** and press **F4** to toggle trails and hit sparks. For the full effect, turn on **Depth & lighting**, **Spell and impact lighting** and **Light reflections** in Settings.

### Delta Force · Three targets, one attack

![Original and HD-2D: Crono, Marle and Lucca face three enemies. Coloured rings spread across the ground beneath all three in HD-2D.](screenshots/delta-force-comparison.png)

Look between the three enemies. As Delta Force lands, blue, gold and violet light spreads across the grass. The rings overlap in the middle of the clearing, but you can still see each enemy’s outline. [Watch the Triple Tech at 1:01](https://www.youtube.com/watch?v=8PBFdJ-rOrk&t=61s)

### Ice Sword and Fire Sword · Two ways to strike Yakra

![HD-2D battle previews: Marle encases Yakra in ice for Ice Sword, while Lucca surrounds Crono’s blade with flames for Fire Sword](screenshots/swords-comparison.png)

Marle and Lucca give Crono’s sword two very different effects. The clearest difference comes just **after** the strike, when the large spell sprites disappear. [Watch both attacks at 0:55](https://www.youtube.com/watch?v=8PBFdJ-rOrk&t=55s)

![Close-ups eight ticks after each hit: a pale blue arc and ice fragments on the left, an orange streak and warm reflections on the right](screenshots/sword-impact-comparison.png)

These close-ups show the floor eight game ticks after each hit. Ice Sword leaves a pale blue arc and scattered shards. Fire Sword draws a hot orange curve across the same stones.

### Fire Whirl in Guardia Forest

![Original and HD-2D: Crono and Lucca perform Fire Whirl, with orange light spilling onto the forest floor](screenshots/fire-comparison.png)

Watch the grass just outside the circle of fire. As Crono spins through Lucca’s flames, the glow spreads beyond the original effect and lights the clearing. The battle commands and HP values stay in sync. [Watch at 0:51](https://www.youtube.com/watch?v=8PBFdJ-rOrk&t=51s)

<details>
<summary><strong>Lightning: the flash and the afterglow</strong></summary>

![Two HD-2D frames: lightning strikes Yakra in a darkened room, then a golden ring spreads across the stone floor](screenshots/lightning-comparison.png)

The room goes dark around the bolt. Once it clears, a ring of light spreads from Yakra’s feet across the edge of the carpet. Both shots are from the same cast.

</details>

## Playing on a phone

[![Mobile Theater Mode with the directional pad on the left, the game in the centre and action buttons on the right](screenshots/mobile-theater.jpg)](https://www.youtube.com/watch?v=8PBFdJ-rOrk&t=67s)

In landscape, **Theater Mode** puts the controls on either side of the picture so your thumbs don’t cover the action. [Watch the forest walk and X Strike at 1:07](https://www.youtube.com/watch?v=8PBFdJ-rOrk&t=67s). The trailer used touch input in an emulated mobile browser, not a physical phone.

For offline play, wait for **Ready for offline play** before disconnecting. Keep the ROM on your device. Before switching browsers or clearing site data, use **Settings → Saves → Export save** in HD-2D.

## About the project

The player runs Snes9x in WebAssembly. Selected scenes have custom scenery and lighting. Elsewhere, the player enhances the original frame. This is a work in progress, not a full-game remake. The trailer’s opening atlas is a montage; the gameplay and battles use preview and training modes.

With thanks to Hironobu Sakaguchi (坂口博信), Yuji Horii (堀井雄二) and Akira Toriyama (鳥山明). **In memory of Akira Toriyama, 1955–2024.**

Independent, noncommercial fan project. Not affiliated with or endorsed by Square Enix. *Chrono Trigger* and its original artwork belong to their respective rights holders. No game ROM is included.
