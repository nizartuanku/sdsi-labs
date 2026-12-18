# SD17 · Automation Building Blocks: APIs, IaC, Scanning, Telemetry, SOAR

Cisco 300-745 SDSI · Objective 4.2 · Design lab

Video series: [SDSI 300-745 playlist](https://www.youtube.com/playlist?list=PLKe-C9sJdAAA)

> This is a design exercise. Use paper, a whiteboard or a diagram tool. If you test anything, use a lab or virtual environment, never production.

## Goal

Design an automation stack for firewall changes and alert handling.

![Design view](topology.svg)

## Requirements

- Firewall managed by API.
- Containers built in a pipeline.
- SOC overloaded with alerts.

## Design steps

1. Define the repository layout for rules.
2. Define CI checks for each change.
3. Define the apply and rollback path.
4. Add image scanning gates.
5. Choose the first two SOAR playbooks.
6. Define metrics.

## Deliverables

- One diagram of your final design.
- A short decision record: each choice and the requirement it answers.
- The completed [checklist](checklist.md).

Stuck or seeing odd results? See [troubleshooting](troubleshooting.md).

## References

- [NIST SP 800-218 Secure Software Development Framework](https://csrc.nist.gov/pubs/sp/800/218/final)
- [CIS Critical Security Controls](https://www.cisecurity.org/controls)
- [NIST SP 800-61r3 Incident Response Recommendations](https://csrc.nist.gov/pubs/sp/800/61/r3/final)

Worked answers, a full design scenario and self-check questions for this objective are in the [SDSI Design Study Pack](https://whop.com/nizar-tuanku/cisco-sdsi-study-pack/).

*Independent training by Hexward Labs. Not affiliated with or endorsed by Cisco.*
