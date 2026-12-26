# Chess Openings Trainer

Practice chess openings by playing them. Runs in the browser, no account, no server.

- 160 openings, basic lines plus intermediate and advanced courses
- Explanation for every move, common opponent mistakes and how to punish them
- Spaced repetition
- Stockfish takes over after the book if you want to play on
- Progress stays in your browser, export and import it in Settings

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000

## Data

Move frequencies and win rates: Lichess opening explorer. Evaluations: Stockfish.

## License

GPL-3.0, see [LICENSE](LICENSE).

Included in `vendor/`:

- [Stockfish.js](https://github.com/nmrugg/stockfish.js) 10.0.2, GPL-3.0
- [Chessground](https://github.com/lichess-org/chessground) 9.2.1, GPL-3.0-or-later
- [chess.js](https://github.com/jhlywa/chess.js) 1.4.0, BSD-2-Clause
- [Archivo](https://github.com/Omnibus-Type/Archivo) and [Inter](https://github.com/rsms/inter) fonts, OFL-1.1
