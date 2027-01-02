# Chrono Trigger HD-2D · Screenshot gallery

[Back to the project](README.md) · [Play HD-2D](https://ct-hd2d.pages.dev/) · [Engineering notes](engineering/README.md)

[Through the windows](#through-the-windows) · [Original vs HD-2D](#original-vs-hd-2d) · [Light and terrain](#light-and-terrain) · [World-map returns](#returning-from-the-world-map) · [Battle effects](#battle-effects)

**How to read the pairs.** *Original / HD-2D* shows the same instant with the renderer off and on. *Before / After* compares two builds with HD-2D enabled in both. Other pairs show different lighting settings, locations or attacks. To compare a frame yourself, press **P** to pause and **Space** to switch views.

## Through the windows

**2 January 2027 · 0.313beta** · Both sides use HD-2D. The numbers above each frame identify development builds. Each pair uses the same game input and camera position. [See the palace windows in Zeal](README.md#through-the-windows).

### What moves with the room?

![Town interior before and after: curtains and flowers frame the sunlit window on the right](screenshots/0313-window.jpg)

In this town preview, the light already falls across the floor on the left. On the right, the curtains and flowers catch the breeze even when the camera stands still.

![Tyrano Lair before and after: chains hang from the stone bridge on both sides of the party](screenshots/0313-bridge.jpg)

The lava and the bridge scroll independently. The chains follow the stonework, so the supports stay put as the party crosses.

### What survives the switch to battle?

![The same command window and party in both frames, with blue light reflected on the machinery in the newer build](screenshots/0313-battle.jpg)

The battle on the left still has a floor. What disappeared was the blue light on the metal. Compare the panels below the party and the edges of the walkway.

![Ocean Palace battle before and after: three blue portholes behind the enemies open onto the water](screenshots/0313-ocean.jpg)

In Ocean Palace, look above the enemies. Fish and bubbles move behind the glass, even while the party is in battle.

[How we checked the terrain without comparing the menus](engineering/README.md#when-the-battle-menu-opens)

## Original vs HD-2D

### Morning in Truce

![Original and HD-2D: Crono’s mother stands beside the bed while light filters through the closed curtains](screenshots/dawn-comparison.png)

The opening pendulum swings against the original black background. In the bedroom, narrow stripes of light reach the floor through the closed curtains.

![Original and HD-2D: Crono asleep, the cat in the middle of the room and his mother at the stairs](screenshots/room-comparison.png)

When the curtains open, light from the upper window falls across the floorboards. The bedroom is rebuilt, but the game still decides when Crono wakes up and where the cat wanders. [Watch at 0:13](https://www.youtube.com/watch?v=8PBFdJ-rOrk&t=13s)

### Lanterns at the Millennial Fair

![Original and HD-2D: a brightly coloured market square and the same fountain and stalls in cool evening light](screenshots/market-comparison.png)

Look at the paving around Crono. Choose **Moonlight** to wash the fountain and awnings in blue, then switch on **Party lantern** to cast a warm pool of light between the stalls. [Watch at 0:20](https://www.youtube.com/watch?v=8PBFdJ-rOrk&t=20s)

### Along the coast

![Original and HD-2D: the harbour at Truce, with sunlit cliffs and bright ripples around the pier on the right](screenshots/coast-comparison.png)

Follow the pier out to the ship. The flat band of blue becomes a moving surface that catches the light. The camera tilts to show the rise of the cliffs behind the harbour. Press **V** to try the 3D view on supported maps. [Watch at 0:22](https://www.youtube.com/watch?v=8PBFdJ-rOrk&t=22s)

### Under the canopy

![Original and HD-2D: Crono on a forest path beneath layered trees and shafts of light](screenshots/grove-comparison.png)

The angled camera separates the branches in the foreground from the path beneath them. Patches of sunlight break through the canopy. [Watch at 0:26](https://www.youtube.com/watch?v=8PBFdJ-rOrk&t=26s)

## Light and terrain

### A day in Truce

![The same frame of Truce in the morning and at sunset. Warm light travels along the cliffs, roofs and pier.](screenshots/0311-coast-light.png)

Start at the pier and follow the shoreline north. Morning light picks out the white surf. At sunset, the cliffs turn gold and the water beyond the pier falls into shadow. Both shots use the same game frame.

![The Millennial Fair fountain in morning sunlight, then in moonlight with Crono’s lantern on.](screenshots/0311-fair-light.png)

At the Millennial Fair, switch from **Morning** to **Moonlight** and turn on **Party lantern**. Look at the paving between the stalls: a small pool of warm light follows Crono while the fountain stays blue.

### Footsteps and shadows

![The same step in three surface tests: a ripple in shallow water, bending grass and a print in snow.](screenshots/0311-footsteps.png)

These close-ups show the same step on three surfaces. In shallow water, droplets fall back into the wake and leave small rings. Grass springs back behind the heel. On Death Peak, powder settles around the footprint. The marks stay where the foot landed as the camera moves.

![Sunbeams cross the rocky path in Truce Canyon. In Forest Maze, bright leaves frame a shaded clearing.](screenshots/0311-shade.png)

Follow the cliff in Truce Canyon from its sunlit rim to the darker rock below. In Forest Maze, walk under a branch and watch the light on the party. One shoulder can pass into shade while the other is still in the sun.

![Gold light on the stone steps in Enhasa and cool blue edges on the steel stairs in Arris Dome.](screenshots/0311-stairs.png)

In Enhasa, a warm line separates each stone step from the shadow beneath it. Thousands of years later in Arris Dome, the same light catches a narrow steel edge. These changes leave the original paths and collision boundaries intact.

### Back to Guardia

![Crono in the sunlit clearing in Guardia Forest, then facing two beetles beneath the canopy.](screenshots/0311-guardia.png)

Step off the main path into the small clearing. The canopy now casts the same dappled light there as in the rest of Guardia Forest. The two-beetle fight uses the full battle display, with a target for each beetle.

![Guards stop Crono in Guardia Castle in 1000 A.D. The Queen speaks from the steps in 600 A.D.](screenshots/0311-castle.png)

In Guardia Castle, the camera keeps its angle when someone speaks. The dialogue box stays flat at the top or bottom of the screen while the scene behind it keeps its depth and lighting.

## Returning from the world map

![The map guide labels Home in Truce. Sunlight breaks through the canopy above Crono in Guardia Forest.](screenshots/0311-world.png)

Step onto the entrance to Crono’s house to see **Home** below the era. In **Settings → General → World map**, choose **+ Visited markers** to mark entrances you’ve used on the flat map.

### Guardia Forest

![Guardia Forest after the return trip. The previous build loses the canopy lighting; the update restores shafts of light across the path.](screenshots/0311-return-forest.png)

Both shots follow the same trip from the forest to the castle and back in 600 A.D. The previous build sometimes mistook a value left by the world map for an open menu and skipped the HD scenery. [See how we tested the fix](engineering/README.md).

### Truce Canyon and Zeal

![Truce Canyon at the same point after re-entry. The updated build restores light on the cliffs and texture in the ravine.](screenshots/0311-return-canyon.png)

Look at the ravine to Crono’s right and the rock face above him. After the crossing, the light now reaches both sides of the path.

![The floating islands of Zeal, then the illuminated floor and bookshelves inside Enhasa after returning from the world map.](screenshots/0311-return-zeal.png)

Leave Enhasa and walk back in. The soft light on the tiled floor should return with you.

## Battle effects

These captures come from the HD-2D player’s battle previews. To see what the effects add, pause with **P** and press **F4** to toggle trails and hit sparks. For the full effect, turn on **Depth & lighting**, **Spell and impact lighting** and **Light reflections** in Settings.

### Ice Sword and Fire Sword

![HD-2D battle previews: Marle encases Yakra in ice for Ice Sword, while Lucca surrounds Crono’s blade with flames for Fire Sword](screenshots/swords-comparison.png)

Marle and Lucca give Crono’s sword two very different effects. The clearest difference comes just **after** the strike, when the large spell sprites disappear. [Watch both attacks at 0:55](https://www.youtube.com/watch?v=8PBFdJ-rOrk&t=55s)

![Yakra on the same stone floor four ticks after each hit, surrounded by blue shards on the left and rising embers on the right.](screenshots/0311-elements.png)

Four ticks after Yakra loses HP, Ice Sword sends shards along the floor. Fire Sword throws sparks upwards and lights the carpet behind him.

![Close-ups eight ticks after each hit: a pale blue arc and ice fragments on the left, an orange streak and warm reflections on the right](screenshots/sword-impact-comparison.png)

Eight ticks after the hit, the ice leaves a pale blue arc. The fire leaves a hot orange curve across the same stones.

### Lightning and Ice

![Lightning forks around Yakra in the castle. Ice crystals fan out across a clearing in Guardia Forest.](screenshots/0311-spells.png)

A bolt of Lightning splits into thin branches around Yakra. In Guardia Forest, Ice spreads in a low fan beneath its target.

![Two HD-2D frames: lightning strikes Yakra in a darkened room, then a golden ring spreads across the stone floor](screenshots/lightning-comparison.png)

The room goes dark around the bolt. Once it clears, a ring of light spreads from Yakra’s feet across the edge of the carpet. Both shots are from the same cast.

### Team attacks

![Fire Whirl lifts embers and leaves around two enemies. Delta Force draws overlapping arcs beneath three targets.](screenshots/0311-techs.png)

Fire Whirl lifts leaves into the flames. Delta Force draws a coloured arc around each target. Under **Settings → Picture → Depth of field**, choose **Cinematic** for a short camera push on heavy hits. **Sharp** and **Subtle** keep the view steady.

#### Fire Whirl in Guardia Forest

![Original and HD-2D: Crono and Lucca perform Fire Whirl, with orange light spilling onto the forest floor](screenshots/fire-comparison.png)

Watch the grass just outside the circle of fire. As Crono spins through Lucca’s flames, the glow spreads beyond the original effect and lights the clearing. The battle commands and HP values stay in sync. [Watch at 0:51](https://www.youtube.com/watch?v=8PBFdJ-rOrk&t=51s)

#### Delta Force

![Original and HD-2D: Crono, Marle and Lucca face three enemies. Coloured rings spread across the ground beneath all three in HD-2D.](screenshots/delta-force-comparison.png)

Look between the three enemies. As Delta Force lands, blue, gold and violet light spreads across the grass. The rings overlap in the middle of the clearing, but you can still see each enemy’s outline. [Watch the Triple Tech at 1:01](https://www.youtube.com/watch?v=8PBFdJ-rOrk&t=61s)

[Back to the project](README.md) · [Watch the trailers](README.md#trailers) · [Report a missing background](README.md#report-a-missing-background)
