# FAQ

**Is this an attack tool?**
No. Nothing here runs an attack, and no attack framework is used, forked or included. The
rules detect conditions and acts; the fixtures create deliberately weak but unreachable
resources in a test account; proof acts are plain scripted calls.

**What does it need?**
A Cortex Cloud tenant with the clouds concerned onboarded and their audit logs ingested.
Containment needs the automation integration for the cloud concerned (AWS, Azure or GCP), or for the identity provider;
without one, issues are still enriched and notified. AppSec, DSPM and identity findings
are used where the tenant has them and are not required.

**How fast does it detect?**
On the lab, the AWS bait raised a critical issue in 76 seconds and a call with an attack
framework's user agent raised one in about five minutes; the Azure and GCP bait raised
theirs 10 to 22 minutes after the use. How fast a given tenant detects
depends on its licence and configuration; that is measured during an engagement, not
published.

**Why hourly twins?**
A chain that runs in minutes should be met by checks that run often. The step-2 rules —
the ones that rate an estate HIGH — therefore run in two forms: as posture rules in the
compliance standard, and as Scheduled correlation rules over the inventory, every hour.

**Is the bait safe?**
It is an identity that can do nothing: on AWS a user with an explicit deny-all policy, on
Azure and GCP an identity with no role or permission at all. Its credential validates.
It is planted only with the account owner's agreement, its secret is never printed or
stored outside the cloud and the Terraform state, and its name and tags look ordinary so
an agent with read rights cannot tell what it has found. No bait is ever placed in a
public repository.

**Does it replace the Cortex default rules and attack paths?**
No. The defaults are mapped first; a new rule is written only where a step is not
covered or the existing rule cannot be counted. The register lists both.

**Does it duplicate the Cortex Analytics alerts?**
No. Every correlation rule was read against the Analytics alert reference, and a rule is
written only where the layer needs an issue a team can act on. The built-in alerts are
read by the assessment beside the layer's own.

**Why posture rules and joins rather than graph rules?**
Because everything in the layer is deployed and tested as code. Composite posture rules
and queries over the issues dataset can be built, counted and deployed by script.

**Does the response change anything on its own?**
No. Enrichment and notification run by themselves; containment runs only after a person
approves, and every action is reversible. A target is looked up before it is changed, and
a dry run that lists the calls without making them comes first. Proven on a test identity
in AWS, Azure and GCP and on a test person at an identity provider, and undone each time. The same holds for the allowlist: the playbook
can ask whether a known identity should be allowlisted, and adds one exact entry with an
expiry only after a person answers Yes. The bait is never offered.

**Is an AI model used?**
In one place, and never to detect or decide. After the enrichment, the tenant's built-in
model is given a one-line summary that the enrichment script wrote — fixed words and
validated values, no free text from the estate — and returns a verdict, reasons and next
checks. A second script checks the answer before it is shown, and the notification marks
it as advice. Escalation, the decision to notify, containment and the allowlist question
are fixed rules that run before the model is asked. The step can be switched off, and a
notification goes out without it when it fails.

**Does it use AI agents?**
Not yet. The attacker in scope is itself a model-driven tool that can choose names in the
estate, so anything that puts estate text in front of a defender's model is added slowly:
a read-only investigation agent is the next step under evaluation, with consequential
actions staying behind a person's approval.

**How is a rule called proven?**
Only when it has fired: on a deliberate act from an ingested account, or on its known-bad
fixture without flagging the known-good one. Until then it is counted and validated, and
the documents say exactly that.

**Can it be run on our estate?**
Yes, as part of an engagement: the rules deploy to any tenant, and the register is rebuilt
with your counts. Rule texts, rounds, fixtures, the bait and containment test kits and lab
output are not published.

**What is AOF?**
Agentic offensive frameworks: tools in which AI agents run an intrusion on their own — an
operator types a goal, and the agents search, act, record what they learn and try again.
2026 threat reports describe criminals using them against cloud estates; ARTEX is the one
most cited. This work uses the chain those reports describe and covers any framework that
follows it. The layer was named for ARTEX until December 2026.
