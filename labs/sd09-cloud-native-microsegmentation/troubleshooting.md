# Troubleshooting · SD09 · Cloud-Native Segmentation: Microservices, Containers, Serverless

Common problems when this design is built, with the usual cause and fix.

## All pods lose name resolution after default deny.

- **Likely cause:** Egress to cluster DNS is not allowed.
- **Fix:** Add an egress rule to the DNS service on port 53.

## Policies apply but nothing is blocked.

- **Likely cause:** The CNI does not enforce network policy.
- **Fix:** Use a CNI that supports enforcement and confirm with a deny test.

## API cannot reach the database after a redeploy.

- **Likely cause:** New pods have different labels.
- **Fix:** Standardize labels in the deployment template and check selectors.

