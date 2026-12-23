# Attack chains and rules — summary

One credential-led attack chain per cloud, six steps after entry. **Posture** rules
(`asset_inventory`) find the conditions an agent could use; **correlation** rules
(`cloud_audit_logs`) find the acts. Rule texts and the full catalogue are in the
private repository.

## Rules by step (23 December 2026)

| Step | What the rules look for | AWS | Azure | GCP |
|---|---|---|---|---|
| 1 | Unauthenticated entry points: function URLs, anonymous HTTP triggers, public services | posture | posture | posture |
| 2 | Secrets in readable configuration: function settings, task definitions, stack parameters, parameter stores, VM disks | posture + hourly twin | posture + hourly twin | posture + hourly twin |
| 3 | Probing a stolen credential: DryRun or denied calls, attack-framework user agents, identity checks from the internet, deployment validation, the bait | correlation | correlation | correlation |
| 4 | Long-lived keys and client secrets, and their use from outside | both | both | both |
| 5 | Trust to other accounts or federated identities without scoping | posture | both | both |
| 6 | Administrative rights held by workload identities | both | both | both |

| On the lab production tenant | AWS | Azure | GCP | Total |
|---|---|---|---|---|
| Posture rules (one compliance standard) | 12 | 12 | 8 | 32 |
| Hourly twins (also on the lab development tenant) | 4 | 2 | 1 | 7 |
| Correlation rules, the tripwire rules included | 7 | 11 | 8 | 26 |

The assessment also reads checks that are not deployed rules: secrets found by agentless
disk scanning, alone and on a publicly reachable VM, and — where the tenant has AppSec or
image findings — cloud credentials in code and secrets in images and workloads.

## Rules that matter more than the rest

- **The bait (tripwire).** In each cloud one planted credential that validates like a real
  one and can do nothing, placed where the step-2 rules look, with a critical rule on any
  use of it; on Azure a second rule fires on a read of the planted secret and names the
  reader. The baseline is zero by construction: nobody has a reason to use it. Proven by a
  deliberate act on all three clouds.
- **Composite rules** join two steps on one identity — a long-lived credential on an
  identity that also holds administrative rights — because a path is more useful than two
  findings.
- **The speed rule**, once per cloud: one identity performing several different kinds of
  chain act in a short time. The threshold was set by measurement, so that the lab
  baseline is zero.
- **Hourly twins.** The step-2 posture rules again as Scheduled correlation rules over the
  inventory, so the exposures an agent would use first are checked every hour. The posture
  rule stays for the compliance standard.

## The risk register

One workbook per cloud, rebuilt by script and never edited by hand: every risk with its
rules, lab counts, limits, ATT&CK technique and remediation, and a proof sheet for the
fixture results.
