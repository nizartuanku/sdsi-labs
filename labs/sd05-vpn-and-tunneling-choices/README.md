# SD05 · Choosing VPN and Tunneling: SD-WAN, IPsec, MPLS, GRE, DMVPN, Cloud Tunnels

Cisco 300-745 SDSI · Objective 1.3 · Design lab

Video series: [SDSI 300-745 playlist](https://www.youtube.com/playlist?list=PLKe-C9sJdAAA)

> This is a design exercise. Use paper, a whiteboard or a diagram tool. If you test anything, use a lab or virtual environment, never production.

## Goal

Choose a tunneling design for a 300-branch network from a written requirement list and justify each choice.

![Design view](topology.svg)

## Requirements

- Spoke-to-spoke voice.
- Mixed broadband and LTE.
- Direct SaaS access.
- Two cloud regions.
- Encryption on every path.

## Design steps

1. Turn each requirement into a technical property (multicast, routing, encryption, scale).
2. Score each option against the properties.
3. Pick the primary overlay and the fallback.
4. Design the cloud connection with two tunnels and two devices.
5. Define local breakout and where SaaS traffic is inspected.
6. List failure scenarios and how traffic moves in each.

## Deliverables

- One diagram of your final design.
- A short decision record: each choice and the requirement it answers.
- The completed [checklist](checklist.md).

Stuck or seeing odd results? See [troubleshooting](troubleshooting.md).

## References

- [NIST SP 800-77r1 Guide to IPsec VPNs](https://csrc.nist.gov/pubs/sp/800/77/r1/final)
- [NIST SP 800-215 Guide to a Secure Enterprise Network Landscape](https://csrc.nist.gov/pubs/sp/800/215/final)

Worked answers, a full design scenario and self-check questions for this objective are in the [SDSI Design Study Pack](https://whop.com/nizar-tuanku/cisco-sdsi-study-pack/).

*Independent training by Hexward Labs. Not affiliated with or endorsed by Cisco.*
