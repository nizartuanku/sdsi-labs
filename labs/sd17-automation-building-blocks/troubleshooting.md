# Troubleshooting · SD17 · Automation Building Blocks: APIs, IaC, Scanning, Telemetry, SOAR

Common problems when this design is built, with the usual cause and fix.

## Manual changes overwritten by the pipeline.

- **Likely cause:** Drift between device and repository.
- **Fix:** Detect drift and import or revert.

## Pipeline blocked by scanner noise.

- **Likely cause:** Threshold too strict for unfixable findings.
- **Fix:** Use risk-based thresholds and documented exceptions.

## SOAR playbook fails silently.

- **Likely cause:** No error handling or alerting.
- **Fix:** Add error branches and alert on failure.

