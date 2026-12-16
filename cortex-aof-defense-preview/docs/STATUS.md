# Status — summary, 16 December 2026

**Work in progress.** The layer is live on two lab tenants for AWS, Azure and GCP. On AWS
two step-3 rules have been proven by deliberate acts, and the response runs on every issue
of the lab development tenant; no rule has yet been proven on a purpose-built fixture.

## Success criteria

| Criterion | State |
|---|---|
| Every rule fires on a known-bad resource and stays silent on a known-good one | Not met: fixtures written for all three clouds, not applied. Six of the seven hourly twins fired on real lab resources |
| Probing a test credential raises an alert within minutes | **Met on AWS for two rules**: a framework user agent raised an issue in 5 min 10 s; the bait key raised a critical issue in 76 s (Real Time), and on the Scheduled tenant on fresh calls. Not tested on Azure or GCP |
| An independent tool agrees on the fixture resources | Not started; waits for the fixtures |
| The register states rules, lab counts, limits and remediation per risk | Built for all three clouds; proof sheets hold no fixture results yet |

## What is in place

- Lab production tenant: 32 posture rules in one compliance standard, 7 hourly twins, and
  23 correlation rules (7 Real Time), the tripwire included.
- Lab development tenant: the same 23 correlation rules and the 7 hourly twins, all
  Scheduled (no Real Time licence), with the bait's own lab account ingested.
- The chain assessment (script, playbooks, dashboard, notifications) on both tenants.
- The response on the lab development tenant: a playbook, four scripts and one AI prompt.
  Measured there: the enriched report by e-mail within minutes of the issue, with the AI
  triage note, and every use of the bait notified.
- Full design documentation, a one-page summary and a deployment guide (steps, acceptance
  list, troubleshooting) in the private repository.

## How fast each signal is (lab)

| Signal | Real Time tenant | Tenant without Real Time |
|---|---|---|
| Bait credential used | 76 s | raised on fresh calls, within the rule's schedule |
| Framework user agent | 5 min 10 s | within the rule's schedule (not yet timed) |
| New step-2 condition | hourly twin | hourly twin (not yet timed) |

## Not yet shown

- Containment carried out on a tenant; an allowlist entry made from the playbook's
  question.
- How often the AI triage note is right. No agent is built: the note is a prompt that
  reads a summary, not an investigator.
- The response end to end on the lab production tenant.

## Next

- Prove a step-3 rule on Azure and on GCP by a deliberate act.
- Apply the fixtures in a test account; then the comparison with an independent tool.
- Evaluate a read-only investigation agent for the open-ended part of an investigation.
