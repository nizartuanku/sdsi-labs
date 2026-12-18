# SD13 · Modifying a Security Design After an Incident

Cisco 300-745 SDSI · Objective 3.3 · Design lab

Video series: [SDSI 300-745 playlist](https://www.youtube.com/playlist?list=PLKe-C9sJdAAA)

> This is a design exercise. Use paper, a whiteboard or a diagram tool. If you test anything, use a lab or virtual environment, never production.

## Goal

Write a post-incident design change plan for a ransomware spread scenario.

![Design view](topology.svg)

## Requirements

- Flat network between users and file servers.
- Users are local admins.
- Backups on the same domain.

## Design steps

1. Build the attack timeline.
2. Name the root cause and contributing design choices.
3. List immediate fixes.
4. List design changes with owners.
5. Add and test detections.
6. Update the architecture standard.

## Deliverables

- One diagram of your final design.
- A short decision record: each choice and the requirement it answers.
- The completed [checklist](checklist.md).

Stuck or seeing odd results? See [troubleshooting](troubleshooting.md).

## References

- [NIST SP 800-61r3 Incident Response Recommendations](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [MITRE D3FEND](https://d3fend.mitre.org/)

Worked answers, a full design scenario and self-check questions for this objective are in the [SDSI Design Study Pack](https://whop.com/nizar-tuanku/cisco-sdsi-study-pack/).

*Independent training by Hexward Labs. Not affiliated with or endorsed by Cisco.*
