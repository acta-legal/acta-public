# Ingestion Status

_Auto-regenerated daily at 05:00 UTC. Last refresh: 2026-12-19 10:30:49Z._

## Corpus totals

| Source | Items | Details |
|---|---|---|
| Romanian legislation (acts) | 189,592 | clean: 152,479, partial: 407, failed: 818 |
| Romanian legislation (articles) | 1,224,212 | |
| ICCJ jurisprudence | 23,361 | |
| CCR jurisprudence | 21,344 | |

## Backfill — Romanian legislation

| Metric | Value |
|---|---|
| Pending (queue) | 0 |
| Ingested | 191,245 |
| Failed | 9 |
| Skipped (non-legislation content) | 2,605 |
| Last activity | 2026-12-18 18:51:45Z |
| 7-day avg items ingested/day | 1,035 |

## Rate policy

- **Ceiling:** 60 requests/minute per upstream
- **Pacing:** tokenBucketBurst3
- Policy details: [INGESTION_POLICY.md](./INGESTION_POLICY.md)

## Sources last success

| Source | Last successful request |
|---|---|
| `legislatie.just.ro` — legislation | 2026-12-18 18:51:45Z |

## Known issues

_Edit this section manually in the repo; it's preserved across auto-refreshes._
