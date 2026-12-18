# Troubleshooting · SD13 · Modifying a Security Design After an Incident

Common problems when this design is built, with the usual cause and fix.

## Segmentation breaks file access for users.

- **Likely cause:** Required ports were not identified.
- **Fix:** Observe flows first, allow only what file services need.

## Admin tiering is bypassed.

- **Likely cause:** Admins log in to workstations with server credentials.
- **Fix:** Enforce logon restrictions per tier.

## Detection rule fires constantly.

- **Likely cause:** Threshold too low.
- **Fix:** Tune with a baseline and test with a simulation.

