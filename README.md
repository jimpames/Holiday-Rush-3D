<img width="1912" height="939" alt="holiday-rush-3d" src="https://github.com/user-attachments/assets/15991bb5-4915-46cc-acaf-8411f3cd2aa7" />
# 🎄 Holiday Rush 3D

game website and play guide
https://n2nhulabs.store/holidayrush/

VIDEO OVERVIEW HELICOPTER SIM BONUS
https://youtu.be/S9BqhBliD_8?si=-XvoXNA1JBwhSLXp

**A multiplayer, open-world holiday driving game in a single HTML file.**
No install, no plugins, no build step. Open the page and drive.

▶️ **Play it live:** [holidayrush3d.online](https://holidayrush3d.online)
🎬 **Trailer:** [YouTube](https://youtu.be/-rqvQDUZlfs)

*Coded by Jim Ames (N2NHU), Claude & Gemini, 2026. Newburgh, NY, USA. A North Pole Studios / N2NHU Labs production.*

---

## What it is

You're a holiday delivery driver in a snowy North Pole town that's rebuilt every level. Work through your Holiday List of gifts before the clock runs out. Dodge the North Pole Police, keep an eye on your fuel and your engine, and don't run over the penguins.

Pick up three traffic tickets in one level and the force field around town flickers open. That reveals the **North Pole Speedway**, and a live NPN television broadcast of **The North Pole 200** begins.

All of it runs in one web page: the physics, the AI traffic and wildlife, live multiplayer, voices, music, and the TV broadcast.

---

## Features

### 🚗 The open world
- **A new town every level:** the street grid, stores and landmarks are generated fresh. Landmarks sit at the end of every road, including the Fusion Power Plant, Santa's House, the Elf Workshop, the International Sleigh Port, U S Mail and the Cop Shop.
- **Arcade driving physics:**
  - Drift
  - Body roll
  - Off-road drag
  - Sub-stepped collisions against buildings, trees and vehicles
- **Fuel and engine damage:** buy fuel with candy canes. Crashing into buildings or wildlife damages your engine.
- **Level timer:** 5:00 on level 1, then 20 seconds less each level, down to a minimum of 3:00. Run out and you get **Grinched**.

### 🚓 Living traffic and characters
- **AI shoppers:**
  - Drive in their lane, wait at traffic lights, and give way.
  - Park at stores, then walk in and back out with their gifts.
  - Chat out loud as they go.
  - Pass stopped cars, and get themselves unstuck when they wedge against a building.
- **Traffic lights** at every intersection, with red, yellow and green phases.
- **North Pole Police:**
  - Radar clocks you at more than 10 mph over the 55 mph limit.
  - Running a red light or crashing into buildings also gets you pulled over.
  - An officer walks up to your car and gives you a waving-arms lecture.
  - Get boxed in by cruisers and the whole squad kneels and takes aim: you're Grinched.
- **Service vehicles that answer your mistakes:**
  - North Pole Heating & Gas van (crash into a building)
  - Department of Environmental Conservation ranger (hit wildlife)
  - U S Mail car
  - Sleigh Port arrivals and departures with reindeer and elves
- **Wildlife that holds a grudge:** hit a polar bear or a bird and it comes back as twice as many.

### 🏁 The North Pole Speedway (hidden level)
- **Getting in:** collect three tickets in one level and the force field opens.
- **Manual 6-speed gearbox:**
  - Paddle shifting
  - A rev bar with a shift light
  - A rev limiter
  - Anti-stall
  - Protection against downshifting into too low a gear
- **The race:** five AI racers, two laps, and rubber-band AI that speeds up or slows down to keep the race close.
- **Pit stops:**
  - Fuel and tire wear on every lap.
  - Divert lights guide you into the pit lane, which has a 45 mph limiter.
  - An elf crew jacks up the car, changes all four tires and refuels you.
  - A lollipop sign flips from STOP to GO when you're done.
- **Track marshals:** if you get stuck on the wall, they run out and push you back onto the track.
- **Start and finish:**
  - A start-light tree.
  - Flag girls with yellow, green, white and checkered flags.
  - **Kringle & Söhne official timing:** a live board, an analog race clock and a watch advert.

### 📺 NPN, the North Pole Network
- **Opening:**
  - A crane shot rises from your car over the whole city.
  - The speedway appears with a burst of sparkles.
  - Title card: *"The North Pole 200"*.
- **The GoodDeer Blimp:** play-by-play announcer **Howard Gosell** rides in the gondola.
- **Jumbotron:** across from the grandstand, showing a **live camera feed from the blimp** (rendered to a texture in real time).
- **Live race calling:** lead changes, positions gained and the final lap.
- **A sports-TV crawl** along the bottom of the screen: live standings, driver bios, weather and betting odds.
- **Photo finish:** captured from the blimp camera and shown next to the official times.
- **Sign-off:** Howard signs off for NPN.
- **Race music:** an upbeat *Jingle Bells* arrangement (public domain, 1857) synthesized live with Tone.js.

### 🌐 Multiplayer
- **Live rooms:** players in the same room see each other's cars, updated 10 times per second, with smoothing so remote cars move smoothly.
- **Remote police:** police cruisers chasing other players are shown too.
- **Minimap:** the world minimap shows every driver, color-coded.
- **Leaderboard:** a global arcade-style high-score table, shown on the attract-mode title screen.

### 🔊 Audio and voice
- **Engine sound:** synthesized to follow your revs, with the right gear for the speed (or your own gear on the speedway).
- **Voices:** characters speak with Web Speech text-to-speech, using a priority queue so lines aren't cut off. Voices include the cop, the gas man, the ranger, the elves, the shoppers and Howard.
- **Sound effects:** sirens, impact guns, the whoosh, the magic reveal and fanfares, all generated live in the browser. There are no audio files.

---

## Controls

| Key | Action |
|---|---|
| **W A S D** / Arrow keys | Drive / steer |
| **Space** | Drift |
| **C** | Change camera (chase, first-person, trunk) |
| **T** | Open trunk |
| **R** | Reset (on the speedway: back onto the racing line) |
| **V** | Voices on/off |
| **E** / **Shift** | Shift up *(speedway)* |
| **Q** / **Ctrl** | Shift down *(speedway)* |
| **M** | Race music on/off *(speedway)* |
| **Enter** / **Space** | Skip a TV cutscene |

On-screen paddles and touch controls are available for mouse and touch screens.

> 💡 If you click another window or monitor, the game releases all keys and asks you to click back in, so you don't end up stuck holding the gas.

---

## Tech stack

| | |
|---|---|
| **Rendering** | [Three.js](https://threejs.org/) r128 (WebGL), including render-to-texture for the jumbotron and photo finish |
| **Audio** | [Tone.js](https://tonejs.github.io/) 14.8: engine, music and sound effects all synthesized live |
| **Speech** | Web Speech API (`speechSynthesis`) |
| **Multiplayer** | Firebase Realtime Database (Firestore fallback) |
| **UI** | Tailwind CSS (browser build) |
| **Character skins** | AI-generated texture sheets, embedded in the file |

**One file:** the shipped game is a single self-contained `.html` file of about 1.4 MB, with the skins embedded. There's no bundler and no server-side code.

---

## Architecture

Holiday Rush was designed from the start to be **algebraic, config-driven and event-driven**:

- **One settings object:** `GAME_SETTINGS` holds every tunable value (vehicle physics, police, fuel, level timer, pit stops, gear ratios, NPC behavior) in one place. Gameplay code reads from it and doesn't hard-code numbers.
- **Event bus:** systems talk through `bus.emit(...)` and `bus.on(...)` (for example `game:victory` and `police:storefront_crash`) instead of calling each other directly. That's why big features like the speedway, the pit lane and the TV broadcast could be added without rewriting what was already there.
- **Data-driven content:** racers, sponsors, landmarks, voice profiles, poses and crawl copy are plain data tables.
- **State machines:** every scripted actor runs on simple states, for example `CRUISING → DRIVING_TO_STORE → WALKING_TO_STORE`, or the race's `INTRO → COUNTDOWN → RACING → DONE`.

A debug handle, `window.__holidayRush`, exposes game state for testing in the browser console.

---

## Running it

### Play locally
Download the HTML file and open it in a modern browser (Chrome or Edge recommended). Single-player works offline once the CDN libraries have loaded.

### Host it
Upload the HTML file to any static web host. Two recommendations:

- **Use HTTPS.** Browsers need it for some features to work reliably.
- **Don't let browsers cache the HTML**, or players keep running old builds. On Apache, add this to `.htaccess`:

  ```apache
  <FilesMatch "\.html$">
    Header set Cache-Control "no-cache, must-revalidate"
  </FilesMatch>
  ```

The current build is shown at the bottom-left of the screen (for example `build 2026.11.27-speedway13-npn-tv`), so you can check which version a player has.

### Multiplayer (Firebase)
1. Create a Firebase project and enable the **Realtime Database**.
2. Put your Firebase web config in the config block in the HTML.
3. Set the database rules so players can read and write their room and the high-score table. The data lives at:
   - `rooms/{room}/players/{uid}`: live player state
   - `highscores/{runId}`: leaderboard entries

Without Firebase configured, the game falls back to single-player.

---

## Credits

- **Design, direction & architecture:** Jim Ames (N2NHU), N2NHU Labs, Newburgh, NY
- **Code:** Claude (Anthropic) & Gemini (Google), directed by Jim
- **Character and vehicle skins:** AI-generated texture sheets
- **Music:** *Jingle Bells* by James Lord Pierpont (1857, public domain), arranged in code

All companies, products and people in the game (Kringle & Söhne, GoodDeer, Howard Gosell, Peppermint Gas, NPN and so on) are fictional parodies made up for the game.

---

## License

* holiday rush 3D is GPL3 (C) 2026 jim ames. by n2nhu labs*

🎅 **Drive safely, 55 MPH in town.**
