# Ingestion Status

_Auto-regenerated daily at 05:00 UTC. Last refresh: 2026-12-10 20:39:51Z._

## Corpus totals

| Source | Items | Details |
|---|---|---|
| Romanian legislation (acts) | 189,368 | clean: 153,853, partial: 461, failed: 1,843 |
| Romanian legislation (articles) | 1,189,908 | |
| ICCJ jurisprudence | 23,306 | |
| CCR jurisprudence | 21,344 | |

## Backfill — Romanian legislation

| Metric | Value |
|---|---|
| Pending (queue) | 0 |
| Ingested | 191,143 |
| Failed | 9 |
| Skipped (non-legislation content) | 2,606 |
| Last activity | 2026-12-10 15:46:23Z |
| 7-day avg items ingested/day | 1,100 |

## Rate policy

- **Ceiling:** 60 requests/minute per upstream
- **Pacing:** tokenBucketBurst3
- Policy details: [INGESTION_POLICY.md](./INGESTION_POLICY.md)

## Sources last success

| Source | Last successful request |
|---|---|
| `legislatie.just.ro` — legislation | 2026-12-10 15:46:23Z |

## Known issues

_Edit this section manually in the repo; it's preserved across auto-refreshes._
