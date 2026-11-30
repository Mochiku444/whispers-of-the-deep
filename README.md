# Whispers of the Deep

An atmospheric underwater exploration / survival / adventure game in a single HTML file. You are a deep-sea explorer who finds the abandoned research station *Meridian*. Explore five zones, manage your oxygen, gather resources, repair the station, upgrade your equipment, recover the crew's research logs and Data Cores — and descend to the Abyssal Heart to learn what happened to Dr. Elena Marr and her crew.

## Play

Open `index.html` in any modern browser (desktop or mobile). No server, no dependencies, works offline.

- **Swim:** WASD / arrow keys, hold mouse on the water, or the touch joystick
- **Dash:** Shift (or the touch DASH button) — faster, but burns extra oxygen
- **Interact:** E (or the touch USE button) — gather, read logs, use station consoles
- **Journal:** J · **Pause:** Esc / P

## Features

- Five connected zones on one large map, from sunlit shallows to the pitch-dark abyss
- Oxygen + health survival with air pockets, O2 kelp vents, and a fair respawn (lose 20% of carried common resources; upgrades, logs and shells are kept)
- 5 station repair modules and 6 equipment crafts that gate progression (Dive Lamp for the dark trench, Pressure Suit for the abyss, Power Core for the laboratory door)
- 10 story logs, 3 Data Cores, 12 hidden Memory Shells, a 9-step objective chain and an ending with a free-dive mode
- Synthesized Web Audio ambience and effects, graphics presets (Low/Medium/High), autosave to localStorage

## Tech

Vanilla HTML/CSS/JavaScript + Canvas 2D in one file (`index.html`), zero external dependencies. Progress saves to `localStorage` under `whispers_save_v1`; settings under `whispers_settings_v1`.
