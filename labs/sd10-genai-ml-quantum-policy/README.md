# SD10 · Design Policy for GenAI, Machine Learning and Quantum Risk

Cisco 300-745 SDSI · Objective 2.3 · Design lab

Video series: [SDSI 300-745 playlist](https://www.youtube.com/playlist?list=PLKe-C9sJdAAA)

> This is a design exercise. Use paper, a whiteboard or a diagram tool. If you test anything, use a lab or virtual environment, never production.

## Goal

Write an AI and post-quantum design policy for one organization and map each risk to a control.

![Design view](topology.svg)

## Requirements

- Staff use public chat assistants.
- One internal assistant with API access.
- Data retention of 10 years for customer records.

## Design steps

1. List AI use cases and the data class each touches.
2. Define approved tools and enforcement points.
3. Design permission scoping and confirmation for the internal assistant.
4. List prompt injection paths and the control for each.
5. Inventory public-key crypto protecting long-lived data.
6. Draft the post-quantum migration order.

## Deliverables

- One diagram of your final design.
- A short decision record: each choice and the requirement it answers.
- The completed [checklist](checklist.md).

Stuck or seeing odd results? See [troubleshooting](troubleshooting.md).

## References

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [FIPS 203 Module-Lattice-Based Key-Encapsulation Mechanism (ML-KEM)](https://csrc.nist.gov/pubs/fips/203/final)

Worked answers, a full design scenario and self-check questions for this objective are in the [SDSI Design Study Pack](https://whop.com/nizar-tuanku/cisco-sdsi-study-pack/).

*Independent training by Hexward Labs. Not affiliated with or endorsed by Cisco.*
