# Troubleshooting · SD02 · Identity: MFA, Passwordless, Continuous Trust, Identity Intelligence

Common problems when this design is built, with the usual cause and fix.

## Users approve push prompts they did not start.

- **Likely cause:** MFA fatigue: unlimited pushes without number matching.
- **Fix:** Enable number matching, rate-limit pushes and alert on repeated denials.

## Passwordless works on laptops but fails on shared kiosks.

- **Likely cause:** Platform authenticators are tied to one device; kiosks have no enrolled user.
- **Fix:** Use roaming security keys for shared devices or keep kiosks on a limited app set.

## Step-up prompts fire constantly for travelling staff.

- **Likely cause:** Location risk thresholds are too tight and ignore known travel.
- **Fix:** Tune signals, combine location with device trust, and review false positives weekly.

