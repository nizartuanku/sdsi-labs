# SD16 · The Role of AI in Securing Network Infrastructure

Cisco 300-745 SDSI · Objective 4.1 · Design lab

Video series: [SDSI 300-745 playlist](https://www.youtube.com/playlist?list=PLKe-C9sJdAAA)

> This is a design exercise. Use paper, a whiteboard or a diagram tool. If you test anything, use a lab or virtual environment, never production.

## Goal

Design where AI is used in a network security stack and where human approval is required.

![Design view](topology.svg)

## Requirements

- Network, identity and endpoint telemetry.
- Small SOC team.
- Production databases that must not be interrupted.

## Design steps

1. List AI use cases by SOC function.
2. Classify actions as low or high impact.
3. Define approval rules.
4. Define feedback and tuning.
5. List adversarial risks and controls.
6. Define metrics.

## Deliverables

- One diagram of your final design.
- A short decision record: each choice and the requirement it answers.
- The completed [checklist](checklist.md).

Stuck or seeing odd results? See [troubleshooting](troubleshooting.md).

## References

- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
- [NIST SP 800-61r3 Incident Response Recommendations](https://csrc.nist.gov/pubs/sp/800/61/r3/final)

Worked answers, a full design scenario and self-check questions for this objective are in the [SDSI Design Study Pack](https://whop.com/nizar-tuanku/cisco-sdsi-study-pack/).

*Independent training by Hexward Labs. Not affiliated with or endorsed by Cisco.*
