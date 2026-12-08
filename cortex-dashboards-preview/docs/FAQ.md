# FAQ

**Which Cortex Cloud version do these need?**
Cortex Cloud 2.2 or later; built and validated on 2.2 and 2.3 tenants. The log-cost
dashboards need the cloud audit-log feed onboarded for the cloud concerned.

**Do they work on any tenant, or only the ones they were built on?**
Any tenant. The queries read standard datasets and fields; nothing is hard-coded to a
tenant. Drill-down links use a placeholder host that is set to the tenant's URL at import.

**How is a dashboard installed?**
Through the dashboards public API with the included client (validate, then insert), or
through the console's Dashboard Manager import. The API route updates an existing copy in
place; the console route adds a new one.

**Can the thresholds and rules be changed?**
Yes — in the generator or the triage rules file, then regenerate and re-import. Widgets
are not edited in the console, because the next regeneration would overwrite the change.

**Is the tagging standard configurable?**
Yes: the mandatory tags, the key spellings that satisfy each and the allowed values are a
profile. An organisation's profile is written with it during an engagement.

**What do the log-cost figures rest on?**
GB per day comes from the tenant's licence meter, not from event counts. Shares by log
type, service, account and event come from the raw log (v1: the full window; v2: a short
sample). Cost estimates in the hygiene dashboards state their assumed unit price in the
widget title.

**Are the community dashboards the same as these?**
No. The community dashboards in
[PaloAltoNetworks/cortex-dashboards](https://github.com/PaloAltoNetworks/cortex-dashboards)
are earlier, free and stand alone. Environment Security Status and Protect/Scan Overview
supersede the three status dashboards there; the rest of the private set has no community
equivalent.

**What is not included?**
Organisation-specific variants and profiles, and any screenshot or export taken from a
client tenant.
