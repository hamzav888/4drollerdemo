# 4-D Roller Maze — demo

A one-level preview of a 3D sphere maze built for half-open foldable phones. A glass orb holds three nested maze shells. Tilt the whole orb and gravity rolls a chrome ball through each shell and down a glowing hole to the next, until it reaches the tesseract at the core.

## Play

Open `index.html` in a browser (it loads Three.js from a CDN, so you need to be online), or visit the GitHub Pages site for this repo.

## Controls

- **Left / Right** (or drag the tilt pad sideways): roll the orb
- **Up / Down** (or drag the tilt pad up/down): tip the orb toward or away from you
- **Space / B** (or BLAST): smash the maze walls around the ball (charges refill every 9 s; crates give 3)
- **SND**: toggle sound

## Features

- Three nested spherical mazes with real 3D ball physics, holes between shells and a cutaway camera
- Destructible walls: blasts and mines smash them
- Mines, plus crates for Blast, Shield, Magnet, Feather (low gravity) and Phase (roll through walls)
- Radar that points to the next turn, XP, combos and roller levels 1–5 with perks
- Tilt-pad phone graphic that turns exactly like the orb
