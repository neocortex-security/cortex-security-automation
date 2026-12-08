# FAQ

**Is this an attack tool?**
No. Nothing here runs an attack. The rules detect conditions and acts; the fixtures create
deliberately weak but unreachable resources in a test account so the rules can be shown
to fire.

**What does it need?**
A Cortex Cloud tenant with the clouds concerned onboarded and their audit logs ingested.
Real Time correlation rules need the matching licence; without it the same rules run
Scheduled, hourly.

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

**How is a rule called proven?**
Only when it has flagged its known-bad fixture and collected, without flagging, its
known-good one. Until then it is counted and validated, and the documents say exactly that.

**Can it be run on our estate?**
Yes, as part of an engagement: the rules deploy to any tenant, and the register is rebuilt
with your counts. Rule texts, rounds, fixtures and lab output are not published.

**What is AOF?**
Autonomous offensive frameworks: open-source toolkits in which AI agents carry out
penetration tests on their own. 2026 threat reports describe criminals using them against
cloud estates; ARTEX is the one most cited. This work uses the chain those reports
describe; it does not use or include any framework. The layer was named for ARTEX until
December 2026 and covers any framework that follows the same chain.
