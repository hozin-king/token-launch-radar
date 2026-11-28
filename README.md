# Token Launch Radar

[![make.fun](https://img.shields.io/badge/make.fun-token--radar--01-blue)](https://make.fun/competitions/token-radar-01)

A token launch radar: it reads a sealed snapshot of every protocol DefiLlama tracks, finds the
protocols that record no token and are not a wrapped or staked product of one that already trades,
and ranks them by what their launch would be worth — then hands you a dashboard with the board, a
detail view for every protocol, and the steps to farm it.

Built for the [make.fun](https://make.fun) competition **token-radar-01** — "Build the best token
launch radar" ($1,325, top 10).

## What it does

- `main.ts` (Node 22, standard library only) reads the sealed snapshot from `/input/snapshot.json`,
  scores every pre-token protocol with the model in `lib/model.ts`, and writes:
  - `/output/board.json` — the ranked board (226 rows: the whole 40-protocol watchlist plus 186
    pre-token protocols below the watchlist floor, each with an implied value and a farm plan)
  - `/output/data.js` — the same board for the dashboard
  - `/output/dashboard/` — a static page that renders with no network
  - `/output/screenshots/` — three screenshots of the dashboard
  - `/output/dossier.json` — built with `buildDossier` from `vendor/makefun-board.ts`
- `dashboard/` — the page: sortable board, search, category and chain filters, a watchlist-only
  toggle, a top-5 spotlight, a category TVL breakdown, a live-token view, a per-protocol detail
  dialog with the model's own arithmetic and a six-step farm plan.

## The model (radar-2)

Implied value follows only from the snapshot's own figures, priced off the market the snapshot
itself records:

```
implied = round( tvl_usd x category_multiple
                 x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
                 x (0.6 + min(age_days, 1095) / 1095 x 0.4)
                 x (1 + 0.02 x min(chains, 5)) )
```

- **category_multiple** — the median market-cap-to-TVL ratio of the snapshot's own live-token
  protocols in that category, shrunk toward the global median when a category has few live
  comparables, clamped to [0.05, 1.0]. A lending protocol is priced like live lending protocols,
  not like a DEX. A category with no live protocol falls back to the global median.
- **growth** — the protocol's seven-day TVL change, clamped, so a shrinking protocol is worth less
  than a growing one at the same size.
- **maturity** — how long the protocol has run with no token (time since first listed, 365 days when
  unlisted), so a protocol that has held billions for years without a token scores above a new one.
- **chains** — a small bonus for protocols live on several chains.

No protocol name is special-cased: one function scores every row. The dashboard recomputes each
row from the same figures and checks the number `board.json` carries.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input /path/to/snapshot.json
```

Then open `out/dashboard/index.html` (it reads `out/data.js`, no server or network needed).

## Snapshot

The snapshot is DefiLlama's public protocol index, fetched once by the competition house
(`as_of` 2026-11-14, 758 protocols at or above $5M TVL, watchlist floor $50M). It is not in this
repository: the grader mounts its own sealed copy at `/input/snapshot.json`.

## License

MIT — see [LICENSE](LICENSE).
