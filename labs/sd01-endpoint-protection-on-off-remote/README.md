# SD01 · Endpoint Protection On, Off and Remote Networks

Cisco 300-745 SDSI · Objective 1.1a · Design lab

Video series: [SDSI 300-745 playlist](https://www.youtube.com/playlist?list=PLKe-C9sJdAAA)

> This is a design exercise. Use paper, a whiteboard or a diagram tool. If you test anything, use a lab or virtual environment, never production.

## Goal

Design the endpoint protection stack for managed laptops that move between office, home and public networks, and prove which controls still work off-network.

![Design view](topology.svg)

## Requirements

- Three device locations: corporate LAN, home network, public Wi-Fi.
- Two device types: managed laptop and contractor personal laptop.
- One SaaS app and one private data center app.

## Design steps

1. List every control that protects a laptop today and mark where it runs: on the device, in the network, or in the cloud.
2. Strike out every control that stops working on public Wi-Fi. What is left is your off-network protection.
3. Add the missing endpoint controls (EDR, host firewall, disk encryption, DNS-layer agent) and define the posture checks each one reports.
4. Decide the access path per app: ZTNA for the private app, identity provider with MFA for SaaS, clientless access for contractors.
5. Define what happens on posture failure for each app (block, read-only, remediation page).
6. Map telemetry: which logs leave the device and where the SOC sees them.

## Deliverables

- One diagram of your final design.
- A short decision record: each choice and the requirement it answers.
- The completed [checklist](checklist.md).

Stuck or seeing odd results? See [troubleshooting](troubleshooting.md).

## References

- [NIST SP 800-207 Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
- [NIST SP 800-215 Guide to a Secure Enterprise Network Landscape](https://csrc.nist.gov/pubs/sp/800/215/final)
- [CIS Critical Security Controls](https://www.cisecurity.org/controls)

Worked answers, a full design scenario and self-check questions for this objective are in the [SDSI Design Study Pack](https://whop.com/nizar-tuanku/cisco-sdsi-study-pack/).

*Independent training by Hexward Labs. Not affiliated with or endorsed by Cisco.*
