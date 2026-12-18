# SD11 · How the SOC Uses Incident Handling and Response Tools

Cisco 300-745 SDSI · Objective 3.1 · Design lab

Video series: [SDSI 300-745 playlist](https://www.youtube.com/playlist?list=PLKe-C9sJdAAA)

> This is a design exercise. Use paper, a whiteboard or a diagram tool. If you test anything, use a lab or virtual environment, never production.

## Goal

Map one incident from detection to recovery across the SOC toolset and find the gaps.

![Design view](topology.svg)

## Requirements

- Tools: SIEM, XDR, EDR, email security, identity provider, case management.
- One suspicious outbound connection from a server.

## Design steps

1. List telemetry sources and confirm each reaches the SOC.
2. Walk the alert through each lifecycle step and name the tool.
3. Write the containment playbook.
4. Define what forensic data is collected and where it is stored.
5. Write the post-incident questions.
6. List gaps and owners.

## Deliverables

- One diagram of your final design.
- A short decision record: each choice and the requirement it answers.
- The completed [checklist](checklist.md).

Stuck or seeing odd results? See [troubleshooting](troubleshooting.md).

## References

- [NIST SP 800-61r3 Incident Response Recommendations](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [MITRE ATT&CK](https://attack.mitre.org/)

Worked answers, a full design scenario and self-check questions for this objective are in the [SDSI Design Study Pack](https://whop.com/nizar-tuanku/cisco-sdsi-study-pack/).

*Independent training by Hexward Labs. Not affiliated with or endorsed by Cisco.*
