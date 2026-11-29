# Token Radar

[![make.fun](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/rfixngyun-art/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/rfixngyun-art/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01)

A token launch radar: it ranks the pre-token protocols most worth watching — and
farming — by what their token could plausibly be worth, and turns each one into a
concrete 7-step farm plan. An entry for the
[make.fun token-radar-01 bounty](https://make.fun/bounty/token-radar-01).

## What it does

`main.ts` reads the sealed DefiLlama snapshot (758 protocols at or above $5M TVL),
scores every rankable pre-token protocol, and writes:

- `board.json` — the ranked board: 198 protocols (40 on the watchlist + 158 early),
  each with its implied value, the comps behind it, and a farm plan.
- `data.js` + `dashboard/` — a static, offline dashboard (no framework, no network)
  to browse, filter and sort the board.
- `dossier.json` — the board and dashboard bundled for the grader.

Top of the board: Steakhouse Financial ($1.67B implied), Sentora Curator ($1.60B),
Gauntlet ($992M), Polymarket International ($318M), Nonce ($230M).

## How the ranking works (model radar-2)

```
implied = TVL × category_multiple × growth_mult × maturity_mult
```

- **category_multiple** — the median market-cap/TVL of live tokens in the
  protocol's category, shrunk toward the global median (0.2138×) with a 4-protocol
  prior, clamped to 0.05–1.00. Categories with no live comps use the global median.
- **growth_mult** — `1 + clamp(change_7d, −60, 120) / 100 × 0.5`, from the
  protocol's 7-day TVL change.
- **maturity_mult** — `0.6 + min(age_days, 1095) / 1095 × 0.4` (unknown age = 365 days).

Rankable means pre-token and not a wrapped, staked or bridged product of a token
that already trades — the same rule as the watchlist, so WBTC, staked ETH products
and bridges never top the board. The board's implied value is this entry's own
claim, never make.fun's; the snapshot records no token, it does not prove there is
none.

Farm plans are 7 steps each, with a category-specific primary and secondary action,
capital sized by TVL ($50 / $100 / $150 / $250) and a 30 / 45 / 60-day hold by age.

## Run it

Node 22, standard library only — no dependencies to install.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

Then open `out/dashboard/index.html` in a browser. The dashboard works fully
offline: board, protocol detail (`#p=`), category and chain filters, search,
sorting, and a live-token tab.

## Verify

```sh
node dev/verify.mjs out <snapshot.json>
```

All 7 gate rows pass (dashboard files, board file, sorted by value, coverage, farm
steps, screenshots, dossier matches). Two runs into separate directories are
byte-identical, and the dashboard recomputes every implied value and farm plan
exactly as the model does. The dossier is 508,376 bytes (limit 1.5 MiB).

## Screenshots

Real screenshots of the dashboard in headless Chromium (1280×900):

- `screenshots/1-board.jpg` — the ranked board
- `screenshots/2-detail.jpg` — a protocol's detail view
- `screenshots/3-filtered.jpg` — the board filtered by category

## Data

All protocol data comes from the sealed snapshot supplied with the bounty
(DefiLlama `https://api.llama.fi/protocols`, fetched once when the competition's
input was built). The snapshot is read-only and never updated; the ranking, farm
plans and implied values are derived from it by this entry alone.

## License

MIT — see `LICENSE`.
