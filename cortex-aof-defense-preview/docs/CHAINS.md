# Attack chains and rules — summary

One credential-led attack chain per cloud, six steps after entry. **Posture** rules
(`asset_inventory`) find the conditions an agent could use; **correlation** rules
(`cloud_audit_logs`) find the acts. Rule texts and the full catalogue are in the
private repository.

## Rules by step (8 December 2026)

| Step | What the rules look for | AWS | Azure | GCP |
|---|---|---|---|---|
| 1 | Unauthenticated entry points: function URLs, anonymous HTTP triggers, public services | posture | posture | posture |
| 2 | Secrets in readable configuration: function settings, task definitions, stack parameters, parameter stores | posture | posture | posture |
| 3 | Probing a stolen credential: DryRun or denied calls, attack-framework user agents, deployment validation | correlation | correlation | correlation |
| 4 | Long-lived keys and client secrets, and their use from outside | both | both | both |
| 5 | Trust to other accounts or federated identities without scoping | posture | both | both |
| 6 | Administrative rights held by workload identities | both | both | both |

| | AWS | Azure | GCP |
|---|---|---|---|
| Posture rules on the lab tenant | 12 | 12 | 8 |
| Correlation rules on the lab tenant | 6 | 8 | 6 |

Two kinds of rule matter more than the rest:

- **Composite rules** join two steps on one identity — a long-lived credential on an
  identity that also holds administrative rights — because a path is more useful than two
  findings.
- **A speed rule** flags one identity performing several kinds of chain act in a short
  time, which is how an agent differs from a person.

## The risk register

One workbook per cloud, rebuilt by script and never edited by hand: every risk with its
rules, lab counts, limits, ATT&CK technique and remediation, and a proof sheet for the
fixture results.
