# Santa's Drop & Egg Catcher — 3D Arcade Machine

A single-file 3D electromechanical carnival arcade machine built with **Three.js**, sub-stepped pinboard physics, procedural canvas artwork, and pure **Web Audio API** sound effects.

### **[Play Live on GitHub Pages →](https://christlc.github.io/agy_egg_game/)**

| Christmas Mode (`SANTA'S DROP`) | Farm Mode (`EGG CATCHER`) |
| :---: | :---: |
| ![Santa's Drop Christmas Mode](screenshots/santas-drop.png) | ![Egg Catcher Farm Mode](screenshots/egg-catcher.png) |

## Features

* **Dual-Theme 3D Cabinet**: Flip the physical 3D **`FARM / XMAS`** toggle switch on the control deck (or press `T`) anytime—even mid-round—to switch between **Santa's Drop** (Santa's sleigh, wrapped presents & golden jingle bells, red velvet toy sack) and **Egg Catcher** (mechanical hen, eggs, woven straw basket).
* **60-Second Arcade Challenge**: Escalating drop cadence culminating in a final-20s frenzy, followed by an **in-flight grace finish** at `00`s so every item already trickling down the 11 staggered rows of brass pins can still be caught.
* **Per-Theme High Scores**: Saved automatically in `localStorage` and displayed directly on the cabinet's 7-segment red LED `HIGH SCORE` counter.
* **Web Audio Arcade Tunes & SFX**: Synthesized entirely with Web Audio API—cheerful holiday *"Jingle Bells"* (Christmas Mode) and retro carnival barnyard rag (Farm Mode) that speed up in the final 20s frenzy, plus sleigh-bell shakes, bell *"tings"*, gift *"tocks"*, hen clucks, brass pin ticks, catch chimes, and countdown buzzer.
* **Desktop & Mobile Ready**: Single standalone `index.html` with zero build step and full touch support in portrait or landscape.
* **Optional Install as App (PWA)**: Play directly in the browser, or click **Save as App** to install on desktop or mobile with custom icons, full-screen standalone mode, and offline caching.

## Controls

* **Steer**: Move **Mouse / Touch drag** across the screen, or press `←` `→` / `A` `D` to turn the 3D steering wheel.
* **Start / Replay**: Click or tap the glowing 3D green **`START`** button / **`25¢ COIN`** slot on the deck, or press `Space` / `Enter`.
* **Switch Theme**: Click or tap the 3D **`FARM / XMAS`** lever on the deck, or press `T`.
* **Toggle Sound**: Click or tap the 3D **`SFX ON/OFF`** switch on the deck, or press `M`.
