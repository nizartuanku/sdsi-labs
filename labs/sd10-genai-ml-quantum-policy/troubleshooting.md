# Troubleshooting · SD10 · Design Policy for GenAI, Machine Learning and Quantum Risk

Common problems when this design is built, with the usual cause and fix.

## Staff keep using unapproved AI sites.

- **Likely cause:** No approved alternative exists.
- **Fix:** Provide an approved tool with clear data rules, then restrict the rest.

## The assistant summarizes a document and also sends an email nobody asked for.

- **Likely cause:** Tool calls run without confirmation and retrieved text carries instructions.
- **Fix:** Require confirmation for actions and treat retrieved content as data only.

## Crypto inventory is incomplete.

- **Likely cause:** Libraries and appliances hide which algorithms they use.
- **Fix:** Combine config scans, certificate inventories and vendor statements.

