# Troubleshooting · SD01 · Endpoint Protection On, Off and Remote Networks

Common problems when this design is built, with the usual cause and fix.

## Users on hotel Wi-Fi cannot reach the private app, but office users can.

- **Likely cause:** The design relies on a captive portal or a blocked tunnel port, so the ZTNA client never connects.
- **Fix:** Allow the client to fall back to a TLS-based transport on 443 and test from a captive-portal network before rollout.

## A laptop with a stopped EDR agent still reaches finance apps.

- **Likely cause:** Posture is checked only at login and the session is long-lived.
- **Fix:** Re-evaluate posture periodically or on change, and shorten session lifetime for sensitive apps.

## DNS-layer blocks show up only for office users.

- **Likely cause:** The roaming DNS agent is missing or disabled on laptops; office protection comes from the network resolver.
- **Fix:** Deploy the roaming agent to all managed laptops and alert on devices that stop reporting.

