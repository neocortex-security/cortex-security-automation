# Status — summary, December 2026

**Work in progress, on lab tenants.** The layer and the response are live for AWS, Azure
and GCP. The bait has been proven by deliberate acts on all three clouds, containment on all
three clouds and of a person at an identity provider; on AWS also two step-3 rules. Nothing has yet been proven on a purpose-built
fixture.

## Success criteria

| Criterion | State |
|---|---|
| Every rule fires on a known-bad resource and stays silent on a known-good one | Not met: fixtures written for all three clouds, not applied. Six of the seven hourly twins fired on real lab resources |
| Probing a test credential raises an alert within minutes | **Met on all three clouds**: AWS - the bait key raised a critical issue in 76 seconds, and a call with an attack framework's user agent an issue in 5 minutes 10 seconds; Azure - a read of the planted secret and the bait's sign-in each raised a critical issue within about 15 minutes; GCP - the bait key's refused call raised a critical issue 10 to 22 minutes after the use |
| An independent tool agrees on the fixture resources | Not started; waits for the fixtures |
| The register states rules, lab counts, limits and remediation per risk | Built for all three clouds; proof sheets hold no fixture results yet |

## What is in place

| | AWS | Azure | GCP | Total |
|---|---|---|---|---|
| Posture rules, one compliance standard | 12 | 12 | 8 | 32 |
| Hourly twins of the step-2 rules | 4 | 2 | 1 | 7 |
| Correlation rules, the tripwire rules included | 7 | 11 | 8 | 26 |

- The chain assessment (script, playbooks, dashboard, notifications) on both lab tenants, and
  a printable report made from the dashboard.
- The response (one playbook, four scripts, one AI prompt) on both lab tenants.
- Bait on all three clouds: a planted credential that can do nothing, in each cloud, with a
  critical rule on its use. Deployed in lab estates.
- Containment kits for AWS, Azure and GCP that prove the step on a test identity: create it,
  let it read the bait, approve, check, undo.
- Containment of a person at an identity provider (suspend and sign out), built for two
  identity providers, off by default; proven on one of them.
- Full design documentation, a short summary and a deployment guide in the private
  repository.

## Proven by deliberate acts

- **The bait, on all three clouds.** On AWS, using the planted credential raised a critical
  issue on both lab tenants. On Azure, reading the planted secret and signing in with the
  bait each raised a critical issue, and the read names the reader. On GCP, a refused call
  with the bait key reached the tenant in seconds and raised a critical issue. Every use
  was escalated and notified.
- **Azure containment, end to end.** A test identity read the bait; the response proposed
  it, a person approved by e-mail, the identity was looked up and confirmed before anything
  was changed, its sign-in was disabled, the issue was resolved, and the change was undone
  afterwards. A dry run first listed the calls without making them.
- **A user in the Azure directory, end to end.** A test user was disabled and signed out after an approval by
  e-mail; a new sign-in was refused, and the change was undone. A session that was already open went on until its
  token expired, which could have been up to 47 minutes. The approval mail now says this and names what else to remove.
- **An AWS role, end to end.** The open session of a test role was refused within about a minute of the approval, a new
  session worked, as designed, and the change was undone. When a user acts through a role, the response proposes both.
- **GCP containment, end to end.** A test service account acted from the address that used
  the bait; the response proposed it, a person approved by e-mail, the account was looked up
  before anything was changed, it was disabled (its key stopped giving tokens), the issue was
  resolved, and the change was undone afterwards. A dry run first listed the call without
  making it.
- **A person at an identity provider, end to end.** A test person read the bait in Azure; the
  response proposed the same person at the identity provider, a person approved by e-mail, the
  account was looked up before anything was changed, it was suspended, its open session ended
  and a new sign-in was refused, and the change was undone afterwards. A dry run came first.
- **The response on AWS, end to end.** Enrichment, the AI triage note and the report by mail; the
  containment question answered from the mail; the identity contained (deny-all policy,
  key deactivated) and the change undone afterwards; a No recorded with nothing changed;
  the issue resolved and the person told by mail in both cases.
- **The hourly twins** raised 13 issues at their first run.
- **The allowlist question, end to end, on both lab tenants:** a person answered Yes by
  e-mail, and one exact entry with an expiry and a comment naming the issue was written.
- **Timing, from bait use to the containment question in the inbox:** 9 minutes on the
  tenant with Real Time rules, of which about 5 were the cloud delivering its log and about
  3 the response itself. On Azure and GCP: 10 to 22 minutes.
- **Cost:** the response's queries were measured one by one and the costly ones bounded;
  a bait response now uses a small fraction of a lab tenant's daily query allowance.

## Not yet shown

- A rule firing on a purpose-built fixture; a step-3 rule on Azure or GCP by a deliberate
  act; containment of a person at the second identity provider.
- How often the AI triage note is right. The note is a prompt that reads a summary, not an
  investigator.

## Next

- Prove a step-3 rule on Azure and on GCP by a deliberate act.
- Apply the fixtures in a test account; then the comparison with an independent tool.
- Evaluate a read-only investigation agent for the open-ended part of an investigation.
