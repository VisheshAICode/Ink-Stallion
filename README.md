# Ink Stallion

**I spilled ink on my code. It ran away.**

A drop of black ink falls on rice paper. The stain grows, starts to beat like a heart, and a horse stands up out of it. He shakes his mane, runs through misty mountains, leaps across a red sun and rears up in front of it.

By **Vishesh AI & Code** (Vishesh_Ai_Code) · BUILD BEYOND LIMITS.

## Features

- Real fluid simulation: the ink behind the horse is carried, pushed and swirled by his own movement
- A horse made only of brush strokes, with bristles, wet edges and dry ends
- A full gallop, leap and rearing pose, built from joint angles
- 156 locks of mane and tail that react to wind and gravity
- Ink splashes at the hooves, pale horses in the mist, moving mountains and a brushed red sun
- Move the pointer to stir the ink
- No image files, no video footage, no 3D models, no libraries

## Technologies

JavaScript and WebGL2 (GLSL shaders).

## Dependencies

To watch: nothing to install. You need a current version of Chrome, Edge or Firefox with graphics acceleration turned on.

To change the code: Node.js 18 or newer. `npm install` downloads esbuild, which joins the source files into one.

## Installation

Unzip `Ink_Stallion.zip` anywhere.

## Run it

**Easy way:** double-click `index.html`. The finished program is already built in `stallion.js`, so it also works offline.

**After changing the code in `src`:**

```bash
npm install
npm run build
```

Then reload `index.html`. Or run `npm run watch` and open http://localhost:5173

## Controls

| Control | What it does |
|---|---|
| Buttons, or `1` to `4` | Jump to Spill, Wake, Run or Leap |
| Move the pointer | Stir the ink. Hold the button to push harder |
| `Space` or click | Leap (after the story, when he runs freely) |
| `P` | Pause |
| `R` | Start again |

After the story ends he lands and keeps running for as long as you like. The page has no sound: the music in the reel was made separately.

**Slow computer?** Make the browser window smaller.

## Project structure

```
Ink_Stallion/
├── index.html
├── style.css
├── stallion.js         the finished, built program
├── package.json
├── README.md
└── src/
    ├── main.js         puts every frame together, controls
    ├── story.js        what happens when, and the camera
    ├── horse.js        skeleton, gallop and brush strokes
    ├── hair.js         mane and tail
    ├── brush.js        draws a line as a brush stroke
    ├── water.js        the fluid simulation
    ├── paper.js        paper, mountains, sun and final picture
    └── gl.js           small WebGL2 helpers
```

## How it works

1. `horse.js` holds one stride of a gallop as two tables of leg angles, one for the front legs and one for the hind legs. Each of the four legs reads its table a little later than the one before.
2. The skeleton becomes lines with a width, and `brush.js` paints them with bristles.
3. The same strokes push the fluid in `water.js`, so the ink trail follows the real movement of the horse.
4. `paper.js` lays everything on the sheet the way ink works: more ink lets less light through.

## Make it yours

- Speed: `FAST` in `src/story.js`
- The way he runs: `FORE` and `HIND` in `src/horse.js`
- Length of mane and tail: `len` in `src/hair.js`
- Size and colour of the sun: `red` in `src/paper.js`
