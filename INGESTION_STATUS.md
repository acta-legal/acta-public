# Ingestion Status

_Auto-regenerated daily at 05:00 UTC. Last refresh: 2026-12-20 10:39:22Z._

## Corpus totals

| Source | Items | Details |
|---|---|---|
| Romanian legislation (acts) | 189,592 | clean: 152,481, partial: 406, failed: 816 |
| Romanian legislation (articles) | 1,240,169 | |
| ICCJ jurisprudence | 23,361 | |
| CCR jurisprudence | 21,344 | |

## Backfill — Romanian legislation

| Metric | Value |
|---|---|
| Pending (queue) | 0 |
| Ingested | 191,245 |
| Failed | 9 |
| Skipped (non-legislation content) | 2,605 |
| Last activity | 2026-12-20 10:34:43Z |
| 7-day avg items ingested/day | 649 |

## Rate policy

- **Ceiling:** 60 requests/minute per upstream
- **Pacing:** tokenBucketBurst3
- Policy details: [INGESTION_POLICY.md](./INGESTION_POLICY.md)

## Sources last success

| Source | Last successful request |
|---|---|
| `legislatie.just.ro` — legislation | 2026-12-20 10:34:43Z |

## Known issues

_Edit this section manually in the repo; it's preserved across auto-refreshes._
