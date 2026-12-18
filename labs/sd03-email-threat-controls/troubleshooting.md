# Troubleshooting · SD03 · Email Threats: Phishing, Ransomware, BEC, Malware, Spoofing

Common problems when this design is built, with the usual cause and fix.

## Marketing emails land in spam after DMARC moves to reject.

- **Likely cause:** The marketing platform signs with its own domain, so DKIM is not aligned.
- **Fix:** Configure custom DKIM for your domain in that platform, confirm alignment in reports, then re-enable reject.

## SPF fails for some legitimate mail.

- **Likely cause:** Too many DNS lookups (over 10) in the SPF record.
- **Fix:** Flatten or reduce includes; move some senders to subdomains.

## Phishing reports pile up unread.

- **Likely cause:** No triage automation, so the queue depends on one analyst.
- **Fix:** Auto-cluster reports, auto-remove confirmed campaigns, and send feedback to the reporter.

