# Changelog — Whispers of the Deep

## [1.1.0] — 2026-11-30
Dynamic floating joystick (touch controls only — gameplay mechanics, movement speed, and progression unchanged).

- The fixed bottom-left joystick is replaced by a dynamic floating joystick: touching anywhere on the left half of the screen spawns the joystick centered exactly at the touch point, and that point becomes the drag origin.
- Drag direction and magnitude drive movement exactly as before (same 42 px handle radius, same dead zone and speed curve — the input consumer is untouched); the handle is clamped to the maximum radius.
- Releasing the finger hides the joystick and zeroes its input; the next touch creates a fresh joystick at the new position.
- The active pointer ID is tracked, so other fingers cannot steer or steal the stick; the right half stays free for the USE/DASH action buttons (full multitouch).
- Changing orientation or resizing mid-drag resets the stick, so movement can never get stuck.
- Same visual style (118 px base, 52 px knob, seafoam glass); desktop keyboard + mouse controls are unchanged.
- QA: 29 touch/desktop checks passed (spawn positions, diagonal movement, radius clamp, multitouch non-interference, USE-button multitouch, release/re-touch, right-half rejection, rotation mid-drag, desktop regression), zero console errors.

## [1.0.1] — 2026-11-30
Control-system audit fixes (control layer only — no gameplay mechanics or design changes).

- Touch controls now adapt to the input actually in use: the virtual joystick and touch buttons appear when the primary pointer is coarse (`(pointer: coarse)`) or after the user's first real touch, instead of appearing on every touch-capable device. On touchscreen laptops the joystick stays hidden while using keyboard + mouse and appears the moment the screen is touched.
- Guarded the joystick's `setPointerCapture` call so an inactive-pointer edge case can no longer throw a console error.
- Verified by a 36-check control audit (desktop / touch phone / simulated hybrid / resize & orientation at five sizes) plus a gameplay regression pass — all passing, zero console errors.

## [1.0.0] — 2026-11-30
Initial release (training project).

- Complete single-file HTML5 Canvas underwater exploration / survival / adventure game.
- One continuous side-view world (~4800×2700) with five zones: Sunlit Shallows, Kelp Forest, Station Meridian, Twilight Trench, and the Sunken Laboratory + Abyssal Heart.
- Diver with swim + dash movement (keyboard/mouse and touch joystick), oxygen and health survival systems with fair death/respawn recovery.
- Four resources (Scrap Metal, Kelp Fiber, Glow Crystal, Pearl), 3 story Data Cores, 12 hidden Memory Shells, 10 research logs telling the story of Dr. Elena Marr and the Heart of the Deep.
- Five station repair modules with real effects (Oxygen Generator, Workbench, Sonar Array, Power Core, Research Terminal) and six workbench equipment crafts (O2 Tank Mk II/III, Fins Mk II, Dive Lamp, Pressure Suit, Scanner).
- Guided 9-step objective chain ending at the Heart of the Deep ("The Answer" ending screen, stats, Continue Free Dive).
- Sea life: fish schools, turtle, manta ray, jellyfish, trench eels, urchins, clams; particles, god rays, darkness/lighting system, parallax layers.
- Synthesized Web Audio soundscape (ambient drone, bubbles, sonar, pickups, crafting, hurt, log chime, ending swell), stereo panning, mute toggle.
- Graphics presets Low/Medium/High in the menu settings (switchable without resetting the run), responsive HUD for phones and desktop, localStorage save (`whispers_save_v1`) + settings (`whispers_settings_v1`).
