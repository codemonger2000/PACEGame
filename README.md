# Campa PACE Reaction Test

A 30-second reaction game for Campa PACE. Plain HTML, CSS and JavaScript, no build step.

## Files
- `index.html`: the whole game (screens, styles, game logic, soundtrack)
- `pace-logo.png`: PACE wordmark, cut from the KV
- `bottles.png`: bottle cutout, cut from the KV
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## Publish on GitHub Pages
1. Put these files in the root of the repository.
2. Go to Settings > Pages.
3. Under Build and deployment, choose Deploy from a branch, branch `main`, folder `/ (root)`, and save.
4. The game goes live at `https://<your-username>.github.io/<repo-name>/` within a minute or two.

## Not live yet
- Crowd figures (the graph, players today, Top X%) are sample data. A small backend that stores anonymous results is needed for live numbers.
- Personal bests are saved in each player's browser only.
- Logo and bottle images are cutouts from the KV. Swap in the official assets before launch.
"# PACEGame" 
