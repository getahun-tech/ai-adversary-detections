# ai-adversary-detections

Research and KQL detection rules for **AI-orchestrated and AI-powered adversary behavior**.

AI-driven attackers rarely leave an "AI" signature. This project looks for the *behavioral tells* that separate an automated, LLM-driven operator from a human one, and for abuse of AI tooling inside your own environment. Findings and rules are published here for defenders.

> **Defensive only.** This repo contains detections, hypotheses, and analysis. It does not contain offensive agent code or attack playbooks.

## Behavior categories

| ID | Category | What we look for |
|----|----------|------------------|
| AIA-1 | Machine-speed tempo | Enumeration and recon chained faster than a human types |
| AIA-2 | Adaptive retry loops | Failure immediately followed by a syntax/tool variant |
| AIA-3 | LLM-generated artifacts | Verbose commented scripts, uniform naming, polished lures |
| AIA-4 | Agentic tool-use patterns | Broad, consistent, cleanly sequenced discovery in one session |
| AIA-5 | Abuse of enterprise AI | Prompt injection paths, agent over-permissioning, exfil via AI connectors |
| AIA-6 | Shadow AI / egress | Unexpected traffic to LLM APIs, local model runners |

Mappings use [MITRE ATT&CK](https://attack.mitre.org/) and [MITRE ATLAS](https://atlas.mitre.org/).

## Layout

```
detections/
  sentinel/       KQL for Microsoft Sentinel (Log Analytics tables)
  defender-xdr/   KQL for Defender XDR advanced hunting
docs/             threat model, methodology, rule template
findings/         dated write-ups of each study
```

## Current rules

| Rule | Platform | Category | Status |
|------|----------|----------|--------|
| [Rapid recon command burst](detections/defender-xdr/rapid-recon-burst.kql) | Defender XDR | AIA-1 / AIA-4 | experimental |
| [LLM API egress from non-browser process](detections/defender-xdr/llm-api-egress-non-browser.kql) | Defender XDR | AIA-6 | experimental |
| [Local LLM runner execution](detections/defender-xdr/local-llm-runner-execution.kql) | Defender XDR | AIA-6 | experimental |
| [Machine-regular failed sign-in cadence](detections/sentinel/machine-regular-signin-cadence.kql) | Sentinel | AIA-1 | experimental |
| [Azure control-plane discovery sweep](detections/sentinel/azure-discovery-sweep.kql) | Sentinel | AIA-4 | experimental |
| [Chained service-principal compromise within 3 hours](detections/sentinel/chained-sp-compromise-3h.kql) | Sentinel | AIA-4 / AIA-1 | experimental |
| [High-velocity password spray](detections/defender-xdr/high-velocity-password-spray.kql) | Defender XDR | AIA-1 | experimental |

## Findings

- [Storm-0940 / ARTEX detection notes](findings/2026-11-29-storm-0940-artex-notes.md)

## Rule status

- **experimental**: a hypothesis. Thresholds are starting points and need tuning for your environment.
- **tested**: validated, with notes in the rule header.
- **stable**: tuned and in use.

Every rule documents its hypothesis, required tables, and known false positives. Tune thresholds before alerting on them.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Use the [rule template](docs/rule-template.kql). Use synthetic data only; never submit real tenant logs, hostnames, or IPs.

## License

MIT. See [LICENSE](LICENSE).
