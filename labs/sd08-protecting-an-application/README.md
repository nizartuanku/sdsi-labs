# SD08 · Protecting an Application: Decryption, SSL Offload, DLP, Endpoint

Cisco 300-745 SDSI · Objective 2.1 · Design lab

Video series: [SDSI 300-745 playlist](https://www.youtube.com/playlist?list=PLKe-C9sJdAAA)

> This is a design exercise. Use paper, a whiteboard or a diagram tool. If you test anything, use a lab or virtual environment, never production.

## Goal

Place decryption and DLP for a web application that handles payment card data.

![Design view](topology.svg)

## Requirements

- Public web app behind a load balancer.
- Users upload files.
- Card data must not leave in uploads or downloads.

## Design steps

1. Draw each flow and mark where it is encrypted and where it terminates.
2. Pick the decryption point and the reason for it.
3. Write the do-not-decrypt list.
4. Place DLP and define the card data policy.
5. Decide block, quarantine or alert per match type.
6. Add endpoint controls for local data handling.

## Deliverables

- One diagram of your final design.
- A short decision record: each choice and the requirement it answers.
- The completed [checklist](checklist.md).

Stuck or seeing odd results? See [troubleshooting](troubleshooting.md).

## References

- [NIST SP 800-52r2 TLS Implementations](https://csrc.nist.gov/pubs/sp/800/52/r2/final)
- [PCI Security Standards Council (PCI DSS)](https://www.pcisecuritystandards.org/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

Worked answers, a full design scenario and self-check questions for this objective are in the [SDSI Design Study Pack](https://whop.com/nizar-tuanku/cisco-sdsi-study-pack/).

*Independent training by Hexward Labs. Not affiliated with or endorsed by Cisco.*
