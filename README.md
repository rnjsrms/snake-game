# SNAKE -- Classic Arcade Game

A polished, fully-featured Snake game built as a single self-contained `index.html` file using vanilla HTML5, CSS3, and JavaScript. No frameworks, no dependencies, no build step -- just open and play.

---

## How to Play

1. Open `index.html` in any modern browser (Chrome, Firefox, Edge, Safari).
2. Press **Space**, click **Start Game**, or press any arrow key to begin.
3. Guide the snake to eat the glowing red food.
4. Each piece of food grows the snake by one segment and earns **10 points**.
5. Avoid running into the walls or your own tail -- it's game over!
6. The game gets faster every **5 foods** you eat (leveling up).

---

## Controls

| Input | Action |
|---|---|
| Arrow Keys (Up/Down/Left/Right) | Move the snake |
| W / A / S / D | Move the snake (alternative) |
| Space | Pause / Resume |
| Touch Swipe | Move (mobile) |
| On-screen D-Pad | Move (mobile, shown on small screens) |

> **Tip:** You cannot reverse direction 180 degrees. Plan ahead!

---

## Features

- **HTML5 Canvas rendering** -- smooth, pixel-perfect gameplay at any size
- **20x20 grid** with subtle grid lines and a dark navy theme
- **Rounded snake segments** with a head-to-tail color gradient for depth
- **Animated eyes** on the snake's head that follow the direction of travel
- **Pulsing food** with a radial gradient and soft glow effect
- **Score, Best Score, and Level** displayed live in the HUD
- **Persistent high score** saved to localStorage -- survives page reloads
- **Progressive difficulty** -- tick rate decreases every 5 foods eaten
- **Pause / Resume** with Space bar or the on-screen overlay
- **Start, Pause, and Game Over overlays** with smooth fade transitions
- **New Best Score** celebration message on the Game Over screen
- **Responsive layout** -- canvas scales from 300px up to 600px
- **Mobile-friendly** -- touch swipe gestures + visible D-pad on small screens
- **No dependencies** -- pure vanilla JS, zero npm, zero build tools

---

## File Structure

```
snake-game/
  index.html   -- entire game (HTML + CSS + JS)
  README.md    -- this file
```

---

## Running Locally

Simply double-click `index.html` -- no server required. For the best experience use a modern Chromium-based browser.

If you prefer a local dev server:

```bash
# Python 3
python -m http.server 8080

# Node (npx)
npx serve .
```

Then visit `http://localhost:8080`.

---

## License

MIT -- free to use, modify, and distribute.
