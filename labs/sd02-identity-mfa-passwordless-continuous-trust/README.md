# SD02 · Identity: MFA, Passwordless, Continuous Trust, Identity Intelligence

Cisco 300-745 SDSI · Objective 1.1b · Design lab

Video series: [SDSI 300-745 playlist](https://www.youtube.com/playlist?list=PLKe-C9sJdAAA)

> This is a design exercise. Use paper, a whiteboard or a diagram tool. If you test anything, use a lab or virtual environment, never production.

## Goal

Design an identity tiering model with authenticator strength per user group, and the session signals that trigger re-authentication.

![Design view](topology.svg)

## Requirements

- User groups: admins, finance, general staff, contractors.
- Apps: admin consoles, ERP, email, intranet.
- Devices: managed and unmanaged.

## Design steps

1. Rate each app by impact if an attacker logs in as a normal user.
2. Assign the minimum authenticator per group and app (FIDO2, push with number matching, or code).
3. Define device trust rules: which apps allow unmanaged devices and with what limits.
4. List session signals that trigger step-up or revocation.
5. Write the response path when identity intelligence flags an account.
6. Plan the passwordless rollout order, starting with admins.

## Deliverables

- One diagram of your final design.
- A short decision record: each choice and the requirement it answers.
- The completed [checklist](checklist.md).

Stuck or seeing odd results? See [troubleshooting](troubleshooting.md).

## References

- [NIST SP 800-63B Authentication and Lifecycle Management](https://pages.nist.gov/800-63-3/sp800-63b.html)
- [FIDO Alliance: Passkeys](https://fidoalliance.org/passkeys/)
- [NIST SP 800-207 Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)

Worked answers, a full design scenario and self-check questions for this objective are in the [SDSI Design Study Pack](https://whop.com/nizar-tuanku/cisco-sdsi-study-pack/).

*Independent training by Hexward Labs. Not affiliated with or endorsed by Cisco.*
