# SD14 · Frameworks in the Design Lifecycle: MITRE CAPEC, NIST SP 800-37, SAFE

Cisco 300-745 SDSI · Objective 3.4 · Design lab

Video series: [SDSI 300-745 playlist](https://www.youtube.com/playlist?list=PLKe-C9sJdAAA)

> This is a design exercise. Use paper, a whiteboard or a diagram tool. If you test anything, use a lab or virtual environment, never production.

## Goal

Apply CAPEC, RMF and SAFE to one planned system and produce a control list.

![Design view](topology.svg)

## Requirements

- Planned customer portal in the cloud.
- Stores personal data.
- Admin access from the corporate network.

## Design steps

1. Categorize the system by impact.
2. List components and CAPEC patterns for each.
3. Select controls per pattern.
4. Check coverage across SAFE places and secure domains.
5. Plan assessment and authorization.
6. Define monitoring metrics.

## Deliverables

- One diagram of your final design.
- A short decision record: each choice and the requirement it answers.
- The completed [checklist](checklist.md).

Stuck or seeing odd results? See [troubleshooting](troubleshooting.md).

## References

- [MITRE CAPEC](https://capec.mitre.org/)
- [NIST SP 800-37r2 Risk Management Framework](https://csrc.nist.gov/pubs/sp/800/37/r2/final)
- [Cisco Security Design Zone (SAFE)](https://www.cisco.com/c/en/us/solutions/enterprise/design-zone-security/index.html)
- [MITRE ATT&CK](https://attack.mitre.org/)

Worked answers, a full design scenario and self-check questions for this objective are in the [SDSI Design Study Pack](https://whop.com/nizar-tuanku/cisco-sdsi-study-pack/).

*Independent training by Hexward Labs. Not affiliated with or endorsed by Cisco.*
