# SD03 · Email Threats: Phishing, Ransomware, BEC, Malware, Spoofing

Cisco 300-745 SDSI · Objective 1.1c · Design lab

Video series: [SDSI 300-745 playlist](https://www.youtube.com/playlist?list=PLKe-C9sJdAAA)

> This is a design exercise. Use paper, a whiteboard or a diagram tool. If you test anything, use a lab or virtual environment, never production.

## Goal

Map five email threats to controls and design a DMARC rollout from monitor to reject.

![Design view](topology.svg)

## Requirements

- Threats: phishing link, malware attachment, ransomware loader, BEC, exact-domain spoofing.
- Mail hosted in a cloud mailbox service.
- Three third-party senders (marketing, ticketing, payroll).

## Design steps

1. Inventory every system that sends mail as your domain.
2. Publish SPF and enable DKIM for each sender.
3. Publish DMARC at p=none with a reporting address and read reports for two weeks.
4. Fix unaligned senders, then move to quarantine, then reject.
5. For each threat, name the control that stops it and the control that catches it after delivery.
6. Write the payment-change verification procedure for finance.

## Deliverables

- One diagram of your final design.
- A short decision record: each choice and the requirement it answers.
- The completed [checklist](checklist.md).

Stuck or seeing odd results? See [troubleshooting](troubleshooting.md).

## References

- [RFC 7208 Sender Policy Framework](https://www.rfc-editor.org/rfc/rfc7208)
- [RFC 6376 DomainKeys Identified Mail](https://www.rfc-editor.org/rfc/rfc6376)
- [RFC 7489 DMARC](https://www.rfc-editor.org/rfc/rfc7489)
- [NIST SP 800-177r1 Trustworthy Email](https://csrc.nist.gov/pubs/sp/800/177/r1/final)

Worked answers, a full design scenario and self-check questions for this objective are in the [SDSI Design Study Pack](https://whop.com/nizar-tuanku/cisco-sdsi-study-pack/).

*Independent training by Hexward Labs. Not affiliated with or endorsed by Cisco.*
