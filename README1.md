# The Infinite World

A small first-person exploration game that runs in the browser. Wander through a procedurally built landscape, find memory fragments, meet characters, and see what waits at the edge of the world.

**Play it:** [infiniteworld1.netlify.app](https://infiniteworld1.netlify.app/)

## Run locally

There is no build step or package install. Open `index.html` in a recent desktop browser to start the game. For the most reliable results, serve the folder with any static web server and open the local address it gives you.

## Controls

| Key | Action |
| --- | --- |
| W, A, S, D | Move |
| Mouse | Look around; drag with the left button if pointer lock is unavailable |
| Shift | Sprint |
| Alt | Walk slowly |
| Space | Jump; hold while airborne to glide |
| C | Crouch, or dive while swimming |
| E | Interact, talk, or read |
| V | Switch camera view |
| J or Tab | Open the journal |
| H | Open help |
| Esc | Pause |
| P | Photo mode |
| B | Drone camera |
| M | Mute audio |
| F | Mount or leave the hoverbike |

The game also explains the controls in its in-game help panel.

## Put it on GitHub Pages

1. Create a GitHub repository and add `index.html` and this `README.md` to its root.
2. In the repository, open **Settings → Pages**.
3. Set the source to **Deploy from a branch**, choose your main branch and the `/ (root)` folder, then save.
4. GitHub Pages will show the published address in the Pages settings once the site is ready.

## Notes

The game is self-contained: its HTML file includes the styles, game code, and bundled Three.js library, so it does not need a separate asset folder or dependency setup. The bundled Three.js license notice is included in `index.html`.
