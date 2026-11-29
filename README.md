# ai-adversary-detections

Research and KQL detection rules for **AI-orchestrated and AI-powered adversary behavior**.

Findings and KQL detection rules for Microsoft Sentinel and Defender XDR, published here for defenders.

> **Defensive only.** This repo contains detections, hypotheses, and analysis. It does not contain offensive agent code or attack playbooks.

## Layout

```
detections/
  sentinel/       KQL for Microsoft Sentinel (Log Analytics tables)
  defender-xdr/   KQL for Defender XDR advanced hunting
docs/             threat model, methodology, rule template
findings/         dated write-ups of each study
```

## Current rules

| Rule | Platform |
|------|----------|
| [Chained service-principal compromise within 3 hours](detections/sentinel/chained-sp-compromise-3h.kql) | Sentinel |
| [High-velocity password spray](detections/defender-xdr/high-velocity-password-spray.kql) | Defender XDR |

## Findings

- [Storm-0940 / ARTEX detection notes](findings/2026-11-29-storm-0940-artex-notes.md)

Every rule documents its hypothesis, required tables, and known false positives. Tune thresholds before alerting on them.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Use the [rule template](docs/rule-template.kql). Use synthetic data only; never submit real tenant logs, hostnames, or IPs.

## License

MIT. See [LICENSE](LICENSE).
