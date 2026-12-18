# Troubleshooting · SD07 · Firewall Architectures: NGFW, WAF, IPS, Distributed, eBPF, Host-Based

Common problems when this design is built, with the usual cause and fix.

## Application breaks after workload policy enforcement.

- **Likely cause:** A dependency was missed during discovery.
- **Fix:** Run discovery longer, review denied flows, then enforce.

## WAF blocks legitimate users.

- **Likely cause:** Generic rules flag normal input as an attack.
- **Fix:** Tune or add exceptions per URL and parameter, starting in detection mode.

## Perimeter throughput drops at peak.

- **Likely cause:** Single appliance at capacity.
- **Fix:** Cluster or scale out and spread load.

