# Chrono Trigger HD-2D

An unofficial browser player for the Japanese Super Famicom edition of *Chrono Trigger*. The original game still runs underneath. Switch views with **Space** and the same sprites, dialogue and battle timing carry over into a scene with new lighting, shadows and depth.

**Project preview** · Work in progress · Web demo coming later

## Morning in Truce

Pause with **P**, then press **Space** to compare the two views. Here, the curtains have just opened. Crono, the cat and his mother are in the same positions in both shots.

| Original | HD-2D |
| :---: | :---: |
| ![Original bedroom with Crono in bed and his mother on the stairs](screenshots/original.png) | ![Sunlight crosses the rebuilt bedroom floor behind the original sprites](screenshots/bedroom.png) |

## From the fair to the forest

| Truce coastline | Millennial Fair |
| :---: | :---: |
| ![Cloud shadows and surf along the coast of Truce](screenshots/truce.png) | ![Crono faces the fountain between the stalls at the Millennial Fair](screenshots/fair.png) |
| **Guardia Forest** | **Fire Whirl** |
| ![Crono on a path under the trees in Guardia Forest](screenshots/forest.png) | ![Crono and Lucca use Fire Whirl in a battle preview](screenshots/whirl.png) |

## How it works

The player runs Snes9x in WebAssembly. In selected rooms, it draws the game's moving characters over rebuilt scenery. Outdoors, it adds depth to terrain and reflections to water. Battle previews add light and motion trails to attacks. Where a scene has no custom treatment, the player enhances the original frame instead.

This is a visual experiment, not a full-game remake or a translation patch. The outdoor and battle shots above use the player's scene previews.

## Availability

This repository currently contains the project introduction and screenshots. There is no hosted player or public download yet. The player requires your own Japanese Super Famicom copy of *Chrono Trigger* (`.sfc` or a ZIP containing it). No game ROM is included.

---

Independent, noncommercial fan project. Not affiliated with or endorsed by Square Enix. *Chrono Trigger* and its original artwork belong to their respective rights holders.
