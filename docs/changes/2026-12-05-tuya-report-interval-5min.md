---
created_at: 2026-12-05T22:08:39.620183922Z
updated_at: 2026-12-05T22:08:39.620183922Z
tags:
    - change
    - firmware
    - tuya
    - telemetry
---
# Telemetry report interval to Tuya: 30 s -> 5 min (release 0.4.3)

Date: 2026-12-05. Status: committed (52962e3 fix, 25b3115 chore(release): 0.4.3), release firmware built (dist/microesp_0.4.3); flashing pending (needs sudo on lenovop3). Option chosen by José: 5 min periodic + early report on >= 25 points, at most once a minute. Requested via Pips coordinator on José's behalf because Tuya flagged too much data per day.

## Finding
- The cloud reporting policy lives only in the firmware DP table `k_dps` in `firmware/src/core/dp_model.c` (fields threshold / min_interval_ms / periodic_ms, decided by `due()`). Not configurable at runtime; agent `telemetry_interval` only affects the local CDC link.
- Old policy: cpu/mem/disk report on change >= 20 tenths after 5 s, any change after 30 s; pc_uptime every 60 s. CPU noise makes cpu_usage report roughly every 5-10 s.

## Change
- `dp_model.c`: new macros TELE_PERIOD_MS=300000, TELE_EARLY_DELTA=250, TELE_EARLY_MIN_MS=60000, UPTIME_PERIOD_MS=300000 used for DP 105/106/107/110. Event DPs unchanged; every DP still force-reported on each MQTT (re)connection.
- `firmware/test/host/test_dp_model.c`: `test_telemetry_threshold_and_periodic` updated.
- `firmware/schema/dp.json` report_policy, `firmware/README.md` (DP policy), `docs/analysis/00-architecture-analysis.md` (reporting policy) updated.

## Verification
- Host tests: 95 tests, 0 failures (deps fetched with scripts/ci/fetch-host-test-deps.sh into a scratch dir).
- Panel `npm test`: pass.

## Estimate
Before: ~3k-17k MQTT publishes/day (up to ~24k DP values) with the PC on 24 h. After: ~288-600 publishes/day, worst case ~1.7k if CPU swings >= 25 points constantly.

Related: [[00-architecture-analysis]], [[firmware-dp-model]].
