# Chrono Trigger HD-2D

An unofficial browser player for the Japanese Super Famicom edition of *Chrono Trigger*. The original game still runs underneath. Switch views with **Space** and the same sprites, dialogue and battle timing carry over into a scene with new lighting, shadows and depth.

**[Play HD-2D](https://ct-hd2d.pages.dev/)** · [Play Classic](https://ct-hd2d.pages.dev/classic/) · Work in progress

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

## Playing in your browser

Open either player and select your own Japanese Super Famicom copy of *Chrono Trigger* (`.sfc` or a ZIP containing it). The game runs locally in your browser. Your ROM is not uploaded, and no game ROM is included.

For offline play, wait for **Ready for offline play** before disconnecting. Keep your ROM on the device. In HD-2D, use **Settings → Saves → Export save** before switching browsers or clearing site data.

---

Independent, noncommercial fan project. Not affiliated with or endorsed by Square Enix. *Chrono Trigger* and its original artwork belong to their respective rights holders.
