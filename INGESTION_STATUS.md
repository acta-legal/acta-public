# Ingestion Status

_Auto-regenerated daily at 05:00 UTC. Last refresh: 2026-12-21 12:45:25Z._

## Corpus totals

| Source | Items | Details |
|---|---|---|
| Romanian legislation (acts) | 189,615 | clean: 152,496, partial: 407, failed: 803 |
| Romanian legislation (articles) | 1,240,451 | |
| ICCJ jurisprudence | 23,366 | |
| CCR jurisprudence | 21,344 | |

## Backfill — Romanian legislation

| Metric | Value |
|---|---|
| Pending (queue) | 239 |
| Ingested | 191,007 |
| Failed | 9 |
| Skipped (non-legislation content) | 2,605 |
| Last activity | 2026-12-21 12:44:15Z |
| 7-day avg items ingested/day | 312 |

## Rate policy

- **Ceiling:** 60 requests/minute per upstream
- **Pacing:** tokenBucketBurst3
- Policy details: [INGESTION_POLICY.md](./INGESTION_POLICY.md)

## Sources last success

| Source | Last successful request |
|---|---|
| `legislatie.just.ro` — legislation | 2026-12-21 12:44:15Z |

## Known issues

_Edit this section manually in the repo; it's preserved across auto-refreshes._
