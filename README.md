# token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/remukgank/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/remukgank/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar ranks the protocols that record no token yet by what their launch
would be worth — from a sealed DefiLlama snapshot (14 Nov 2026, 758 protocols),
each with a six-step farm plan. The board covers all 40 watchlist protocols and
adds 158 more pre-token protocols below the $50M floor, 198 rows in all.

## The model (radar-2)

```
implied = round( tvl_usd x 0.25
  x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
  x (0.6 + min(age_days, 1095) / 1095 x 0.4)
  x (1 + 0.04 x min(chains - 1, 5)) )
```

TVL is the size of the prize, seven-day growth is its direction, maturity is
how long the protocol has run with no token, and breadth is how many chains it
is deployed on. The radar score (0–100) is the same implied value stretched on
a log scale for display; rank is decided by implied value alone. No protocol
name is special-cased.

One fix over the starter matters: the board applies the watchlist's own
exclusion rule to every row, so wrapped, staked and bridged products (WBTC,
Binance staked ETH, USDT0, …) are left out entirely — they are not launches.
Live-token protocols are set aside in their own view with their market caps.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json|directory>
```

`main.ts` (Node 22, standard library only) reads the sealed snapshot and writes
`board.json`, `data.js`, `dashboard/`, `screenshots/` and `dossier.json` to the
output directory. Open `out/dashboard/index.html` (served, so it can load
`../data.js`) to use the board: search, category and chain filters, a
watchlist-only toggle, sortable columns, a detail page per protocol
(`#p=<slug>`), and the live-token view. No network anywhere.

Implied value is this entry's own estimate from the snapshot figures. It is
not a price, not a prediction that a token will be issued, and not financial
advice.

---

<sub>Entered on [make.fun](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
