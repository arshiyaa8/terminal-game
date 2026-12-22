# Terminal: the website

An interactive 3D website for **Terminal**, a small horror escape game set on the last metro of the night.

**Live site:** https://arshiyaa8.github.io/terminal-game/

![Terminal station with a green train](preview.jpg)

## Pages

| Page | Address | What happens | 3D background |
|---|---|---|---|
| Platform | `#platform` | A train arrives. Push the button to open the doors. | Pink-tiled station with swinging title letters |
| Home | `#home` | Pick one of six stops | Endless walk through a bending train |
| Story | `#story` | A diary, a newspaper and lost property | Tunnel full of floating belongings |
| How to play | `#how-to-play` | Rules and keys in a notebook | View from under a seat, in blue pen |
| Carriages | `#carriages` | Swipe through the three carriages | Train cut open like a toy |
| Mini game | `#mini-game` | Playable, one button | First-person train carriage |
| Crew | `#crew` | Tap a person to make them hop | Moving escalator |
| Play | `#play` | A ticket with the game's details | Morning city with kites and a passing train |

Train doors close and open between pages. On the home page the lights go out every so often, and something gets closer.

## Mini game

- Hold the button (or the space bar) to walk. Let go to hide under a seat.
- The lights flicker once as a warning, about 0.85 seconds before they go out.
- If you are still walking in the dark, it finds you.
- Reach the driver's cabin, 52 metres away, to win.

## How it works

**Tech:** HTML, CSS, JavaScript and WebGL 2. No frameworks, libraries, 3D model files or build step.

**Drawing each frame**

1. The scene is drawn once to store each pixel's colour number, shadow, distance and object number.
2. A second pass turns that into the comic look: pen outlines where objects meet, dotted shadows, and colours printed slightly off the lines.
3. The outlines switch between three versions about 7 times a second, so they wobble like hand-drawn animation.

**3D models:** everything is built in code from boxes, pipes, balls and flat shapes. The heaviest scene has about 60,000 triangles.

**Lights out:** the same scene is redrawn with a dark blue palette and pale lines.

**Lettering:** one alphabet in eight styles, including railway track, light bulbs, clouds and scribble. All fonts are stored inside the page.

**Sound:** made live with the Web Audio API. It stays off until you tap the speaker.

**Slower devices:** the 3D resolution drops automatically if the frame rate falls. Without WebGL 2, the pages still work with plain coloured backgrounds, except the mini game.

**Reduced motion:** if this is switched on in the device settings, the background animations stop.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole website |
| `preview.jpg` | The picture shown when the link is shared |
| `README.md` | This page |

## Run it

Download `index.html` and open it in Chrome, Edge, Firefox or Safari. There is nothing to install.

## Add the itch.io link

1. Open `index.html` and search for `ITCH_LINK`.
2. Paste the game's address between the quotes:

   ```js
   const ITCH_LINK = 'https://your-name.itch.io/terminal';
   ```

3. Save and commit. "Coming soon to itch.io" on the ticket becomes a "Play on itch.io" button.

## The game

Terminal is made in Unity. The game's code is in a separate repository: https://github.com/knaagar/terminal
