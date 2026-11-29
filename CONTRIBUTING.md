# Contributing

Contributions of rules, hypotheses, and findings are welcome.

## Rules

1. Copy [docs/rule-template.kql](docs/rule-template.kql) into `detections/sentinel/` or `detections/defender-xdr/`.
2. Fill in every header field (hypothesis, ATT&CK/ATLAS mapping, tables, false positives).
3. Name the file in kebab-case, e.g. `rapid-recon-burst.kql`.
4. Add the rule to the table in the README.
5. Please test the rule before submitting it.

## Ground rules

- **Defensive only.** No offensive agent code, exploit chains, or attack playbooks.
- **Synthetic data only.** Never include real tenant logs, hostnames, usernames, or IP addresses.
- **Be honest about confidence.** If a rule is a hypothesis, label it as one.
- Thresholds go in `let` variables at the top of the query so they are easy to tune.

## Findings

Add dated write-ups to `findings/` as `YYYY-MM-DD-short-title.md`.
