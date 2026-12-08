# cortex-dashboards — operational dashboards for Cortex Cloud, built and validated as code

> **Preview repository.** Dashboard catalogue, what each dashboard answers, and how they
> are built and validated. The dashboard JSON, generators,
> triage rules and validators are in the private repository — see
> [Getting the full tooling](#getting-the-full-tooling).

## The problem

A Cortex Cloud tenant collects everything needed to answer the questions a deployment
team is asked every week — *which accounts are not onboarded properly, and why? what
does the agent or the scanner cover? what are we paying to ingest, and what could stop?
is the estate tagged to our standard?* — but the answers sit across `asset_inventory`,
`cloud_health_auditing`, `cloud_audit_logs`, the licence meter and the endpoints table,
and the console shows them one object at a time.

Dashboards are the natural answer, and they are fragile to build by hand. The import
dialog reports a bare "template import error" for a dozen different faults; a widget
query that works in the query builder can fail inside a dashboard; and the same rule (is
this health event a permissions problem?) ends up pasted, slightly differently, into
twenty widgets.

## What this is

**Fifteen dashboards (207 widgets)** for Cortex Cloud deployment, onboarding, coverage,
log cost and governance work, plus the tooling that builds and checks them:

| Area | Dashboards | Answers |
|---|---|---|
| Onboarding and health | Environment Security Status · Onboarding Readiness · Protect/Scan Overview | Which environments have a problem (one status per account), what exactly to fix (missing IAM actions, scanner root causes by region, silent accounts), and what Cortex protects, scans or misses per asset |
| Migration | PC vs CC Onboarding Comparison | What Prisma Cloud had onboarded and scanning against what Cortex Cloud now covers, per account and workload family, with errors triaged by owner |
| Log cost | Log Ingestion Analysis (AWS, Azure, GCP; two variants each) · Logging Hygiene (AWS, Azure, GCP) | What each audit-log feed ingests and costs per day, which log types can stop being sent and where to filter; logging that is delivered twice or set up wrong |
| Governance | Cloud Tagging Compliance | Mandatory tag coverage and compliance estate-wide, value quality, and the same tag written under several spellings — parameterised by the organisation's tagging standard |
| Change | Compute Deployment Anomaly Monitoring | Compute that appeared in the estate, rather than its current state |

The full list, widget counts and what each widget answers are in
[docs/CATALOGUE.md](docs/CATALOGUE.md).

### Community dashboards — free, already public

Earlier dashboards by the same author are published in the Palo Alto Networks community
repository [PaloAltoNetworks/cortex-dashboards](https://github.com/PaloAltoNetworks/cortex-dashboards)
and are free to use: Runtime Workload Protection/Scan Status, Container/VM Image
Protection/Scan Status, SecOps Issues Analysis (with and without an asset-group filter),
Cloud Health Ingestion/Scan Status, AppSec Findings, Network Flows Connections Analysis
and AWS VPC Network Flows Analysis. The private set builds on them: Environment Security
Status and Protect/Scan Overview supersede the three status dashboards.

## How they are built

```mermaid
flowchart LR
    G[Generator<br/>per dashboard] --> J[dashboard.json]
    TR[Triage rules<br/>one file] -->|generated blocks| J
    P[Profile<br/>e.g. tagging standard] --> G
    J --> V[Validator<br/>parse + dry-run every widget<br/>through the XQL public API]
    V -->|all pass| I[Import / update in place<br/>dashboards public API]
    ID[global_id registry] --> I
    I --> T[(Tenant)]
```

- **Generated, not hand-edited.** Each dashboard's JSON comes from a generator or a
  recorded change script, so a fix is made once and re-applied to every variant.
- **One copy of every shared rule.** The health-event triage rules (customer, support or
  noise; is this a permissions problem?) live in one file and are written
  into every widget that needs them between marker comments. A check mode fails if any
  dashboard carries an out-of-date copy, so the status scorecard and the readiness page
  cannot disagree about an event.
- **Validated before import.** Every widget is parse-checked and run through the XQL
  public API on a lab tenant before the file goes near the import dialog.
- **Imported by API, updated in place.** A pinned `global_id` per dashboard means a
  re-import replaces the tenant copy rather than adding a duplicate.
- **Parameterised where an organisation differs.** The tagging dashboard takes the
  organisation's standard (logical tags, accepted spellings, allowed values) as a
  profile; profiles never overwrite one another, so a client standard can be reviewed
  beside the generic one on the same tenant.

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Measured, not assumed

The dashboards are written from what the tenant data contains, measured on lab tenants
(October–November 2026) and on client tenants during engagements:

- which `cloud_health_auditing` classifications mean a problem and which are hourly
  per-API noise (discovery errors are counted as **distinct messages** for that reason);
- which VM creation timestamps each cloud actually populates (the anomaly dashboard
  uses first-observed time where a creation time is not reliable);
- how much of each audit-log feed each log type contributes, from the licence meter
  rather than from event counts;
- which XQL constructs a dashboard widget refuses that the query builder accepts.

The lessons are in [docs/FAQ.md](docs/FAQ.md).

## Documentation

| Document | What it covers |
|---|---|
| [docs/CATALOGUE.md](docs/CATALOGUE.md) | Every dashboard: purpose, data sources, widgets, filters |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Generators, shared triage rules, profiles, validation and import |
| [docs/FAQ.md](docs/FAQ.md) | Requirements, tenant versions, customisation, what is and is not included |

---

## Getting the full tooling

This tooling was built in the course of Palo Alto Networks Professional Services
engagements and is made available to organisations working with me on a Cortex Cloud
deployment or migration. See [ACCESS.md](../ACCESS.md).

## Related previews

| Repo | What it is |
|---|---|
| [rql2xql-preview](https://github.com/neocortex-security/cortex-security-automation/tree/main/rql2xql-preview) | Prisma Cloud RQL → Cortex Cloud XQL translator with live validation |
| [cspm-rules-manager-preview](https://github.com/neocortex-security/cortex-security-automation/tree/main/cspm-rules-manager-preview) | One CLI for Prisma policies, Cortex posture and correlation rules, allowlists, exceptions and AppSec rules |
| [cspm-rules-preview](https://github.com/neocortex-security/cortex-security-automation/tree/main/cspm-rules-preview) | Consolidated, validated and parameterised CSPM rule library for Cortex Cloud, with tested IaC rules linked to it |
| [cortex-cloud-terraform-preview](https://github.com/neocortex-security/cortex-security-automation/tree/main/cortex-cloud-terraform-preview) | Provisions the managed security service framework for a Cortex Cloud tenant, as code |
| [prisma-asset-reporter-preview](https://github.com/neocortex-security/cortex-security-automation/tree/main/prisma-asset-reporter-preview) | Per-asset compliance findings and vulnerabilities from Prisma Cloud, cross-cloud, by asset type or custom RQL |
| [cortexcloud-sentinel-preview](https://github.com/neocortex-security/cortex-security-automation/tree/main/cortexcloud-sentinel-preview) | Cortex Cloud in your SIEM: Microsoft Sentinel solution and its AWS OpenSearch + Grafana counterpart |
| [cortex-dashboards-preview](https://github.com/neocortex-security/cortex-security-automation/tree/main/cortex-dashboards-preview) | Operational dashboards for Cortex Cloud onboarding, coverage, log cost and governance, built and validated as code |
| [cortex-aof-defense-preview](https://github.com/neocortex-security/cortex-security-automation/tree/main/cortex-aof-defense-preview) | AOF Defense Layer: detection layer, risk register and chain assessment against AI-agent cloud attacks on Cortex Cloud |

---

*Palo Alto Networks, Prisma Cloud, Cortex, Cortex Cloud, Cortex XDR and Cortex XSIAM are
trademarks of Palo Alto Networks, Inc. This is not an official Palo Alto Networks project.
Figures quoted describe specific engagements at the dates given.*
