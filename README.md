# Adtech intelligence terminal

Bloomberg / trading-terminal-style marketing intelligence dashboard. A static single-page app: GSAP snap-scroll between four pages, a WebGL "data-mesh" background (Three.js), and an Overmind agent trace log that updates on interaction.

The current README in the repo is already clear and accurate. This draft keeps that content, adds a short impact line, topics-friendly wording, and a screenshots section. Also remove the committed `.DS_Store` file when changes are applied.

## What it is

A front-end prototype for a marketing intelligence workflow:

- **Market Intelligence** — scan trends and segments
- **Strategy Generator** — produce a strategy from the current context
- **Budget Scenario Planner** — switch budget scenarios
- **Campaign Performance** — inspect results
- **Terminal** — a plain-English agent trace that appends when you navigate, click, or press RUN

All API data (Tavily, Supabase, Thrads, Meta, Google, and similar) is **mocked** in `src/data.js`. The shapes mirror real endpoints so the UI can be wired later. This is a zero-build prototype, not a production app.

## Features

- Four snap-scrolled pages in a terminal-style shell
- Three.js ambient data-mesh background
- Interaction-driven trace log (not a timer)
- Design tokens in `src/theme.css` (Space Grotesk headings, IBM Plex Sans UI)

## Tech stack

- React 18 (UMD) + Babel Standalone — JSX is transpiled in the browser
- Three.js (r128) — `src/webgl.js`
- GSAP + ScrollTrigger — snap-scroll paging (`src/AppDesktop.jsx`)
- Plain CSS design tokens — `src/theme.css`
- Static entry: `adtec.html`

## How to run

No build step. Serve the folder over HTTP (not `file://`, so the browser will load the `.jsx` modules):

```bash
npx serve .
# or
python3 -m http.server 8000
```

Then open `adtec.html`.

To move to Vite later: `npm create vite@latest adtec -- --template react`, switch the `window.X` globals to ES modules, and install `react`, `react-dom`, `three`, and `gsap` from npm. See the current README for the porting notes.

## Screenshots

<!-- Capture the four pages and the trace log. -->
_Add screenshots of Market Intelligence, Strategy Generator, Budget Scenario Planner, Campaign Performance, and the terminal log._

`INTEGRATION.md` in the repo describes how this front end was meant to connect to a backend.
