# Interactive graph guide

## Where it lives

- Graph UI: `src/components/UlyssesGraph.jsx`
- Graph data and build inputs: `src/data/` and `scripts/`
- Live site: https://adamaslan.github.io/ulysses-graph-app/
- Static summary page: `docs/ulysses-graph-summary-2026-10-12.html`

## Use it

- Switch layers: Core, Motifs, Structure, All, and Passages.
- Search nodes and passages, or use List view for a keyboard-first path.
- Click a node for its quotes, notes, and direct connections.
- Drag nodes to pin them, adjust Spread, and use Timeline or Radial presets.
- Export or import a saved layout when a hand-arranged view matters.
- Use Fullscreen for reading; Esc clears the current selection.

## Live versus in review

`main` deploys to GitHub Pages. Treat a PR preview as review-only until the live site still opens, searches, selects, drags, and renders on desktop and a phone-width viewport.

## Verification after graph changes

Run `npm test`, `npm run lint`, and `npm run build`, then inspect the built page. Check node and edge counts when `src/data/` changes.
