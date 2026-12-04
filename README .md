# token-launch-radar
[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/lebahclipper/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/lebahclipper/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A static dashboard that ranks every DefiLlama-tracked protocol with no token on
record by what its launch could be worth — the whole strict pre-token universe,
not just the 40-protocol watchlist. 198 rows on the board (all 40 watchlist
protocols plus 158 more pre-token protocols below the $50M floor), each with an
implied value and a 6-step farm plan. Top 5 by implied value: Steakhouse
Financial $589.6M, Sentora Curator $560.7M, Gauntlet $353.8M, Veda $334.6M,
USDD $223.2M.

## Run it

Requires Node.js 22.18 or later.

```bash
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input kit/snapshot.json
```

Entered on [make.fun](https://make.fun/bounty/token-radar-01) — competition `token-radar-01`.

---

# Token Radar — make.fun bounty entry (token-radar-01)

**Bounty:** “Build the best token launch radar”, make.fun, $1,325 USDC.
**Deadline:** Mon 14 Dec 2026, 10:00 UTC (18:00 WITA). **Status: built locally, NOT submitted.**

## What this is

A static dashboard that ranks every DefiLlama-tracked protocol with no token on
record by what its launch could be worth — the whole strict pre-token universe,
not just the 40-protocol watchlist.

- **198 rows** on the board: all 40 watchlist protocols plus 158 more pre-token
  protocols below the $50M floor. 24 live-token protocols are set aside on a
  separate tab (their market cap is a fact, not a model).
- **Top 5 by implied value:** Steakhouse Financial $589.6M, Sentora Curator
  $560.7M, Gauntlet $353.8M, Veda $334.6M, USDD $223.2M.
- Every row carries an implied value and a 6-step farm plan with cost and time.
- The dashboard has a detail view for every protocol (model breakdown, farm
  plan, “why it ranks here”), search, category/chain filters, watchlist-only
  toggle, sortable columns, Pre-token / Live-token tabs, and hash deep links
  (`#p=<slug>`, `#q`, `#category`, `#chain`, `#tab`).

## Data source

The sealed snapshot shipped with the official make.fun kit, copied here as
`kit/snapshot.json`: DefiLlama `https://api.llama.fi/protocols`, fetched
2026-11-14T01:18:33.201Z; 758 protocols, floor $50,000,000, watchlist 40.
Nothing else is fetched — the program reads only that file, and the dashboard
renders with no network requests (verified: only `file://` requests).

## The model (radar-2, `lib/model.ts`)

```
implied = round( tvl_usd × 0.28
  × (1 + clamp(change_7d, -60, 120) / 100 × 0.60)
  × (0.55 + min(age_days, 1460) / 1460 × 0.45)
  × (1 + 0.02 × min(chains - 1, 4)) )
```

- Rankable = records no token (`gecko_id` and `symbol` both null) AND not a
  wrapped/staked/bridged product: category not Bridge / Canonical Bridge /
  Liquid Staking / Liquid Restaking / Restaked BTC / CEX, name not versioned,
  no whole word `wrapped`/`staked`/`staking`, no exchange prefix. This is the
  watchlist's own exclusion rule, applied to every protocol. No protocol name
  is special-cased.
- Age is time since first listing (unknown age = 365 days). “Records no token”
  is not proof a token does not exist — the dashboard says so, and the implied
  value is an estimate, not a price.
- Farm plans are derived per protocol, not generic: gas by first chain
  (Ethereum ~$8/tx, Solana <$0.10/tx, L2s ~$0.50/tx, other ~$3/tx), capital
  by TVL tier ($250 / $150 / $100 / $50), hold by age (60 / 45 / 30 days),
  category-specific core and second actions, a claim-safety step and a farm-log
  step. The dashboard recomputes both the implied value and the farm plan
  from the same figures, and they were verified to match `board.json` exactly.

## Files

| File | What it is |
| --- | --- |
| `main.ts` | Entry point. Reads the snapshot, builds the board, writes `board.json`, `data.js`, copies `dashboard/` and `screenshots/`, writes `dossier.json`. Run: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input kit/snapshot.json` |
| `lib/model.ts` | radar-2 model, farm plans, board validation, `data.js` writer |
| `dashboard/index.html`, `dashboard/app.css`, `dashboard/app.js` | Static page, 37,841 bytes total (under the 64 KB dossier cap), no `http://`/`https://` in any attribute, CSS or JS import |
| `screenshots/1-board.png`, `2-detail.png`, `3-filtered.png` | Board, detail view (Steakhouse Financial), filtered view (Lending, 16 rows). 1440×900, 150–220 KB each |
| `vendor/makefun-board.ts` | Vendored unchanged from the official kit; builds `dossier.json` |
| `kit/` | `snapshot.json`, `snapshot-README.md`, `RULES.txt` from the kit |
| `LICENSE` | MIT, from the kit starter |
| `out/` | Local build output (regenerated by `main.ts`; not the submission itself) |

## How it was verified

- `node main.ts` run twice: byte-identical output (deterministic, as the
  grader requires). Node v24.22.1 on this machine (needs 22.18+).
- `board.json`: 198 rows, ranks exactly 1–198, implied values non-increasing,
  all 40 watchlist slugs covered, 6 farm steps per row, each 116–244 chars
  (gate: 3–12 steps, 20–600 chars), 343,147 bytes (≤ 8 MiB).
- `dossier.json`: 751,369 bytes (≤ 1.5 MiB), rebuilt with `buildDossier` and
  compared byte-for-byte — identical.
- Dashboard opened from local files in headless Chromium (1440×900) and
  screenshotted in all three views; the detail view's farm plan and implied
  value were checked against `board.json` for two protocols and match exactly;
  rendering makes only `file://` requests.
- Two wording bugs were found by reading the screenshots and fixed: the
  top-3 “why it ranks here” line no longer claims positive momentum for a
  protocol with negative 7-day growth, and the farm-plan cost line now has
  its space after the action sentence.

## Submission status

- Repo: https://github.com/lebahclipper/token-launch-radar (public, files uploaded 2026-12-04)
- make.fun account: connected with the owner's Phantom Solana wallet
- Entry: built and verified locally, **not yet submitted** — submission via the make.fun CLI before Mon 14 Dec 2026, 10:00 UTC (18:00 WITA).
