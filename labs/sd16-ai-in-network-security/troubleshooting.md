# Troubleshooting · SD16 · The Role of AI in Securing Network Infrastructure

Common problems when this design is built, with the usual cause and fix.

## Analysts ignore AI alerts.

- **Likely cause:** Too many false positives.
- **Fix:** Tune baselines and show supporting evidence with each alert.

## AI isolates a production server.

- **Likely cause:** Destructive action automated without approval.
- **Fix:** Move the action behind human approval.

## Detection quality drops after a migration.

- **Likely cause:** Model baseline still reflects the old network.
- **Fix:** Retrain or reset baselines after major changes.

