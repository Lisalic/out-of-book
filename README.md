# Out of Book

Out of Book is a chess opening trainer that runs in the browser. You drill the lines in your repertoire, and at some point the opponent can leave them, so you play on against an engine.

![A drill in the Italian Game: the opponent has castled instead of playing the saved move, and the game goes on against the engine](docs/screenshot.png)

## Run it

You need Node.js 20.9 or newer; `.nvmrc` selects version 22.

```sh
git clone https://github.com/Lisalic/out-of-book.git
cd out-of-book
npm ci
npm run dev
```

Open <http://localhost:3000>. There is nothing to configure.

For a production build, run `npm run build` and then `npm start`. The build downloads two fonts from Google Fonts, so it needs an internet connection.

To try it quickly, go to **Practise**, open **Openings**, pick one and press **Start session**.

## Features

- Build a repertoire by playing moves on the board, or import a PGN with variations. You can export it as PGN again.
- Start from one of 12 built-in openings, as White or Black.
- Drill your lines. After a move that is not in your book you can retry, see the answer, play it anyway or add it to the repertoire.
- Choose the engine's approximate strength (200 to 2000) and how often it leaves the book (never, 10%, 25% or 50%).
- See an engine evaluation in the editor and at the end of each line, or ask for the best move.
- See your recall and the next review date after each session.
- Leave a drill and resume it later.

## How it works

- A repertoire is a graph of positions, so lines that transpose into each other share the same position.
- Each position where you have to find a move has its own review schedule. If you had to be shown the answer it is due again after an hour; correct answers push it further out.
- The opponent only leaves the book after the last move you are being tested on in that line.
- The engine runs in a web worker in your browser. Its strength setting is an approximation: weaker settings search for less time and pick lesser moves more often.
- Repertoires, progress and the current drill are stored in the browser's IndexedDB. There are no accounts and no sync, so clearing the site's data deletes them.

The chess logic is in `src/lib/chess`, the screens are in `src/components`.

## Tests

```sh
npm run lint
npm run typecheck
npm test
npm run test:coverage
```

`test:coverage` also fails if coverage drops below the limits in `vitest.config.ts`. GitHub Actions runs lint, typecheck, coverage and build on pull requests and on `main`.

## Licences

This repository does not have a licence of its own yet. The main parts it uses have theirs, most of them also listed on the app's `/licenses` page:

| Part | Licence |
| --- | --- |
| [Lozza 11](public/engine/README.md), the chess engine | MIT |
| react-chessboard | MIT |
| chess.js | BSD-2-Clause |
| idb | ISC |
| Next.js, React, Tailwind CSS | MIT |
| Space Grotesk and Space Mono fonts | OFL |
| [Lichess standard sounds](public/sounds/lichess-standard/README.md) | Listed as non-free by Lichess; no permission to redistribute them has been verified |
