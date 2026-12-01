# Ingestion Status

_Auto-regenerated daily at 05:00 UTC. Last refresh: 2026-12-01 23:34:33Z._

## Corpus totals

| Source | Items | Details |
|---|---|---|
| Romanian legislation (acts) | 186,543 | clean: 151,639, partial: 463, failed: 1,324 |
| Romanian legislation (articles) | 1,131,153 | |
| ICCJ jurisprudence | 23,306 | |
| CCR jurisprudence | 16,507 | |

## Backfill — Romanian legislation

| Metric | Value |
|---|---|
| Pending (queue) | 3 |
| Ingested | 188,740 |
| Failed | 9 |
| Skipped (non-legislation content) | 2,639 |
| Last activity | 2026-12-01 05:40:52Z |
| 7-day avg items ingested/day | 23 |

## Rate policy

- **Ceiling:** 60 requests/minute per upstream
- **Pacing:** tokenBucketBurst3
- Policy details: [INGESTION_POLICY.md](./INGESTION_POLICY.md)

## Sources last success

| Source | Last successful request |
|---|---|
| `legislatie.just.ro` — legislation | 2026-12-01 05:40:52Z |

## Known issues

_Edit this section manually in the repo; it's preserved across auto-refreshes._
