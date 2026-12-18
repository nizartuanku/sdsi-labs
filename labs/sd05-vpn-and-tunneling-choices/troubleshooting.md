# Troubleshooting · SD05 · Choosing VPN and Tunneling: SD-WAN, IPsec, MPLS, GRE, DMVPN, Cloud Tunnels

Common problems when this design is built, with the usual cause and fix.

## Spoke-to-spoke voice goes through the hub.

- **Likely cause:** DMVPN Phase 1 or missing NHRP redirect and shortcut.
- **Fix:** Move to Phase 3 and verify shortcut entries form.

## Large packets fail over the tunnel while ping works.

- **Likely cause:** MTU and MSS not adjusted for tunnel overhead.
- **Fix:** Lower tunnel MTU and set TCP MSS adjustment.

## Cloud connection drops during provider maintenance.

- **Likely cause:** Only one of the two provider tunnels is configured.
- **Fix:** Configure both tunnels with dynamic routing and test failover.

