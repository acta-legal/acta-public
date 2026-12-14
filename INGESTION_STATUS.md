# Ingestion Status

_Auto-regenerated daily at 05:00 UTC. Last refresh: 2026-12-14 22:06:12Z._

## Corpus totals

| Source | Items | Details |
|---|---|---|
| Romanian legislation (acts) | 189,442 | clean: 152,395, partial: 407, failed: 825 |
| Romanian legislation (articles) | 1,221,722 | |
| ICCJ jurisprudence | 23,361 | |
| CCR jurisprudence | 21,344 | |

## Backfill — Romanian legislation

| Metric | Value |
|---|---|
| Pending (queue) | 0 |
| Ingested | 191,204 |
| Failed | 9 |
| Skipped (non-legislation content) | 2,606 |
| Last activity | 2026-12-14 20:46:24Z |
| 7-day avg items ingested/day | 1,176 |

## Rate policy

- **Ceiling:** 60 requests/minute per upstream
- **Pacing:** tokenBucketBurst3
- Policy details: [INGESTION_POLICY.md](./INGESTION_POLICY.md)

## Sources last success

| Source | Last successful request |
|---|---|
| `legislatie.just.ro` — legislation | 2026-12-14 20:46:24Z |

## Known issues

_Edit this section manually in the repo; it's preserved across auto-refreshes._
