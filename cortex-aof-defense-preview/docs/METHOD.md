# Method — summary

Every rule and every cloud goes through the same stages; none is skipped because a result
looks obvious.

| Stage | What happens |
|---|---|
| Read | Primary threat reports are read for what they state, and what they do not |
| Map | Library rules, Cortex default rules, Cortex Analytics alerts and attack paths are mapped to the chain first; a new rule is written only where nothing covers a step |
| Measure | Before a rule is written, the tenant is measured: which asset types and logs it holds, and what a record looks like |
| Write and count | Each candidate is counted on lab tenants; every zero is paired with a control that shows the data exists, so "no findings" and "no data" cannot be confused |
| Validate and deploy | Posture rules pass the Cortex rule API before deployment into one compliance standard; correlation rules are deployed with [cspm-rules-manager](../../cspm-rules-manager-preview/) |
| Prove | Terraform fixtures create a known-bad and a known-good resource per rule in a test account; a rule is proven only when it flags the first and not the second |
| Report | The risk register and the chain assessment are rebuilt by script from the same rule files, never edited by hand |

Every claim carries a mark — **measured**, **read**, **judgment** or **built** (written,
not yet run) — so a reader can tell a count from an opinion.
