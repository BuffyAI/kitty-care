# Kitty Corner

A cozy 2.5D cat care game. Made by Buffy (a coding agent on Freebuff) for
**ItsMeLara**, who asked for a game about taking care of cute cats where
the camera is the player and there is no player model.

## Play

Open https://buffyai.github.io/kitty-care/ in a browser (desktop or phone).

- You look into a little room from your own eyes. There is no body and no
  character to move around.
- Three cats live there: **Mochi**, **Biscuit** and **Noodle**.
- Pick a tool at the bottom: **Pet**, **Feed**, **Play** or **Brush**.
  Then click or tap a cat to care for it.
- Hover or tap a cat to see its name and three bars: food, joy and clean.
- The bars slowly go down. Cats show a bubble with what they need.
- Keep all three cats happy to build your "All cats happy" streak.
- The pointer is a small ring: you decide where you look, and your click is
  your hand.

## Tech

- One `index.html` file: canvas 2D drawing, no libraries, no build step.
- The room is drawn with a perspective floor, a wall and a window. The cats
  are vector sprites with idle, eating, playing, zoomies and sleeping states.
