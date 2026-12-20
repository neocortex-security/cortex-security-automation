# Status — summary, December 2026

**Work in progress, on lab tenants.** The layer and the response are live for AWS, Azure
and GCP. On AWS, two step-3 rules and the whole response have been proven by deliberate
acts; nothing has yet been proven on a purpose-built fixture, or on Azure or GCP.

## Success criteria

| Criterion | State |
|---|---|
| Every rule fires on a known-bad resource and stays silent on a known-good one | Not met: fixtures written for all three clouds, not applied. Six of the seven hourly twins fired on real lab resources |
| Probing a test credential raises an alert within minutes | **Met on AWS for two rules**: the bait key raised a critical issue in 76 seconds; a call with an attack framework's user agent raised an issue in 5 minutes 10 seconds. Not tested on Azure or GCP |
| An independent tool agrees on the fixture resources | Not started; waits for the fixtures |
| The register states rules, lab counts, limits and remediation per risk | Built for all three clouds; proof sheets hold no fixture results yet |

## What is in place

| | AWS | Azure | GCP | Total |
|---|---|---|---|---|
| Posture rules, one compliance standard | 12 | 12 | 8 | 32 |
| Hourly twins of the step-2 rules | 4 | 2 | 1 | 7 |
| Correlation rules, the tripwire included | 7 | 9 | 7 | 23 |

- The chain assessment (script, playbooks, dashboard, notifications) on both lab tenants.
- The response (one playbook, four scripts, one AI prompt) on both lab tenants.
- Bait kits for Azure (an app registration with one client secret and no role, planted in a
  key vault and in function app settings) and GCP (a service account with one key and no
  role, planted in a secret, a serverless service's settings and a private bucket), each
  with its rule. Built, not yet deployed: they wait for an estate to plant them in. The
  fields their rules match were checked against real sign-in and audit records on the lab.
- Full design documentation, a one-page summary and a deployment guide in the private
  repository.

## Proven by deliberate acts (AWS)

- **The bait.** Using the planted credential raised a critical issue on both lab tenants,
  and every use was notified.
- **The response, end to end.** Enrichment, the AI triage note and the report by mail; the
  containment question answered from the mail; the identity contained (deny-all policy,
  key deactivated) and the change undone afterwards; a No recorded with nothing changed;
  the issue resolved and the person told by mail in both cases.
- **The hourly twins** raised 13 issues at their first run.
- **The allowlist question, end to end:** a person answered Yes by e-mail, and one exact
  entry with an expiry and a comment naming the issue was written for a known platform
  identity.
- **Timing, from bait use to the containment question in the inbox:** 9 minutes on the
  tenant with Real Time rules, of which about 5 were the cloud delivering its log and about
  3 the response itself.
- **Cost:** the response's queries were measured one by one and the costly ones bounded;
  a bait response now uses a small fraction of a lab tenant's daily query allowance.

## Not yet shown

- A rule firing on a purpose-built fixture; any deliberate act on Azure or GCP.
- How often the AI triage note is right. The note is a prompt that reads a summary, not an
  investigator.

## Next

- Deploy the Azure and GCP bait and prove their rules by a deliberate act; then
  containment for those two clouds.
- Prove a step-3 rule on Azure and on GCP by a deliberate act.
- Apply the fixtures in a test account; then the comparison with an independent tool.
- Evaluate a read-only investigation agent for the open-ended part of an investigation.
