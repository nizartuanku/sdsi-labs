# SD06 · Securing the Management and Control Planes

Cisco 300-745 SDSI · Objective 1.4 · Design lab

Video series: [SDSI 300-745 playlist](https://www.youtube.com/playlist?list=PLKe-C9sJdAAA)

> This is a design exercise. Use paper, a whiteboard or a diagram tool. If you test anything, use a lab or virtual environment, never production.

## Goal

Write a hardening plan that separates management access and protects the control plane of a core router.

![Design view](topology.svg)

## Requirements

- Router reachable today from user VLANs over Telnet.
- Shared local admin password.
- OSPF without authentication.

## Design steps

1. Diagram all paths that reach the router's management services.
2. Define the management network and the only sources allowed.
3. Replace insecure protocols with secure ones and list what you disable.
4. Design AAA with TACACS+ and an emergency local account.
5. Add CoPP classes and routing authentication.
6. Define logging, config backup and drift alerting.

## Deliverables

- One diagram of your final design.
- A short decision record: each choice and the requirement it answers.
- The completed [checklist](checklist.md).

Stuck or seeing odd results? See [troubleshooting](troubleshooting.md).

## References

- [Cisco Guide to Harden Cisco IOS Devices](https://www.cisco.com/c/en/us/support/docs/ip/access-lists/13608-21.html)
- [CIS Critical Security Controls](https://www.cisecurity.org/controls)

Worked answers, a full design scenario and self-check questions for this objective are in the [SDSI Design Study Pack](https://whop.com/nizar-tuanku/cisco-sdsi-study-pack/).

*Independent training by Hexward Labs. Not affiliated with or endorsed by Cisco.*
