# SD09 · Cloud-Native Segmentation: Microservices, Containers, Serverless

Cisco 300-745 SDSI · Objective 2.2 · Design lab

Video series: [SDSI 300-745 playlist](https://www.youtube.com/playlist?list=PLKe-C9sJdAAA)

> This is a design exercise. Use paper, a whiteboard or a diagram tool. If you test anything, use a lab or virtual environment, never production.

## Goal

Design label-based microsegmentation for a three-tier app in Kubernetes and test it against a compromised pod.

![Design view](topology.svg)

## Requirements

- Tiers: web, api, db in one namespace.
- One serverless function writes to storage.
- CNI that enforces network policy.

## Design steps

1. List required flows between tiers.
2. Write default deny for the namespace.
3. Write allow rules by label for each required flow.
4. Define egress rules, including DNS.
5. Set function permissions to one storage resource.
6. Simulate a compromised web pod and confirm the database connection is denied.

## Deliverables

- One diagram of your final design.
- A short decision record: each choice and the requirement it answers.
- The completed [checklist](checklist.md).

Stuck or seeing odd results? See [troubleshooting](troubleshooting.md).

## References

- [Kubernetes Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [NIST SP 800-190 Application Container Security Guide](https://csrc.nist.gov/pubs/sp/800/190/final)
- [NIST SP 800-207 Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)

Worked answers, a full design scenario and self-check questions for this objective are in the [SDSI Design Study Pack](https://whop.com/nizar-tuanku/cisco-sdsi-study-pack/).

*Independent training by Hexward Labs. Not affiliated with or endorsed by Cisco.*
