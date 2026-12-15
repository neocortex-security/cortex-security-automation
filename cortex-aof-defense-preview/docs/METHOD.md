# Method — summary

Every rule and every cloud goes through the same stages; none is skipped because a result
looks obvious.

| Stage | What happens |
|---|---|
| Read | Primary threat reports are read for what they state, and what they do not |
| Map | Library rules, Cortex default rules, Cortex Analytics alerts and attack paths are mapped to the chain first; a new rule is written only where nothing covers a step |
| Measure | Before a rule is written, the tenant is measured: which asset types and logs it holds, and what a record looks like |
| Write and count | Each candidate is counted on lab tenants; every zero is paired with a control that shows the data exists, so "no findings" and "no data" cannot be confused |
| Baseline | An act rule is admitted only with a quiet baseline, so an alert means something |
| Validate and deploy | Posture rules pass the Cortex rule API before deployment into one compliance standard; correlation rules are deployed with [cspm-rules-manager](../../cspm-rules-manager-preview/) |
| Prove | A deliberate act (a bait key used, a call with a framework user agent) from an account the tenant ingests; Terraform fixtures with a known-bad and a known-good resource per rule |
| Report | The risk register, the assessment, the response playbook and the documentation's rule catalogue are rebuilt by script from the same rule files, never edited by hand |

Every claim carries a mark — **measured**, **read**, **judgment** or **built** (written,
not yet run) — so a reader can tell a count from an opinion. A rule is not called proven
until it has fired.

## Decisions measured on the way

| Decision | Why |
|---|---|
| Conditions and acts are kept apart | A posture finding says what could happen; an audit-log alert says what is happening. They are read, rated and answered differently |
| Deterministic XQL, no model in the detection path | Every alert can be explained from its rule text |
| Known-good callers allowlisted by exact value, in lookups, with expiry | Broad patterns hide attackers; platform identities are listed by name |
| Every correlation rule outputs the cloud account | So each issue carries the account and the platform can group issues into one case |
| A Real Time rule is written in one particular form | A first tripwire rule matched as a query and never fired in Real Time; rewritten with one extraction per stage, an anchored regular expression and no `or`, it fired within a minute. New Real Time rules are tested with a real event, not only as a query |
| Busy signals are aggregated and suppressed | A per-event rule on a busy signal raised one issue per event; one row per key and address, with suppression per identity, brought it to a handful a day |
| A detection that depends on a log feed needs a check that the feed is alive | On the lab, a change in a cloud account stopped the tenant reading its audit log for a night; every rule on that account was blind until it was found |
