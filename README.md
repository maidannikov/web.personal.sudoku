# Sudoku Studio

Sudoku Studio is a polished browser Sudoku game, built end-to-end as a personal
project: requirements, planning, architecture, implementation, tests,
documentation, iteration, and GitHub Pages deployment. See [docs/](./docs) for the
full spec, architecture, and retrospective.

## Play Online

Play in your browser:

```text
https://sudoku.maidannikov.site
```

The game is a static browser app, so there is no account, backend, or install
step required.

## Game

Fill a 9x9 Sudoku board so every row, column, and 3x3 box contains the digits
1 through 9 exactly once.

Features:

- generated puzzles with unique solutions
- Easy, Medium, Hard, and Expert difficulty levels
- mobile-friendly two-screen flow: difficulty selection first, board second
- desktop layout with the same flow and compact side controls
- notes mode for candidate numbers
- hints, undo, redo, pause, reset, and share actions
- fullscreen pause and completion overlays
- red cell feedback for incorrect values
- automatic light/dark theme based on device preference
- keyboard and touch-friendly controls
- local progress persistence

## Run Locally

```sh
npm run build
npm test
npm start
```

Then open:

```text
http://localhost:4173
```

## Deployment

GitHub Actions runs the tests and builds the browser bundle for pull requests.
A push to `main` or a manual run on `main` publishes the game to GitHub Pages.
Progress is stored locally in the browser and stays with the same HTTPS domain.

## Project Docs

- [docs/SPEC.md](./docs/SPEC.md)
- [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md)
- [docs/RETROSPECTIVE.md](./docs/RETROSPECTIVE.md)
