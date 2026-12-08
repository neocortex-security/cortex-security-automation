# Dashboard catalogue

Fifteen dashboards, 207 widgets, as of December 2026. Widget counts are for the generic
variant of each dashboard. Every widget carries a description saying what it shows and
which widget to read next; the page order is the same everywhere — KPIs, then charts,
then the tables you work from once a chart has told you where to look.

| Dashboard | Widgets | Data sources |
|---|---|---|
| CNAPP - Environment Security Status | 19 | `cloud_health_auditing`, `asset_inventory`, asset groups |
| CNAPP - Protect/Scan Overview | 9 | `asset_inventory`, `endpoints`, asset groups |
| CNAPP - Onboarding Readiness | 28 | `cloud_health_auditing`, `asset_inventory` |
| CNAPP - PC vs CC Onboarding Comparison | 15 | lookup dataset from a Prisma Cloud accounts report, `cloud_health_auditing`, `asset_inventory`, `endpoints` |
| CNAPP - Cloud Tagging Compliance | 16 | `asset_inventory` |
| CORTEX - Compute Deployment Anomaly Monitoring | 5 | `asset_inventory` |
| CORTEX - AWS / Azure / GCP Log Ingestion Analysis | 14 / 11 / 13 | `cloud_audit_logs`, raw cloud logs, licence metrics (`metrics_source`) |
| CORTEX - AWS / Azure / GCP Log Ingestion Analysis v2 | 13 / 12 / 13 | as above, from a short raw-log sample |
| CORTEX - AWS / Azure / GCP Logging Hygiene | 16 / 12 / 11 | `asset_inventory`, `cloud_audit_logs`, licence metrics |

---

## Onboarding and health

### CNAPP - Environment Security Status

The executive view: one row per onboarded environment (AWS account, Azure subscription,
GCP project, OCI compartment, on-premises) with a status and the reason for it.

| Status | When |
|---|---|
| `1-CRITICAL` | a permission problem: an action, role or policy not granted, or a service control policy denial |
| `2-ATTENTION` | a scanner module failed (agentless disk scanning, DSPM, registry, serverless, Kubernetes) |
| `3-REVIEW` | only discovery errors, warnings or unsupported resources |
| `4-OK` | everything else |

A second ladder rates each **capability** of each account — blocked by permissions,
failing, degraded, erroring, review, healthy, or no success seen in the window — so a
connector that has never once succeeded is not mistaken for a healthy one.

Widgets: three headline KPIs; accounts by status and by cloud; issues by capability;
onboarding state by account and capability; the scorecard; top error and warning
messages; what Cortex cannot scan, and why.

It replaced three earlier dashboards (runtime status, image status, cloud health) with
widgets driven by two shared queries.

### CNAPP - Onboarding Readiness

The operator companion. Where Environment Security Status says *which* environments
have a problem, this says *what to fix*:

- connectors missing **which exact IAM actions or roles**, and whether the role was
  deployed incomplete or the onboarding template is behind the current release;
- scanner failures grouped by **root-cause text and region**;
- discovery errors split into **noise** (one identical message in every account — a
  service not enabled, a regional API) and **real** per-resource errors, with the API
  service behind each;
- AWS services whose ingestion a service control policy blocks;
- what is new in the last 48 hours, the daily trend, and accounts that have gone
  **silent** (connector removed but the account still in inventory);
- every health event triaged to an **owner** — customer, support or noise, or
  flagged for review — with a fix list per connector.

### CNAPP - Protect/Scan Overview

Per-asset protection and scan coverage for runtime workloads (VMs, Kubernetes clusters,
serverless functions, container instances) and images (VM images, container images,
registries): **Protected** by an agent, **Scanned** agentlessly, **Not covered**, or
**Excluded**, by family and per asset, with coverage percentages.

### CNAPP - PC vs CC Onboarding Comparison

For migrations. Side by side, per account and workload family: what Prisma Cloud had
onboarded and scanning against what Cortex Cloud has discovered and covers.

- Prisma accounts not yet in Cortex, and Cortex accounts the Prisma report does not know.
- Resource counts on both sides with the delta, and where Cortex sees fewer resources.
- Prisma per-module onboarding errors next to the Cortex health state of the same account.
- Agentless VM scanning on both sides.
- Cortex health errors triaged by owner.

The Prisma side is loaded into a Cortex lookup dataset from the accounts report of
[prisma_asset_reporter](../../prisma-asset-reporter-preview/) by a small sync script.

## Log cost

### CORTEX - Log Ingestion Analysis (AWS, Azure, GCP)

One dashboard per cloud, answering three questions in page order:

1. **What is ingested** — volume per log type, then by service, account / subscription /
   project, region, identity type and event name.
2. **What it costs** — GB per day from the licence meter, and GB per month saved for
   each candidate change.
3. **What can stop being sent** — a recommendation per log type, and where the filter
   has to be applied (at source, in a Data Pipeline, or not at all).

The first two widgets are written to be read on their own: the conclusion table and a
headline of GB per day now, the removable share, and after.

**v1** scans the full window. **v2** reads volumes from the licence meter and takes
shares from a short raw-log sample (five minutes for AWS and GCP, 24 hours for Azure),
for feeds too large to scan in a widget's time limit.

### CORTEX - Logging Hygiene (AWS, Azure, GCP)

Audit logging that is **delivered twice or configured wrongly** — removed before any
ingestion trade-off, because a duplicate copy carries no detection value.

| Cloud | Findings |
|---|---|
| AWS | an extra global-event trail beside the organisation trail; a redundant multi-region account trail; global-service events on a single-region trail; log-file validation disabled — with a cost estimate per account and a residual check that the paid-copy charge does go to zero |
| Azure | subscriptions with more than one Cortex Event Hub namespace; resources with two or more diagnostic settings; Log Analytics workspace sprawl — with a cost estimate |
| GCP | projects with more than one Cortex audit-log sink; custom sinks exporting audit logs; Data Access audit logging enabled (the Cloud Logging cost driver, and a detection decision) |

## Governance

### CNAPP - Cloud Tagging Compliance

Mandatory tag and label compliance across the estate in one query, so the posture is
visible before any per-asset-type tagging rule is deployed — and so the conversation
about which keys are mandatory starts from what the estate actually carries.

- coverage (is tagging happening at all) separately from compliance (is the standard met);
- which mandatory tags are missing, on which asset types and accounts;
- value conformance against allowed values, values in use, and the same value written
  more than one way;
- the same logical tag written under several key spellings — which silently halves every
  other number;
- a fix list, and the asset types left out of scope with the reason.

The standard is a **profile**: logical tags, the spellings that satisfy each, and the
allowed values. Key matching is case-insensitive; placeholder values (`tbd`, `n/a`,
`none`, ...) do not count as compliant.

The dashboard measures the same controls as the tagging and naming family of the
[cspm-rules](../../cspm-rules-preview/) library, which checks them one asset type at a time.

## Change

### CORTEX - Compute Deployment Anomaly Monitoring

Compute that **appeared** in the estate, rather than its current state: new VM instances
and new compute resources by day and in the last seven days, and how far each cloud's
creation timestamp can be relied on. For an alert rather than a view, a companion
correlation rule fires on genuine Azure VM creation (a create, not every write to a VM)
within minutes of the call.
