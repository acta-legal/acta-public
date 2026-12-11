# Ingestion Status

_Auto-regenerated daily at 05:00 UTC. Last refresh: 2026-12-11 21:46:44Z._

## Corpus totals

| Source | Items | Details |
|---|---|---|
| Romanian legislation (acts) | 189,409 | clean: 153,890, partial: 461, failed: 1,842 |
| Romanian legislation (articles) | 1,190,088 | |
| ICCJ jurisprudence | 23,306 | |
| CCR jurisprudence | 21,344 | |

## Backfill — Romanian legislation

| Metric | Value |
|---|---|
| Pending (queue) | 0 |
| Ingested | 191,175 |
| Failed | 9 |
| Skipped (non-legislation content) | 2,606 |
| Last activity | 2026-12-11 16:05:33Z |
| 7-day avg items ingested/day | 1,098 |

## Rate policy

- **Ceiling:** 60 requests/minute per upstream
- **Pacing:** tokenBucketBurst3
- Policy details: [INGESTION_POLICY.md](./INGESTION_POLICY.md)

## Sources last success

| Source | Last successful request |
|---|---|
| `legislatie.just.ro` — legislation | 2026-12-11 16:05:33Z |

## Known issues

_Edit this section manually in the repo; it's preserved across auto-refreshes._
