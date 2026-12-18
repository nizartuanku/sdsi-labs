# SD04 · Modifying the Architecture: Hybrid Workers, IoT, SaaS, Multi-Cloud

Cisco 300-745 SDSI · Objective 1.2 · Design lab

Video series: [SDSI 300-745 playlist](https://www.youtube.com/playlist?list=PLKe-C9sJdAAA)

> This is a design exercise. Use paper, a whiteboard or a diagram tool. If you test anything, use a lab or virtual environment, never production.

## Goal

Take one legacy design and modify it for four new requirements: hybrid workers, IoT, SaaS and multi-cloud.

![Design view](topology.svg)

## Requirements

- Starting point: HQ firewall, data center apps, VPN for remote users.
- New: 60 percent remote staff, 5,000 sensors, CRM in SaaS, apps in two clouds.

## Design steps

1. Draw the current design and the traffic path for each user type.
2. For each new requirement, write the risk it creates in one sentence.
3. Choose the architecture change for each risk.
4. Mark which enforcement point applies each policy.
5. Show the telemetry each change adds.
6. List what you remove (for example, broad VPN pools).

## Deliverables

- One diagram of your final design.
- A short decision record: each choice and the requirement it answers.
- The completed [checklist](checklist.md).

Stuck or seeing odd results? See [troubleshooting](troubleshooting.md).

## References

- [NIST SP 800-215 Guide to a Secure Enterprise Network Landscape](https://csrc.nist.gov/pubs/sp/800/215/final)
- [NISTIR 8259A IoT Device Cybersecurity Capability Core Baseline](https://csrc.nist.gov/pubs/ir/8259/a/final)
- [NIST SP 800-207 Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)

Worked answers, a full design scenario and self-check questions for this objective are in the [SDSI Design Study Pack](https://whop.com/nizar-tuanku/cisco-sdsi-study-pack/).

*Independent training by Hexward Labs. Not affiliated with or endorsed by Cisco.*
