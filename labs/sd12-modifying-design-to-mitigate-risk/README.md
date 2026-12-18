# SD12 · Modifying a Design to Mitigate Risk

Cisco 300-745 SDSI · Objective 3.2 · Design lab

Video series: [SDSI 300-745 playlist](https://www.youtube.com/playlist?list=PLKe-C9sJdAAA)

> This is a design exercise. Use paper, a whiteboard or a diagram tool. If you test anything, use a lab or virtual environment, never production.

## Goal

Run a small risk assessment and change a design to bring one high risk to an accepted level.

![Design view](topology.svg)

## Requirements

- One unpatchable legacy server.
- One internet-facing app.
- One third-party remote access path.

## Design steps

1. List assets and owners.
2. Rate likelihood and impact for each threat.
3. Pick a response for each high risk.
4. Design the compensating controls for the legacy server.
5. Re-rate residual risk.
6. Record acceptance and review date.

## Deliverables

- One diagram of your final design.
- A short decision record: each choice and the requirement it answers.
- The completed [checklist](checklist.md).

Stuck or seeing odd results? See [troubleshooting](troubleshooting.md).

## References

- [NIST SP 800-30r1 Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final)
- [CIS Critical Security Controls](https://www.cisecurity.org/controls)

Worked answers, a full design scenario and self-check questions for this objective are in the [SDSI Design Study Pack](https://whop.com/nizar-tuanku/cisco-sdsi-study-pack/).

*Independent training by Hexward Labs. Not affiliated with or endorsed by Cisco.*
