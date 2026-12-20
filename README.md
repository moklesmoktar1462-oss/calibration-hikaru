# Hikaru calibration bundle (400 games)

Reviews chess.com games with the same Stockfish 19 lite wasm and the same labelling code the site uses,
and compares our accuracy with chess.com's own accuracy for the same game.

No browser and no network: the engine wasm, the ECO book and the 400-game Hikaru calibration set are all here.

## Run locally

    node run.mjs --shard 0 --shards 20 --limit 3 --depth 18 --movetime 700 --out results-0.json

## Run in GitHub Actions

Workflow: `.github/workflows/calibrate.yml`, triggered by hand (Actions -> calibrate -> Run workflow).
It fans out one job per shard on separate runners, uploads each shard's JSON, then a merge job writes
`calibration-results.json` with the error per band.

Recommended: 20 shards, 0 limit, 20 games per shard. At the measured 0.25 s per ply the whole set is
about 13 hours on one core, so twenty runners land around 40 minutes. Each game costs roughly its ply
count times the per-position budget.

## Files

- `run.mjs` shard runner (`--shard`, `--shards`, `--set`, `--out`, `--limit`, `--depth`, `--movetime`)
- `merge.mjs` combines every `results-*.json` into one file with per-band errors
- `engine.mjs` Stockfish 19 lite in Node, same search interface as the site
- `review.bundle.mjs` the site's review and labelling code, bundled for Node
- `calibration-set.json` 400 Hikaru games with chess.com accuracy as truth: 273 blitz, 121 bullet, 5 rapid, 1 daily, sampled proportionally to his own mix and stratified by length; 189,879 plies in total
- `openings.json` the ECO catalogue the review uses as its book
- `stockfish-19-lite-single.js` / `.wasm` the engine

## Notes

- Results are tagged `book-v1`: book plies are labelled from the ECO catalogue and never searched.
- A shard rewrites its own JSON after every game, so a rerun of the same shard is safe and a crashed
  shard loses at most one game.
