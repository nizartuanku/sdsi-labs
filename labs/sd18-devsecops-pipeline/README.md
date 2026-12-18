# SD18 · DevSecOps: The Next Step in a Secure Pipeline

Cisco 300-745 SDSI · Objective 4.3 · Design lab

Video series: [SDSI 300-745 playlist](https://www.youtube.com/playlist?list=PLKe-C9sJdAAA)

> This is a design exercise. Use paper, a whiteboard or a diagram tool. If you test anything, use a lab or virtual environment, never production.

## Goal

Design a pipeline with security gates at each stage and test it against a vulnerable image.

![Design view](topology.svg)

## Requirements

- Git-based workflow.
- Container deployment.
- Infrastructure as code for cloud resources.

## Design steps

1. Draw pipeline stages.
2. Place each check at a stage and justify it.
3. Define block versus warn per check.
4. Define exception handling.
5. Add signing and verification.
6. Simulate a critical CVE and confirm the deploy is blocked.

## Deliverables

- One diagram of your final design.
- A short decision record: each choice and the requirement it answers.
- The completed [checklist](checklist.md).

Stuck or seeing odd results? See [troubleshooting](troubleshooting.md).

## References

- [NIST SP 800-218 Secure Software Development Framework](https://csrc.nist.gov/pubs/sp/800/218/final)
- [OWASP DevSecOps Guideline](https://owasp.org/www-project-devsecops-guideline/)
- [SLSA supply-chain levels](https://slsa.dev/)
- [NIST SP 800-190 Application Container Security Guide](https://csrc.nist.gov/pubs/sp/800/190/final)

Worked answers, a full design scenario and self-check questions for this objective are in the [SDSI Design Study Pack](https://whop.com/nizar-tuanku/cisco-sdsi-study-pack/).

*Independent training by Hexward Labs. Not affiliated with or endorsed by Cisco.*
