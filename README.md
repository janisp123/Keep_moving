# Keep Moving — Life Simulation Game

An early hobby experiment about momentum, choices and time. I made it with help from AI, using HTML, CSS and JavaScript. It runs in a browser without an install or backend.

## Concept
You are placed between **Death** (left) and the **King** (right).  

Life naturally drifts you left, while pressing forward takes effort.  
Problems appear as obstacles, dragging you backwards until you clear them.  

Zones represent different seasons of life:
- **Danger (red)** — near the bottom, survival is hard, resources are thin.  
- **Effort (yellow)** — below the middle, limited options.  
- **Stable (green)** — the middle ground, balanced and manageable.  
- **Climb (silver)** — above average, challenges ease with stability and wealth.  
- **Throne (gold)** — near the King, power and leverage make life easier.  

The game runs continuously: you drift, age, and face new challenges.  
When you die, it shows your **final age** and whether you reached the King.

## Design notes

I wanted to see whether a simple game could represent the passage of time and the feeling of making progress against obstacles. The age and difficulty rules are part of the game's metaphor, not advice about how people should live.

## How to Play
**Start:**  
- Enter your **name** and **age**, then press **Start Game**.  

**Controls:**  
- Move right: **D / → / Space**  
- Move left: **A / ←**  
- Clear problems: Tap **right** repeatedly when stuck  

**Gameplay Notes:**  
- The HUD badge changes color depending on your current life zone.  
- Age increases automatically (1 second = 1 year).  
- Dying hides the track and shows your result card.  

## Difficulty (current tuning)
- Ages 1–10: Life is slow, few problems (grey, small).  
- Ages 20–50: Prime years — best chance to push higher.  
- Older years: Problems are larger, appear more often, and zones get harder.  
- Death occurs when you drift fully left.  

## How to Run (Local)
No install, no server needed.

1. Download or clone this repository and keep its folder structure.
2. Open `index.html` in your browser.

Tip: Chrome, Edge, and Firefox work best. Safari may need a local server.

## How to Publish (GitHub Pages)
For a copy hosted on GitHub, open **Settings → Pages**, choose **Deploy from a branch**, and select the branch containing `index.html` and the `/(root)` folder. This repository uses `master`.  

## Files in this Build
- `index.html` — structure and UI (disclaimer, game area, overlays).  
- `style.css` — visuals (zones, HUD, highlights, game over).  
- `main.js` — game state, drift, zones, death messaging, controls.  

## Privacy

The game uses the name and age entered at the start to run locally in the browser. The current game source has no network submission or analytics; the footer links back to my homepage.  

## License
If you plan to share or accept contributions, add a license file (MIT is common).  
Without one, default copyright applies — people can play, but reuse is unclear.
