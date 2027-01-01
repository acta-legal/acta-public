# Ingestion Status

_Auto-regenerated daily at 05:00 UTC. Last refresh: 2027-01-01 13:27:56Z._

## Corpus totals

| Source | Items | Details |
|---|---|---|
| Romanian legislation (acts) | 189,913 | clean: 152,638, partial: 407, failed: 803 |
| Romanian legislation (articles) | 1,243,624 | |
| ICCJ jurisprudence | 23,380 | |
| CCR jurisprudence | 21,472 | |

## Backfill — Romanian legislation

| Metric | Value |
|---|---|
| Pending (queue) | 0 |
| Ingested | 191,433 |
| Failed | 45 |
| Skipped (non-legislation content) | 2,605 |
| Last activity | 2026-12-26 05:31:33Z |
| 7-day avg items ingested/day | 8 |

## Rate policy

- **Ceiling:** 60 requests/minute per upstream
- **Pacing:** tokenBucketBurst3
- Policy details: [INGESTION_POLICY.md](./INGESTION_POLICY.md)

## Sources last success

| Source | Last successful request |
|---|---|
| `legislatie.just.ro` — legislation | 2026-12-26 05:31:33Z |

## Known issues

_Edit this section manually in the repo; it's preserved across auto-refreshes._
