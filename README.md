# brishabkc24.github.io

My portfolio: one hand-built page in HTML, CSS and JavaScript. No framework,
no build step, nothing to install. It shows what I have built and lets you play
with it in the browser instead of just reading about it.

**Live:** https://brishabkc24.github.io

![The home page: "I build tools that teach", three figures under the buttons, and a breadth-first search drawn across the right half of the hero.](docs/hero.png)

## What is on the page

A numbered workflow, hairlines between stages, set in Geist throughout on
oat paper with one blue, and a dark rendering of the same system behind the
toggle.

1. **Two live apps, two games.** The projects as an index, each with what it
   does, what it is built with, and links to the app, the repo or the download:
   - [CodeSeat](https://codeseat.onrender.com), a live classroom for coding
     lessons ([repo](https://github.com/brishabkc24/codeseat)).
   - [Exam](https://examnepal.onrender.com), practice and mock tests for
     Nepal's entrance and job exams ([repo](https://github.com/brishabkc24/examnepal)).
   - [Bagh Chal](https://github.com/brishabkc24/Bagh-Chal), the Tigers and
     Goats game with a minimax AI.
   - [Maze Pathfinding Visualizer](https://github.com/brishabkc24/maze-pathfinding-visualizer).
2. **Play the tigers, or the goats.** My desktop Bagh Chal, playable in the
   browser: goats or tigers against the minimax AI at three levels, or two
   players on one screen, with undo, hints, and a table that shows exactly how
   the AI scores the position.
3. **Watch two searches race.** BFS and A\* race through the same maze side by
   side, with counters for cells explored and path length, a slider for how
   many loops the maze has, and a speed slider. Under 480px it shows a
   recording.
4. **Stories in forty seconds.** Four of my Shorts and reels, made in Blender,
   linking to YouTube (3rd Benchers) and Instagram (@dreamwithclaude).
5. **Follow a year of commits.** A day-by-day chart of my commits drawn from
   the GitHub API, live figures and the three most recently pushed repos.
6. **Who builds this.** A small portrait beside the name, three facts, two
   sentences, then achievements and skills as rows.

The hero's canvas is the page's signature. Every search has a goal: the flood
spreads ring by ring, and when it reaches the goal the shortest path is traced
back in blue, cell by cell. Move the pointer and a search starts from that cell
towards a fresh goal; a tap adds another. With `prefers-reduced-motion` only
the resting picture is drawn. The page closes on an email address set large.

![The projects: CodeSeat and Exam tagged live, then Bagh Chal and the maze visualizer, each beside a picture of the app.](docs/projects.jpg)

![BFS and A* after a race on the same maze, with cells explored and path length for each.](docs/demo.png)

![Bagh Chal on the page: the wooden board, and the side panel with counts, the side and level switches, and the AI explanation.](docs/baghchal.jpg)

![Four upright video frames: an electricity bill for 3,419 crore, a tunnel under a bank, a fake officer's convoy, and Dream with his robot at night.](docs/videos.jpg)

## How it is built

| File | What it does |
| --- | --- |
| `index.html` | The page: semantic sections, one `h1`, Open Graph and Twitter tags, a skip link, an inline SVG icon sprite. |
| `tokens.css` | The design tokens: colours in OKLCH, the type scale, spacing, motion, the light block and the dark block derived from it. |
| `base.css` | The base rules every page shares: reset, container, headings, focus ring, the photograph treatment. |
| `styles.css` | The page itself: nav, hero, the six stages, the close, the footer, and the breakpoints at 60rem and 480px. Every colour and length goes through a token. |
| `script.js` | Nav, theme toggle (saved in `localStorage`, follows the OS setting until you pick one), the GitHub API fetch and the commit chart (cached for an hour), and the hero canvas. |
| `demos/maze-race.js` | The maze demo: recursive-backtracker generator, braiding, BFS and A\* as generator functions, and one `requestAnimationFrame` loop that steps both in lockstep. |
| `demos/bagh-chal-engine.js` | The Bagh Chal rules engine (neighbour table, placement and movement phases, captures, threefold repetition, undo) and the minimax search with alpha-beta pruning, ported from my Python game. |
| `demos/bagh-chal-worker.js` | A Web Worker that runs the search off the main thread, so even the Hard level never freezes the page. |
| `demos/bagh-chal.js` | The Bagh Chal board, controls and the panel that explains the AI's score. |
| `404.html` | What GitHub Pages serves for unknown paths. |

The page renders fully without JavaScript; the scripts only add the demos and
the live numbers. All motion is gated behind `prefers-reduced-motion`.

## Run it locally

Any static server works. With Python:

```
python -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

GitHub Pages serves the `main` branch. Every push republishes the site at the
URL above; there is no workflow to maintain.
