# Ingestion Status

_Auto-regenerated daily at 05:00 UTC. Last refresh: 2026-12-12 20:29:42Z._

## Corpus totals

| Source | Items | Details |
|---|---|---|
| Romanian legislation (acts) | 189,417 | clean: 153,903, partial: 456, failed: 1,660 |
| Romanian legislation (articles) | 1,196,485 | |
| ICCJ jurisprudence | 23,306 | |
| CCR jurisprudence | 21,344 | |

## Backfill — Romanian legislation

| Metric | Value |
|---|---|
| Pending (queue) | 355 |
| Ingested | 190,826 |
| Failed | 9 |
| Skipped (non-legislation content) | 2,606 |
| Last activity | 2026-12-12 20:29:29Z |
| 7-day avg items ingested/day | 1,209 |

## Rate policy

- **Ceiling:** 60 requests/minute per upstream
- **Pacing:** tokenBucketBurst3
- Policy details: [INGESTION_POLICY.md](./INGESTION_POLICY.md)

## Sources last success

| Source | Last successful request |
|---|---|
| `legislatie.just.ro` — legislation | 2026-12-12 20:29:29Z |

## Known issues

_Edit this section manually in the repo; it's preserved across auto-refreshes._
