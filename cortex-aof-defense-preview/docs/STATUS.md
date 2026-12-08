# Status — summary, 8 December 2026

**Work in progress.** The layer is built, validated and live on a lab tenant for AWS,
Azure and GCP. No rule has yet been proven on a known-bad fixture or a deliberate act.

## Success criteria

| Criterion | State |
|---|---|
| Every rule fires on a known-bad resource and stays silent on a known-good one | fixtures written, not yet applied |
| Probing a test credential raises an alert within minutes | first attempt void; to repeat |
| An independent tool agrees on the fixture resources | waits for the fixtures |
| The register states rules, lab counts, limits and remediation per risk | built for all three clouds; proof sheets empty |

## What is in place

- 32 posture rules in one compliance standard and 20 correlation rules on the lab
  production tenant.
- The chain assessment (script, playbooks, dashboard, notifications) on both lab tenants.
- Each correlation rule was checked against Cortex's own Analytics alerts; none
  duplicates a built-in that can raise an issue.

## Next

- Apply the fixtures in a test account and repeat the probing test.
- Tripwires: bait credentials that alert on first use.
- Comparison with an independent tool.
