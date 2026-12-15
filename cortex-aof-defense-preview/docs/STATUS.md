# Status — summary, 15 December 2026

**Work in progress.** The layer is live on two lab tenants for AWS, Azure and GCP. On AWS
two step-3 rules have been proven by deliberate acts; no rule has yet been proven on a
purpose-built fixture.

## Success criteria

| Criterion | State |
|---|---|
| Every rule fires on a known-bad resource and stays silent on a known-good one | Not met: fixtures written for all three clouds, not applied. Six of the seven hourly twins fired on real lab resources |
| Probing a test credential raises an alert within minutes | **Met on AWS for two rules**: a framework user agent raised an issue in 5 min 10 s; the bait key raised a critical issue in 76 s (Real Time), and on the Scheduled tenant on a fresh call. Not tested on Azure or GCP |
| An independent tool agrees on the fixture resources | Not started; waits for the fixtures |
| The register states rules, lab counts, limits and remediation per risk | Built for all three clouds; proof sheets hold no fixture results yet |

## What is in place

- Lab production tenant: 32 posture rules in one compliance standard, 7 hourly twins, and
  23 correlation rules (7 Real Time), the tripwire included.
- Lab development tenant: the same 23 correlation rules, all Scheduled (no Real Time
  licence), with the bait's own lab account ingested.
- The chain assessment (script, playbooks, dashboard, notifications) on both tenants.
- The response playbook and its two scripts on both tenants.
- Full design documentation and a deployment guide (steps, acceptance list,
  troubleshooting) in the private repository.

## How fast each signal is (lab)

| Signal | Real Time tenant | Scheduled tenant |
|---|---|---|
| Bait credential used | 76 s | raised on a fresh call; expect 10–20 min |
| Framework user agent | 5 min 10 s | every 10 minutes (not yet timed) |
| Three kinds of chain act | hourly | every 10 minutes over an hour |
| New step-2 condition | next hourly run (twin) | twins not deployed |
| Any other new condition | custom posture rule: daily, up to a day | daily |

A Scheduled rule reads its window on the event's own time, so an event that reaches the
tenant after its window has passed is never evaluated — measured when four bait calls
arrived eight hours late and raised nothing.

## Next

- Run the response playbook end to end.
- Prove a step-3 rule on Azure and on GCP by a deliberate act.
- Apply the fixtures in a test account; then the comparison with an independent tool.
