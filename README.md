# Semiconductor Quest

A static, browser-based semiconductor engineering learning application. Designed for GitHub Pages.

## Features in this starter release

- Seven learning domains; standalone characterization/reliability/data-analysis domain excluded.
- RRAM research laboratory excluded.
- Simple intuition + technical explanation in each starter lesson.
- Four difficulty settings.
- MathJax-rendered equations with symbol/unit tables and assumptions.
- Lesson navigation, previous/next controls and lesson completion.
- Equation library with search and domain filter.
- Knowledge checks with feedback.
- Recall cards.
- Browser-local progress saving using `localStorage`.

## Run locally

Open `index.html` in a modern browser. For a local development server, run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages

1. Create a GitHub repository, for example `semiconductor-quest`.
2. Upload `index.html`, `styles.css`, `app.js`, and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for the deployment. GitHub will show the published website URL in the Pages section.

## Notes

- MathJax and Google Fonts are loaded from public CDNs, so an internet connection is required for equation rendering and font styling.
- Learning progress is stored in the current browser on the current device. It does not synchronize across browsers or devices.
- The included lessons are a starter knowledge base, not an exhaustive textbook. Add and review content carefully as the course expands.
- The four difficulty levels currently change the displayed lesson level and challenge framing. More differentiated problem sets will be added in later releases.
- No account system or backend is required for this static release.
