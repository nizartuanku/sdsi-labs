# Troubleshooting · SD06 · Securing the Management and Control Planes

Common problems when this design is built, with the usual cause and fix.

## Admins locked out after enabling TACACS+.

- **Likely cause:** No local fallback when the server is unreachable.
- **Fix:** Configure method lists with local fallback and test with the server down.

## OSPF neighbors drop after adding authentication.

- **Likely cause:** Key or authentication type mismatch on one side.
- **Fix:** Match keys and types on both neighbors, change one link at a time.

## SNMP monitoring stops after hardening.

- **Likely cause:** Monitoring system still uses v2c.
- **Fix:** Configure SNMPv3 users on both the device and the monitoring system.

