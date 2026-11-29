# Threat model

## Scope

Adversary activity where an AI system (typically an LLM-driven agent) plans, issues, or adapts actions, plus abuse of AI tooling inside the defender's environment.

## Premise

There is usually no reliable "this was AI" field. Detection relies on **behavioral differences** from human operators and conventional malware:

| Signal | Human operator | AI-driven agent |
|--------|----------------|-----------------|
| Inter-command timing | Seconds to minutes, irregular | Sub-second to few seconds, often regular |
| Failure handling | Pauses, researches, changes approach | Immediate variant of the failed command |
| Discovery breadth | Targeted by experience | Broad, systematic, consistent ordering |
| Scripts | Terse, ad hoc | Verbose, commented, uniformly styled |
| Infrastructure | n/a | Calls to LLM APIs or local model runners |

## Caveats

- Each signal alone is weak. Admin automation, vulnerability scanners, and red teams produce similar patterns.
- Rules should be combined or correlated before paging anyone.
- Adversaries can add jitter and pacing to defeat timing-based rules. Timing detections have a shelf life.

## Mapping

- MITRE ATT&CK for the technique being performed (discovery, credential access, exfiltration).
- MITRE ATLAS for attacks on AI systems (prompt injection, model/agent abuse).
