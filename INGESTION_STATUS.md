# Ingestion Status

_Auto-regenerated daily at 05:00 UTC. Last refresh: 2026-12-13 19:46:15Z._

## Corpus totals

| Source | Items | Details |
|---|---|---|
| Romanian legislation (acts) | 189,427 | clean: 153,547, partial: 412, failed: 1,289 |
| Romanian legislation (articles) | 1,219,211 | |
| ICCJ jurisprudence | 23,306 | |
| CCR jurisprudence | 21,344 | |

## Backfill — Romanian legislation

| Metric | Value |
|---|---|
| Pending (queue) | 733 |
| Ingested | 190,454 |
| Failed | 9 |
| Skipped (non-legislation content) | 2,606 |
| Last activity | 2026-12-13 19:45:56Z |
| 7-day avg items ingested/day | 1,261 |

## Rate policy

- **Ceiling:** 60 requests/minute per upstream
- **Pacing:** tokenBucketBurst3
- Policy details: [INGESTION_POLICY.md](./INGESTION_POLICY.md)

## Sources last success

| Source | Last successful request |
|---|---|
| `legislatie.just.ro` — legislation | 2026-12-13 19:45:56Z |

## Known issues

_Edit this section manually in the repo; it's preserved across auto-refreshes._
