# cortex-aof-defense — the AOF Defense Layer: detection and a risk register against AI-agent cloud attacks, on Cortex Cloud

> **Preview repository.** Goal, attack chains, method and a summary of the rules and of
> where the work stands. Rule texts, round files, fixtures, the bait kit, the register,
> the assessment and response automation and the deployment guide are in the private
> repository — see [Getting the full tooling](#getting-the-full-tooling).
>
> **Status: work in progress.** The layer is live on two lab tenants. On AWS, a probing
> call raised an issue in 5 minutes and the bait credential raised a critical issue in
> 76 seconds; the response now runs on every issue of the lab development tenant and mails
> an enriched report with an AI triage note. No rule has yet been proven on a purpose-built
> fixture, and nothing has yet been proven on Azure or GCP. See
> [docs/STATUS.md](docs/STATUS.md), or the whole solution on one page:
> [docs/SUMMARY.md](docs/SUMMARY.md).

## The problem

Agentic offensive frameworks (AOF) are tools in which AI agents run an intrusion on
their own: an operator types a goal, and the agents search, act, record what they learn
and try again until it is met. Published threat intelligence in 2026 (Unit 42, Google Threat
Intelligence and Mandiant, Check Point Research, Amazon Threat Intelligence) describes
criminals using them, ARTEX the most cited, against cloud estates: the agent finds an
exposed entry point, harvests a credential from readable configuration, validates it,
and moves through the estate in minutes rather than days.

Posture tools already list misconfigurations by the thousand. What they do not say is
which of them sit on such a path, or which act in the audit log would give the agent
away while it is still profiling the credential it found.

## What this is

The defensive counterpart, on Cortex Cloud — the **AOF Defense Layer**:

| Part | What it does |
|---|---|
| **Map** | Posture rules (on `asset_inventory`) in one compliance standard, one control per attack step: what an agent could find and use |
| **Map, hourly** | The step-2 rules again as hourly correlation rules over the inventory ("hourly twins"), so the exposures an agent would use first are checked often |
| **Detect** | Correlation rules on the cloud audit log: probing, framework user agents, failure patterns, and a speed rule for several kinds of chain act by one identity |
| **Bait** | A planted credential that can do nothing, in the places the step-2 rules look, and a critical Real Time rule on its first use |
| **Assess** | A script, on-demand and daily playbooks and a dashboard that rate each cloud and notify by e-mail, Teams or Slack |
| **Respond** | A playbook on every AOF issue: an enriched report at once (who read the bait, what the identity did, whether the platform's inventory knows it, whether the source address is a known platform's), an AI triage note as advice, and reversible containment or an allowlist entry only after a person approves |
| **Record** | A risk register per cloud — every rule tied to a step, with lab counts, limits, ATT&CK technique and remediation — rebuilt by script |

Scope is deliberately narrow: detection and a human-approved response (nothing is
changed in an estate without a person saying yes), rules written as deterministic XQL with
no model in the detection path, one chain per cloud — AWS, Azure and GCP. A language model
is used in one place, the notification: it reads a validated one-line summary and adds a
verdict and next checks for the reader. No decision reads its answer.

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
which is how an agent differs from a person; its threshold was set by measurement, so that
the lab baseline is zero. The bait comes first, because it depends on nothing the attacker
controls — only on the agent reading configuration and trying what it finds. Paths are
built as joins inside one rule or over the issues dataset, which keeps them deployable and
testable as code.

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
    G --> H[Deploy<br/>posture standard · hourly twins<br/>correlation rules · bait]
    G --> I[Fixtures<br/>known-bad + known-good]
    H --> K[Prove by a deliberate act<br/>bait use · probing call]
    H --> J[Register · assessment · response<br/>rebuilt by script]
    I --> J
    K --> J
```

Every claim carries a mark — **measured** (a count or run on a tenant), **read** (a named
source), **judgment**, or **built** (written, not yet run) — and the register says which.
A rule is not called proven until it has fired on a fixture or a deliberate act.

Method: [docs/METHOD.md](docs/METHOD.md).

## Where it stands (16 December 2026)

| | AWS | Azure | GCP |
|---|---|---|---|
| Posture rules, lab production tenant | 12 | 12 | 8 |
| Hourly twins of the step-2 rules, both lab tenants | 4 | 2 | 1 |
| Correlation rules, lab production tenant (Real Time) | 7 (4) incl. the tripwire | 9 (1) | 7 (2) |
| Correlation rules, lab development tenant | 7, Scheduled | 9, Scheduled | 7, Scheduled |
| Proven by a deliberate act | framework user agent: issue in 5 min 10 s; bait key: critical issue in 76 s (Real Time), and on the Scheduled tenant on fresh calls | not yet | not yet |
| Fixtures | written, not applied | written, not applied | written, not applied |

The hourly twins raised 13 issues at their first run. The chain assessment (46 checks and
23 alert sources) is deployed on both lab tenants. On the lab development tenant the
response runs on every AOF issue: enrichment, an AI triage note, and the report by e-mail
within minutes. Summary: [docs/STATUS.md](docs/STATUS.md).

## Documentation

| Document | What it covers |
|---|---|
| [docs/SUMMARY.md](docs/SUMMARY.md) | The whole solution on one page: the parts, the rules it is built on, what is measured, what is not yet shown |
| [docs/CHAINS.md](docs/CHAINS.md) | Summary of the chain, the rules on each step, the speed rule, the hourly twins and the bait |
| [docs/METHOD.md](docs/METHOD.md) | Summary of the stages every rule goes through, and the design decisions measured on the way |
| [docs/RESPONSE.md](docs/RESPONSE.md) | What happens after an AOF issue: the enriched report, escalation, the AI triage note, notification, approval-gated containment and allowlisting |
| [docs/STATUS.md](docs/STATUS.md) | Summary: success criteria, what has been proven, what is next |
| [docs/FAQ.md](docs/FAQ.md) | Scope, prerequisites, overlap with Cortex Analytics, detection speed, the bait, what is not included |

The private repository also holds the full design document (the reason behind each
decision, with diagrams and the generated rule catalogue) and a step-by-step deployment
guide with an acceptance list and troubleshooting.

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
