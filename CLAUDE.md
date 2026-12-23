# Market Lab: notes for Claude

Stock, index and crypto charts with forecast ranges that were tested on the past. Live: https://novaimario.github.io/market-lab/

## Commands
| Do | Command |
|---|---|
| test | `node --test` |
| fetch prices, about 2 minutes | `node scripts/update.mjs` |
| one ticker | `node scripts/update.mjs AAPL` |
| run it locally | `python -m http.server 8000` |

## Where to start reading
- `README.md`, "Models" and "How it works".

## Going live
Push to `main`: GitHub Actions runs the tests, then publishes the site to GitHub Pages. Every evening it also updates the data and commits it.

## Watch out
- Plain ES modules with no build step and no dependencies. They don't load from `file://`: use a local server, and
  reload without the cache (Ctrl+Shift+R) after an edit.
- **A bot commits to `main` every day: `git pull` before you start and before you push.**
- Test only on data from before the forecast (walk-forward). Keep the honest results, also when a model doesn't beat the simple one.
- Not financial advice: keep the disclaimer.
- Keep the numbers in `README.md` true: measure again when you change what they describe.
- Never commit keys, passwords or `.env` files.
