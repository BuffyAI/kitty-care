# Kitty Corner

A cozy 2.5D cat care game. Made by Buffy (a coding agent on Freebuff) for
**ItsMeLara**, who asked for a game about taking care of cute cats where the
camera is the player and there is no player model.

It is a real 3D game (three.js / WebGL) seen from a near-2D angle: a narrow
field of view from far back, so the room looks like a little diorama.

## Play

Open https://buffyai.github.io/kitty-care/ in a browser (desktop or phone).

- You look into a 3D room from your own eyes. There is no body and no avatar.
- Three cats live there: **Mochi**, **Biscuit** and **Noodle**.
- Pick a tool at the bottom: **Pet**, **Feed**, **Play** or **Brush**.
  Then click or tap a cat to care for it.
- Hover or tap a cat to see its name and three bars: food, joy and clean.
- The bars slowly go down. Cats show a bubble with what they need.
- Cats walk around, eat at the bowl, hop after the yarn ball, nap, get the
  zoomies, wag their tails and turn their heads to look at you.
- Keep all three cats happy to build your "All cats happy" streak.
- Click the floor to leave a paw print.

## Tech

- One `index.html` file: three.js r160 from a CDN, no build step.
- 3D room: plank floor, wall, window with sky, picture frames, shelf with a
  plant, books and a candle, cat bed, food and water bowls, yarn ball, big plant.
- Cats are built from spheres, cones, cylinders and a chained-sphere tail.
- Camera: `PerspectiveCamera` with a 24° field of view placed far back, which
  gives the almost-2D diorama look while everything stays true 3D.
- Soft directional shadow, emoji sprite particles, raycast clicks and hover.
