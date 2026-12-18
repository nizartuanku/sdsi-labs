# Troubleshooting · SD11 · How the SOC Uses Incident Handling and Response Tools

Common problems when this design is built, with the usual cause and fix.

## Alerts reach the SIEM but nobody acts at night.

- **Likely cause:** No on-call or automated containment.
- **Fix:** Add on-call rotation and automate first containment steps.

## Investigations stall for missing identity data.

- **Likely cause:** Identity provider logs are not ingested.
- **Fix:** Ingest identity logs and link users to hosts.

## Same incident repeats a month later.

- **Likely cause:** Post-incident actions were not tracked.
- **Fix:** Track lessons-learned actions to closure.

