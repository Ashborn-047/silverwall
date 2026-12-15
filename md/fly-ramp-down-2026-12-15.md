# Fly.io Cloud Ramp-Down Log

- **Date:** 2026-12-15 (~11:05–11:15 IST)
- **Author:** Pushan Bhattacharyya (via Antigravity)
- **Status:** Cloud ingestor ramped down / local-first mode active

---

## Why It Was Done

The Fly.io account (`bhattacharyyapushan2@gmail.com`, org `pushan-bhattacharyya`) was incurring ongoing Pay-As-You-Go CPU, RAM, and volume storage charges:
- **Upcoming Dec 2026 invoice:** \$11.89 (recent 7-day burn: \$3.30 / ~\$0.47 per day)
- **Overdue invoices:** Oct 2026 (\$33.91) and Nov 2026 (\$25.65)
- **`silverwall-ingestor`** was the largest single cost driver (\$1.74 over the last 7 days) because it ran continuously on a `shared-cpu-1x@1024MB` machine in `sin` with `min_machines_running = 1` and `auto_stop_machines = false`.

To stop all recurring CPU, RAM, and storage charges, the Fly.io ingestor was scaled down to zero.

---

## What Was Done

### 1. Fly.io Cloud Changes
| App / Resource | Action Taken | Final State |
| :--- | :--- | :--- |
| **`silverwall-ingestor`** (`84964dc2e49d18`, `shared-cpu-1x@1024MB` in `sin`) | Stopped machine, then scaled to 0 via `flyctl scale count 0 -a silverwall-ingestor --yes` | **0 machines** (cannot auto-start; \$0 CPU/RAM/storage) |

### 2. Local Repository & GitHub Actions Updates
Updated `ingestor/fly.toml` so future deploys do not stay running 24/7:
- Set `auto_stop_machines = true`
- Set `auto_start_machines = false`
- Set `min_machines_running = 0`

Disabled scheduled Fly.io ingestor health/restart cron in GitHub Actions (switched to manual `workflow_dispatch` only):
- `.github/workflows/ingestor-sentinel.yml`

---

## Local Development Status

Local development is **unaffected**:
- `ingestor/.env` already points `APEX_WEBHOOK_URL` to `http://localhost:3000/api/webhooks/silverwall`.
- Run the ingestor locally when needed instead of keeping a 24/7 Fly.io machine active.
