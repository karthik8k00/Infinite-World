# The Infinite World

The Infinite World is a 3D browser exploration game built around an open landscape, environmental storytelling, and discovery. Players explore at their own pace, meet characters, collect memory fragments, and uncover the story of the world.

**Live game:** [infiniteworld1.netlify.app](https://infiniteworld1.netlify.app/)

## Project overview

The game runs directly in a web browser and is packaged in a single `index.html` file. It does not require a build process or separate asset downloads.

### Technologies

- **HTML** for the game page and interface
- **CSS** for layout, visual effects, and responsive interface elements
- **JavaScript** for gameplay, world generation, interactions, and game systems
- **Three.js (r128)** for 3D rendering with WebGL
- **Web Audio API** for in-game sound and audio effects

The project file includes the bundled Three.js library and its license notice. The source does not identify a particular code editor or other authoring software.

## Controls

| Input | Action |
| --- | --- |
| W, A, S, D | Move |
| Mouse | Look around; hold the left button and drag if needed |
| Shift | Sprint |
| Alt | Walk slowly |
| Space | Jump; hold while airborne to glide |
| C | Crouch or dive while swimming |
| E | Interact, talk, or read |
| V | Switch camera view |
| J or Tab | Open the journal |
| H | Open help |
| Esc | Pause |
| P | Photo mode |
| B | Drone camera |
| F | Mount or leave the hoverbike |
| M | Mute audio |

A full controls guide is also available in the game.

## Run locally

Open `index.html` in a recent desktop browser. If the browser blocks any features when the file is opened directly, serve the folder with a local static web server and open its local address instead.
