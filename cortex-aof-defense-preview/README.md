# cortex-aof-defense — the AOF Defense Layer: detection and a risk register against AI-agent cloud attacks, on Cortex Cloud

> **Preview repository.** Goal, attack chains, method and a summary of the rules and of
> where the work stands. Rule texts, round files, fixtures, the register
> and the assessment automation are in the private repository — see
> [Getting the full tooling](#getting-the-full-tooling).
>
> **Status: work in progress.** Rules are written, counted, validated and live on a lab
> tenant; none has yet been proven on a known-bad fixture or a deliberate act. See
> [docs/STATUS.md](docs/STATUS.md).

## The problem

Autonomous offensive frameworks (AOF) are open-source toolkits in which AI agents run
an intrusion on their own. Published threat intelligence in 2026 (Unit 42, Google Threat
Intelligence and Mandiant, Check Point Research, Amazon Threat Intelligence) describes
criminals using them, ARTEX the most cited, against cloud estates: the agent finds an
exposed entry point, harvests a credential from readable configuration, validates it,
and moves through the estate in minutes rather than days.

Posture tools already list misconfigurations by the thousand. What they do not say is
which of them sit on such a path, or which act in the audit log would give the agent
away while it is still profiling the credential it found.

## What this is

The defensive counterpart, on Cortex Cloud — the **AOF Defense Layer**:

- **a detection layer** — posture rules (on `asset_inventory`) that find the conditions
  an agent could use, and correlation rules (on `cloud_audit_logs`) that find the acts;
- **a risk register** — every rule tied to a step of a credential-led attack chain, with
  its counts on the lab, its limits, its ATT&CK technique and its remediation, so a
  finding reads as part of a path rather than as one more misconfiguration;
- **a chain assessment** — a script, two playbooks (on demand and daily) and a dashboard
  that read the layer's findings and alerts per cloud, rate the estate, and notify by
  e-mail, Teams or Slack.

Scope is deliberately narrow: detection only (remediation text travels with each rule,
automated remediation is out of scope), rules written directly in XQL, one chain per
cloud — AWS, Azure and GCP.

## The chain

Six steps after entry, worked per cloud:

| Step | Attacker action | What the rules look for |
|---|---|---|
| 1 | Reach an unauthenticated entry point | Function URLs, APIs, HTTP triggers or services with no authorisation |
| 2 | Harvest a credential from readable configuration | Secret-like values in function settings, task definitions, stack parameters, parameter stores, VM disks |
| 3 | Validate and profile the credential | An act, not a condition: probing calls, attack-framework user agents, bursts of chain acts |
| 4 | Use a long-lived credential from outside | Active long-lived keys and client secrets; key use from an address; secret sign-ins |
| 5 | Cross a trust boundary | Trust to other accounts or federated identities without scoping |
| 6 | Escalate through workload roles | Pass-role on everything, administrative roles held by workload identities |

Composite rules join two steps on one identity — for example an active key on a user
who also holds administrator rights — because a path is more useful than two findings.
A speed rule watches for several kinds of chain act by one identity in a short time,
which is how an agent differs from a person. Cortex graph rules have no API, so paths
are built as joins inside one rule or over the issues dataset, which keeps them
deployable and testable as code.

Rules by step: [docs/CHAINS.md](docs/CHAINS.md).

## How it is done

The same loop for every rule and every cloud, with nothing skipped because a result
looks obvious:

```mermaid
flowchart LR
    A[Read the sources<br/>primary reports] --> B[Map what exists<br/>library · defaults · Analytics · deployed rules]
    B --> C[Presence round<br/>what the tenant holds]
    C --> D[Write candidates]
    D --> E[Count round<br/>canary + control arms]
    E --> F[Tighten · record finding]
    F --> E
    F --> G[Rule API validator]
    G --> H[Deploy<br/>posture standard · correlation rules]
    G --> I[Fixtures<br/>known-bad + known-good]
    H --> J[Register and assessment<br/>rebuilt by script]
    I --> J
```

Every claim carries a mark — **measured** (a count or run on a tenant), **read** (a named
source), **judgment**, or **built** (written, not yet run) — and the register says which.
A rule is not called proven until it has fired on a fixture or a deliberate act.

Method: [docs/METHOD.md](docs/METHOD.md).

## Where it stands (8 December 2026)

| | AWS | Azure | GCP |
|---|---|---|---|
| Posture rules deployed on the lab production tenant | 12 | 12 (1 more written) | 8 |
| Correlation rules live on the lab production tenant | 6 (3 Real Time) | 8 (1 Real Time) | 6 (2 Real Time) |
| Step-3 (probing) signals | DryRun from an address; framework user agent; long-lived key checking its identity from the internet | failed ARM operations; repeated deployment validation; framework user agent | denied operations; key use from an address; framework user agent |
| Fixtures | written, not applied | written, not applied | written, not applied |
| Proven on a known-bad fixture or deliberate act | none yet | none yet | none yet |

The chain assessment (46 posture checks and 20 alert sources) is deployed on both lab
tenants. Summary: [docs/STATUS.md](docs/STATUS.md).

## Documentation

| Document | What it covers |
|---|---|
| [docs/CHAINS.md](docs/CHAINS.md) | Summary of the chain and the rules on each step |
| [docs/METHOD.md](docs/METHOD.md) | Summary of the stages every rule goes through |
| [docs/STATUS.md](docs/STATUS.md) | Summary: success criteria, what is in place, what is next |
| [docs/FAQ.md](docs/FAQ.md) | Scope, prerequisites, overlap with Cortex Analytics, licensing, what is not included |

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
Figures quoted describe lab tenants at the dates given. MITRE ATT&CK is a registered
trademark of The MITRE Corporation.*
