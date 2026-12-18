# SD07 · Firewall Architectures: NGFW, WAF, IPS, Distributed, eBPF, Host-Based

Cisco 300-745 SDSI · Objective 1.5 · Design lab

Video series: [SDSI 300-745 playlist](https://www.youtube.com/playlist?list=PLKe-C9sJdAAA)

> This is a design exercise. Use paper, a whiteboard or a diagram tool. If you test anything, use a lab or virtual environment, never production.

## Goal

Select firewall functions and placement for one public web app and 2,000 internal workloads.

![Design view](topology.svg)

## Requirements

- Public web app.
- 2,000 Linux workloads, some in containers.
- Throughput target above one appliance's limit.

## Design steps

1. Draw north-south and east-west flows.
2. Assign WAF, NGFW and IPS to the north-south path.
3. Choose distributed enforcement for east-west and justify it.
4. Plan discovery mode, then enforcement mode.
5. Define clustering or scale-out for the perimeter.
6. Map logs to the SOC.

## Deliverables

- One diagram of your final design.
- A short decision record: each choice and the requirement it answers.
- The completed [checklist](checklist.md).

Stuck or seeing odd results? See [troubleshooting](troubleshooting.md).

## References

- [NIST SP 800-41r1 Guidelines on Firewalls and Firewall Policy](https://csrc.nist.gov/pubs/sp/800/41/r1/final)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [eBPF documentation](https://ebpf.io/)

Worked answers, a full design scenario and self-check questions for this objective are in the [SDSI Design Study Pack](https://whop.com/nizar-tuanku/cisco-sdsi-study-pack/).

*Independent training by Hexward Labs. Not affiliated with or endorsed by Cisco.*
