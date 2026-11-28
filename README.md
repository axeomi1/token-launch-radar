# Token Radar — radar-2

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/axeomi1/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/axeomi1/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Entry for make.fun bounty **Build the best token launch radar**
(`token-radar-01`, $1,325 total, 1st $1,000, ends 2026-12-14 10:00 UTC).
See the bounty on [make.fun](https://make.fun/bounty/token-radar-01).

## What it is

A dashboard that ranks protocols whose token does not exist yet, by the
implied value a token would have if the protocol stayed as it is, and shows
a reader how to farm each one.

## Data — no invented numbers

Every figure comes from the kit's sealed snapshot,
`token-radar-01-kit/input/snapshot.json` (DefiLlama
`https://api.llama.fi/protocols`, fetched 2026-11-14T01:18:33Z, 758
protocols, watchlist floor $50,000,000). The program reads that file and
nothing else. "No token" means the record carries no token (no market cap,
no CoinGecko id, no symbol) — never that the protocol has none.

## Model (radar-2)

One function scores every protocol; no name is special-cased.

```
implied = round( tvl_usd x 0.25 x growth x maturity x chains )
growth   = 1 + clamp(change_7d, -60, 120) / 100 x 0.6 up, 0.9 down
maturity = 0.5 + min(age_days, 1825) / 1825 x 0.5
chains   = 1 + min(chains - 1, 4) x 0.03
```

- **TVL** is the size of the protocol. **Seven-day growth** is momentum,
  and a fall cuts harder than a rise lifts (0.9 down vs 0.6 up).
- **Age** is days since first listed: how long it has run with no token.
  Unknown age uses 365 days.
- **Chains** adds 3% per extra chain, up to 12%: a launch reaches more
  users where the protocol already is.
- Wrapped, staked, bridged and exchange products are left out, using the
  watchlist rule itself: they are a token that already trades, in another
  form. Live-token protocols are set aside with their market caps shown.

## Board

178 rows: the 40-protocol watchlist, plus all 138 other pre-token
protocols below the floor that the watchlist rule would keep. Every row
carries a 6-step farm plan derived from its category, chains, TVL and age,
each step with a cost and a time.

Top of the board (snapshot 2026-11-14): 1 Steakhouse Financial
($490.4M implied), 2 Gauntlet ($296.3M), 3 Veda ($272.7M).

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../token-radar-01-kit/input/snapshot.json
```

Writes `out/board.json`, `out/data.js`, `out/dashboard/`,
`out/screenshots/` and `out/dossier.json`. Node 22.18+ required
(built and checked on Node v24.22.1).

## Check it

```sh
node <kit>/cli/makefun.mjs check --kit <kit> --repo . --worktree --transcripts transcripts.tar.gz
```

Local gate verification (2026-11-28): board 178 rows, watchlist 40/40,
ranks 1–178, implied value non-increasing, farm steps 3–12 per row at
20–600 characters, 3 screenshots within caps, dossier rebuilds
byte-for-byte, two runs byte-identical. Kit check passes everything
except `transcripts_present`, which needs the transcript bundle made at
submission time.

## Files

- `main.ts` — reads the snapshot, writes board/data/dashboard/dossier.
- `lib/model.ts` — the radar-2 model, farm plans, board validation.
- `vendor/makefun-board.ts` — make.fun's dossier library, from the kit.
- `dashboard/` — the static page (index.html, app.css, app.js), no network.
- `screenshots/` — 1-board, 2-detail (Steakhouse Financial), 3-filtered
  (Risk Curators).
