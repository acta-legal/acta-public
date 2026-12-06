# Ingestion Status

_Auto-regenerated daily at 05:00 UTC. Last refresh: 2026-12-06 14:14:17Z._

## Corpus totals

| Source | Items | Details |
|---|---|---|
| Romanian legislation (acts) | 186,608 | clean: 151,689, partial: 460, failed: 1,324 |
| Romanian legislation (articles) | 1,133,018 | |
| ICCJ jurisprudence | 23,306 | |
| CCR jurisprudence | 21,344 | |

## Backfill — Romanian legislation

| Metric | Value |
|---|---|
| Pending (queue) | 216 |
| Ingested | 188,589 |
| Failed | 9 |
| Skipped (non-legislation content) | 2,639 |
| Last activity | 2026-12-06 14:14:14Z |
| 7-day avg items ingested/day | 274 |

## Rate policy

- **Ceiling:** 60 requests/minute per upstream
- **Pacing:** tokenBucketBurst3
- Policy details: [INGESTION_POLICY.md](./INGESTION_POLICY.md)

## Sources last success

| Source | Last successful request |
|---|---|
| `legislatie.just.ro` — legislation | 2026-12-06 14:14:14Z |

## Known issues

_Edit this section manually in the repo; it's preserved across auto-refreshes._
