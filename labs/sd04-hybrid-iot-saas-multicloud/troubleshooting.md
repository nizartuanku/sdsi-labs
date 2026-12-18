# Troubleshooting · SD04 · Modifying the Architecture: Hybrid Workers, IoT, SaaS, Multi-Cloud

Common problems when this design is built, with the usual cause and fix.

## Remote users report slow SaaS after the change.

- **Likely cause:** Traffic still hairpins through HQ because split tunneling was not updated.
- **Fix:** Send SaaS traffic directly to the SSE edge and keep only private app traffic in the tunnel.

## New sensors land in the default VLAN.

- **Likely cause:** Profiling policy has no rule for the new device type.
- **Fix:** Add the profile, quarantine unknown devices by default, and review unknowns weekly.

## Cloud rules differ between providers.

- **Likely cause:** Rules are written by hand per provider.
- **Fix:** Use infrastructure as code and one policy source, then compare deployed state to the source.

