# Storm-0940 / ARTEX: detection notes

**Status:** working notes. Details below come from the Microsoft Security Blog post dated 2026-10-21 ("AI-driven, large-scale nation-state campaign using ARTEX enables supply chain compromise") as summarized by the author. Verify against the original before relying on specifics.

## Reported behavior

1. Automated password spray against M365 / Exchange Online (Oct 10-14 2026), peaking around 2,900 failures per minute.
2. Stolen ConnectWise multi-tenant app credentials used for app-only sign-ins to 2,250+ tenants, abusing existing app trust.
3. Graph / directory recon, credentials added to apps, identity/group/role changes. One app self-assigned Global Administrator.
4. Bulk Key Vault secret reads, key enumeration, key unwrap.
5. Privileged cloud access in under 3 hours. ARTEX is described as an autonomous multi-agent LLM pentest framework, so expect machine-speed, parallel, 24x7 activity.

## Why the rules are behavioral

The published IPs are transient (the 187.15.x VPN addresses mattered mainly Oct 15-16 2026), and agentic tooling makes new infrastructure cheap. The rules key on what the actor must do, not where it comes from.

| Rule | Covers |
|------|--------|
| [high-velocity-password-spray.kql](../detections/defender-xdr/high-velocity-password-spray.kql) | Step 1 |
| [chained-sp-compromise-3h.kql](../detections/sentinel/chained-sp-compromise-3h.kql) | Steps 2-4, correlated per service principal |

## Reported IOC IPs (retro-hunting only)

- 144.172.64.128: sign-ins and Graph activity in customer tenants
- 144.172.64.99: password-spray source
- 144.172.64.60: sign-ins and Graph activity in customer tenants
- 187.15.88.186, 187.15.90.217, 187.15.89.186: VPN IPs accessing Graph via compromised apps

Consider a Sentinel watchlist (`_GetWatchlist('Storm0940_IOC')`) for exact-match alerting. The report reportedly names four ConnectWise app IDs but lists three; the rule enrichment list contains those three.

## Not yet written

An exact-IOC matching rule, a Key Vault-only rule, and an app-only Graph tool-UA rule were planned in the original pack but are covered only as signals inside the chained rule.
