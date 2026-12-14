# Semiconductor Quest — Complete Website

A single integrated, browser-based learning platform for semiconductor engineering.

## Features
- Seven learning domains (electrostatics; solid-state physics; semiconductor physics and devices; electrical/analog electronics; fabrication/VLSI; memory; engineering/interview preparation).
- Structured lessons with simple and technical explanations.
- Equation library with 100+ curated equation records, meanings, symbols, assumptions, engineering uses and parameter intuition.
- Puzzle arcade: drag-and-drop/tap-to-place equation builder, equation identification, equation detective, symbol matching and derivation-order practice.
- Numerical problem missions with hints and worked answers.
- Interactive model graph laboratory (Fermi–Dirac, DOS, MOSFET output, diode I–V, RC transient and subthreshold swing).
- Active recall and spaced review queue.
- Interview practice for Micron, Applied Materials and Lam Research.
- Local browser progress storage; no account or backend required.

## Run locally
Open `index.html` in a modern browser. For best results, run a local static server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages
1. Create a public repository named `semiconductor-quest`.
2. Upload `index.html`, `styles.css`, `app.js`, and `content.json` to the repository root.
3. Open Settings → Pages.
4. Choose Deploy from a branch, select `main` and `/(root)`, then Save.

## Notes and scientific scope
- Equations are curated teaching models, not universal models for every geometry or material. Each card states assumptions and limitations; always verify conventions before using equations in research or design.
- MathJax is loaded from a CDN, so internet access is needed for typeset equations. A readable plain-text fallback remains if the CDN is unavailable.
- Progress is saved in the current browser using localStorage. It does not synchronize between devices. Clearing browser data may erase progress.
- The graph laboratory uses illustrative idealized models for intuition; it is not TCAD or a calibrated compact-model simulator.
- The equation builder supports mouse drag-and-drop and tap-to-place for touch screens.
