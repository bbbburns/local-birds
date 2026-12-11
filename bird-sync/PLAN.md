# bird-sync: fetch-health signal (parked, low priority)

Parked 2026-12-11. Things work; pick this up when convenient.

## Problem

Around 2026-12-08 Anubis added the `css-load` check and every Macaulay fetch
failed for about 2 days with no alert (fixed in PR #28). bird-sync kept
calling `/admin/thumbnails/pending`, so `sync_ok` stayed true. The only
other signal, `species_missing_thumbnails` (HA alert: above 5 for 24 h),
moves only when someone reports a new species, and some days nobody
reports anything. We need a positive signal from every cycle, not one
that waits on new birds.

## Plan (one PR)

1. **Canary fetch every cycle.** bird-sync fetches one known species
   (`norcar`, Northern Cardinal, always has photos) each hour, even when
   nothing is pending. This tests the full Anubis + Macaulay path. Costs one
   request per hour; the reused cookie usually skips the proof-of-work.
2. **Report the result.** At the end of each cycle bird-sync POSTs
   `{canary_ok, attempted, failed, last_error}` to a new
   `POST /admin/thumbnails/report` (same `THUMBNAIL_PUSH_SECRET` bearer).
   Migration `0005` adds `last_fetch_ok_at` and `last_fetch_error` to
   `sync_status`.
3. **Use it in the existing health check.** `sync_ok` = checked in recently
   **and** a fetch succeeded within 150 min (`SYNC_STALE_MINUTES`). Add
   `sync_last_error` to `/health/pipeline`. The existing
   `binary_sensor.birds_sync_problem` and the "bird-sync not checking in"
   automation then fire with no HA logic change; only reword that alert's
   message (`docs/homeassistant/automations-birds.yaml`) to include the
   error. Expected alert time: about 2.5 h after a break, not days.

## Order

- Apply `0005` with `--remote` from the PR branch before merging (see the
  migration-order rule in the root `CLAUDE.md`). Keep it additive.
- Merge (Worker auto-deploys), then redeploy bird-sync on brian with
  `just start-prod` so it starts sending reports.
- Update `test/setup.ts` DDL and `test/health.test.ts`.

## Rejected alternative

bird-sync posts straight to an HA webhook. Less code, but then HA is the
only place the status lives, and `/health/pipeline` still reports healthy
during a failure.
