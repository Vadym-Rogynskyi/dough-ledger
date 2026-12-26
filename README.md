# Dough Ledger

Scale any bread by baker's percentage, work out the water temperature, and plan the bake around when you are awake.

**Live site:** https://vadym-rogynskyi.github.io/dough-ledger/

![Screenshot of Dough Ledger](cover.jpg)

## What it does

- Baker's percentages that balance as you type
- Sourdough starter flour and water counted properly
- Water temperature calculator
- Fermentation schedule that adapts to kitchen temperature
- Six formulas from baguette to brioche

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
