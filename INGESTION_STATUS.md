# Ingestion Status

_Auto-regenerated daily at 05:00 UTC. Last refresh: 2026-12-03 04:42:38Z._

## Corpus totals

| Source | Items | Details |
|---|---|---|
| Romanian legislation (acts) | 186,557 | clean: 151,648, partial: 463, failed: 1,324 |
| Romanian legislation (articles) | 1,131,250 | |
| ICCJ jurisprudence | 23,306 | |
| CCR jurisprudence | 16,600 | |

## Backfill — Romanian legislation

| Metric | Value |
|---|---|
| Pending (queue) | 3 |
| Ingested | 188,754 |
| Failed | 9 |
| Skipped (non-legislation content) | 2,639 |
| Last activity | 2026-12-02 15:53:47Z |
| 7-day avg items ingested/day | 24 |

## Rate policy

- **Ceiling:** 60 requests/minute per upstream
- **Pacing:** tokenBucketBurst3
- Policy details: [INGESTION_POLICY.md](./INGESTION_POLICY.md)

## Sources last success

| Source | Last successful request |
|---|---|
| `legislatie.just.ro` — legislation | 2026-12-02 15:53:47Z |

## Known issues

_Edit this section manually in the repo; it's preserved across auto-refreshes._
