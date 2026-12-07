# Ingestion Status

_Auto-regenerated daily at 05:00 UTC. Last refresh: 2026-12-07 16:44:51Z._

## Corpus totals

| Source | Items | Details |
|---|---|---|
| Romanian legislation (acts) | 188,828 | clean: 153,407, partial: 459, failed: 1,323 |
| Romanian legislation (articles) | 1,156,472 | |
| ICCJ jurisprudence | 23,306 | |
| CCR jurisprudence | 21,344 | |

## Backfill — Romanian legislation

| Metric | Value |
|---|---|
| Pending (queue) | 0 |
| Ingested | 191,027 |
| Failed | 9 |
| Skipped (non-legislation content) | 2,670 |
| Last activity | 2026-12-07 16:02:25Z |
| 7-day avg items ingested/day | 799 |

## Rate policy

- **Ceiling:** 60 requests/minute per upstream
- **Pacing:** tokenBucketBurst3
- Policy details: [INGESTION_POLICY.md](./INGESTION_POLICY.md)

## Sources last success

| Source | Last successful request |
|---|---|
| `legislatie.just.ro` — legislation | 2026-12-07 16:02:25Z |

## Known issues

_Edit this section manually in the repo; it's preserved across auto-refreshes._
