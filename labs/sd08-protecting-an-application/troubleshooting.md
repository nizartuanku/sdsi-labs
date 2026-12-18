# Troubleshooting · SD08 · Protecting an Application: Decryption, SSL Offload, DLP, Endpoint

Common problems when this design is built, with the usual cause and fix.

## A mobile app stops working after inline decryption.

- **Likely cause:** The app pins its certificate.
- **Fix:** Add the app's domains to the do-not-decrypt list.

## DLP never triggers on uploads.

- **Likely cause:** DLP inspects traffic before the decryption point.
- **Fix:** Move inspection after decryption or use API or endpoint DLP.

## Server CPU spikes after removing offload.

- **Likely cause:** TLS handshakes moved back to servers.
- **Fix:** Restore offload at the load balancer and re-encrypt if needed.

