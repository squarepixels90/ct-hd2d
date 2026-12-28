# Chrono Trigger HD-2D

**[Play HD-2D](https://ct-hd2d.pages.dev/)** · [Play Classic](https://ct-hd2d.pages.dev/classic/) · [Watch *Through the Ages* on YouTube](https://www.youtube.com/watch?v=8PBFdJ-rOrk)

What if the sunlight in Crono’s room reached all the way across the floor, but Crono still looked exactly as you remember him?

This is my unofficial HD-2D browser player for the Japanese Super Famicom edition of *Chrono Trigger*. It keeps the original character sprites and game logic, then builds light, depth and reflections around them. **Bring your own Japanese ROM** (`.sfc` or ZIP). It stays on your device.

[![Watch Through the Ages — the HD-2D map of Truce beside a clock face](screenshots/through-the-ages.jpg)](https://www.youtube.com/watch?v=8PBFdJ-rOrk)

The [90-second trailer](https://www.youtube.com/watch?v=8PBFdJ-rOrk) pairs each era’s map with a place worth remembering. Start in the prehistoric jungle, cross the floating kingdom of Zeal and the halls of Guardia Castle, then stop at Crono’s house before travelling on to 2300 A.D.

## What changes in HD-2D?

Every **Original / HD-2D** pair shows the same instant in the player. Try it yourself: press **P** to pause, then **Space** to switch between Original and HD-2D.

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

The player runs Snes9x in WebAssembly. Selected scenes have custom scenery and lighting. Elsewhere, the player enhances the original frame. This is a work in progress, not a full-game remake or a translation patch. The trailer’s opening atlas is a montage; the gameplay and battles use preview and training modes.

With thanks to Hironobu Sakaguchi (坂口博信), Yuji Horii (堀井雄二) and Akira Toriyama (鳥山明). **In memory of Akira Toriyama, 1955–2024.**

> “Life at the bottom of the table. Day 7. Snowed.”
>
> — [SquarePixels, *Through the Ages*](https://www.youtube.com/watch?v=8PBFdJ-rOrk). I joked that the release would have to wait for Manchester United to climb off the bottom. The browser preview is live now.

Independent, noncommercial fan project. Not affiliated with or endorsed by Square Enix. *Chrono Trigger* and its original artwork belong to their respective rights holders. No game ROM is included.
