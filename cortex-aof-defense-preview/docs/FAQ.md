# FAQ

**Is this an attack tool?**
No. Nothing here runs an attack, and no attack framework is used, forked or included. The
rules detect conditions and acts; the fixtures create deliberately weak but unreachable
resources in a test account; proof acts are plain scripted calls.

**What does it need?**
A Cortex Cloud tenant with the clouds concerned onboarded and their audit logs ingested.
Real Time correlation rules need the matching licence; without it the same rules run
Scheduled, every 10 minutes or hourly. Containment needs an AWS automation integration;
without one, issues are still enriched and notified. AppSec, DSPM and identity findings
are used where the tenant has them and are not required.

**How fast does it detect?**
On the lab, the bait in 76 seconds and a framework user agent in about five minutes on a
Real Time tenant. Other acts within the hour. New step-2 conditions at the next hourly
run, through the hourly twins.

**Why hourly twins?**
Measured on the lab: issues of custom posture rules are raised in one window a day,
although the inventory takes most new resources within hours. A chain that runs in
minutes cannot wait a day. A Scheduled correlation rule over the inventory runs every
hour, so the step-2 rules — the ones that rate an estate HIGH — run in both forms.

**Is the bait safe?**
It is an identity with an explicit deny-all policy: its key validates and can do nothing.
It is planted only with the account owner's agreement, its secret is never printed or
stored outside the cloud and the Terraform state, and its name and tags look ordinary so
an agent with read rights cannot tell what it has found. No bait is ever placed in a
public repository.

**Does it replace the Cortex default rules and attack paths?**
No. The defaults are mapped first; a new rule is written only where a step is not
covered or the existing rule cannot be counted. The register lists both.

**Does it duplicate the Cortex Analytics alerts?**
No. Every correlation rule was read against the Analytics alert reference. Four have a
built-in on the same idea, but those built-ins are rated Informational, and an
Informational alert never raises an issue, so they cannot be acted on. Built-ins rated
Low or above are read by the assessment beside the layer's own alerts.

**Why posture rules and joins rather than graph rules?**
Cortex graph rules cannot be created through an API, so they cannot be deployed or tested
as code. Composite posture rules and queries over the issues dataset can.

**Does the response change anything on its own?**
No. Enrichment and notification run by themselves; containment runs only after a person
approves, and every action is reversible.

**How is a rule called proven?**
Only when it has fired: on a deliberate act from an ingested account, or on its known-bad
fixture without flagging the known-good one. Until then it is counted and validated, and
the documents say exactly that.

**Can it be run on our estate?**
Yes, as part of an engagement: the rules deploy to any tenant, and the register is rebuilt
with your counts. Rule texts, rounds, fixtures, the bait kit and lab output are not
published.

**What is AOF?**
Agentic offensive frameworks: tools in which AI agents run an intrusion on their own — an
operator types a goal, and the agents search, act, record what they learn and try again.
2026 threat reports describe criminals using them against cloud estates; ARTEX is the one
most cited. This work uses the chain those reports describe and covers any framework that
follows it. The layer was named for ARTEX until December 2026.
