# Cortex Cloud migration and integration tooling — previews

Eight tools built over several Prisma Cloud → Cortex Cloud migrations and Cortex Cloud
deployments, each with a public preview here and the source, binaries and delivery
documentation in a private repository.

> **What a preview is.** Enough to judge the tool — what it does, how it works, what it
> measured — and nothing that would let you rebuild it. Every preview has a README,
> an architecture page, a proof document with dated figures, sanitised sample output
> and an FAQ. None has source.


> **Access.** This tooling was built in the course of Palo Alto Networks Professional
> Services engagements and is made available to organisations working with me on a
> Cortex Cloud deployment or migration — see [ACCESS.md](ACCESS.md).

## The tools

| Tool | One line | Stage |
|---|---|---|
| [**rql2xql**](rql2xql-preview/) | Translates Prisma Cloud RQL policies to Cortex Cloud XQL and **validates every translation against live tenants** — populations, not counts — with every disagreement classified | 2.32.x, production on <<N>> client corpora |
| [**cspm-rules-manager**](cspm-rules-manager-preview/) | One binary to export, create, update and map Prisma policies, Cortex posture rules, correlation rules, custom compliance standards and AppSec IaC rules from reviewed workbooks; manages the allowlist that correlation rules read; carries alert exceptions over to issue exceptions; creates and links custom IaC rules; proposes a standard's rule-to-control mapping, creates the policy and assessment profile that make it report, and rebuilds it on another tenant | 1.2.10 |
| [**cspm-rules**](cspm-rules-preview/) | A consolidated, validated library of Cortex Cloud posture rules — the long tail of custom controls that default rule sets do not cover. Parameterised, so one library deploys with each organisation's own values, with 354 tested IaC rules for the same controls at build time, linked to their posture rules | 1,223 rules |
| [**cortex-cloud-terraform**](cortex-cloud-terraform-preview/) | Provisions the managed security service framework for a Cortex Cloud tenant, as code: onboarding, asset groups, standards, rules, exceptions, integrations — idempotent, with drift detection | v3.3 |
| [**prisma_asset_reporter**](prisma-asset-reporter-preview/) | Per-asset compliance findings and vulnerabilities from Prisma Cloud across 13 asset types and every cloud, at scale, exported anywhere Polars can write | v1.3 |
| [**cortexcloud-sentinel**](cortexcloud-sentinel-preview/) | Cortex Cloud in your SIEM: a Microsoft Sentinel solution (20 tables, 30 workbooks, bidirectional case playbooks) and its AWS OpenSearch + Grafana counterpart | Sentinel v7.0 · AWS v1.0 |
| [**cortex-dashboards**](cortex-dashboards-preview/) | Fifteen operational dashboards for onboarding health, protection coverage, log ingestion cost, logging hygiene, tagging compliance and Prisma-to-Cortex migration tracking — generated, validated widget by widget through the XQL API, and imported by API | 15 dashboards · 207 widgets |
| [**cortex-aof-defense**](cortex-aof-defense-preview/) | The AOF Defense Layer against AI-agent cloud attacks (agentic offensive frameworks): posture rules and hourly twins mapped to a six-step credential-led attack chain per cloud, correlation rules on the audit log, a bait credential in each cloud that alerts on use, a chain assessment and an approval-gated response playbook with an enriched report and an AI triage note | in progress · AWS, Azure, GCP · 32 posture + 26 correlation rules · bait and containment proven on all three clouds, and for a person at an identity provider |

## How they fit together

```mermaid
flowchart LR
    subgraph Prisma[Prisma Cloud estate]
        PP[Custom policies<br/>+ standards]
        PA[Alerts · dismissed / snoozed]
        PF[Per-asset findings<br/>+ vulnerabilities]
    end
    subgraph Tools
        R[rql2xql<br/>translate · validate]
        M[cspm-rules-manager<br/>collect · update · create<br/>correlation · allowlist · exceptions]
        L[cspm-rules<br/>validated library]
        T[cortex-cloud-terraform<br/>tenant as code]
        P[prisma_asset_reporter<br/>baseline collector]
    end
    subgraph Cortex[Cortex Cloud tenant]
        CR[Posture rules]
        CC[Correlation rules<br/>+ allowlist lookups]
        CS[Custom standards]
        CE[Issue exceptions]
        CT[Onboarding · groups · integrations]
    end
    S[cortexcloud-sentinel<br/>Sentinel · OpenSearch + Grafana]
    D[cortex-dashboards<br/>onboarding · coverage · log cost]
    A[cortex-aof-defense<br/>AOF Defense Layer · risk register]

    PP -->|prisma --collect| M --> R
    R -->|validated XQL| M -->|cortex --update| CR
    M -->|correlation --update| CC
    M -->|--create-standard| CS
    PA -->|exceptions| M --> CE
    L -->|cortex --update| CR
    T --> CT
    T -.rules from library.-> L
    PF --> P -.Prisma-side counts.-> R
    Cortex --> S
    Cortex --> D
    P -.Prisma accounts report.-> D
    A -->|correlation --update| M
    A -.composite rules.-> L
```

A migration runs left to right: `prisma_asset_reporter` and `cspm-rules-manager`
capture the Prisma side; `rql2xql` translates and validates; `cspm-rules-manager`
deploys rules, standards and exceptions; `cspm-rules` adds the controls the estate
never wrote but needs; `cortex-cloud-terraform` keeps the tenant configuration under
version control from day one; `cortexcloud-sentinel` puts the result in front of the
SOC, GRC and asset owners in the SIEM they already read; `cortex-dashboards` shows the
deployment team what is onboarded, covered and paid for; `cortex-aof-defense` adds detection
for the attack chains that AI agents now run against cloud credentials.

Each tool also stands alone — a Sentinel integration does not need a migration, and
the rule library deploys to a tenant that was never on Prisma.

## What "validated" means across these tools

The common thread is **measurement against live tenants, written down**. A translated
rule is accepted when its population matches Prisma's, not when its count is close. A
library rule carries the date, tenant class and population of its last validation. An
exception migration reports the tenant's creation quota because it was measured, not
assumed. Where a platform cannot express a control, the gap is documented rather than
dropped. The proof documents in each preview show the figures; the methodology is
public so the figures can be judged.

## Repository layout

```
README.md                         this page
ACCESS.md · SECURITY.md · LICENSE  shared across all previews
rql2xql-preview/
cspm-rules-manager-preview/
cspm-rules-preview/
cortex-cloud-terraform-preview/
prisma-asset-reporter-preview/
cortexcloud-sentinel-preview/
cortex-dashboards-preview/
cortex-aof-defense-preview/
```

Each preview folder is self-contained and can be read on its own.


## About

Built and maintained by **okostine-panw**, cloud security consultant specialising in
Palo Alto Networks Cortex and Prisma Cloud across AWS, Azure, GCP and OCI. Questions,
access requests and engagement enquiries: **okostine@...** or an issue on
this repository using the *Access request* or *Question* template.

---

*Palo Alto Networks, Prisma Cloud, Cortex, Cortex Cloud, Cortex XDR and Cortex XSIAM are
trademarks of Palo Alto Networks, Inc. Microsoft Sentinel and Azure are trademarks of
Microsoft Corporation; Amazon Web Services, OpenSearch and Amazon Managed Grafana are
trademarks of Amazon.com, Inc. or its affiliates; Grafana is a trademark of Grafana
Labs; Terraform is a trademark of HashiCorp. This is not an official Palo Alto Networks
project. Figures quoted describe specific engagements at the dates given.*
