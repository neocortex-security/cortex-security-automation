# cspm-rules — a consolidated, validated CSPM rule library for Cortex Cloud

> **Preview repository.** Catalogue, coverage matrix and a handful of complete rules.
> The full library is in the private repository — see
> [Getting the full tooling](#getting-the-full-tooling).

## What this is

A library of Cortex Cloud compliance (posture) rules and correlation rules, in XQL,
each one **validated against a live tenant** and carrying its provenance: where the
control came from, which clouds and asset types it covers, and the measurement that
showed it returns the right population.

It also carries **354 IaC rules** written from its posture rules and from Cortex
defaults, so the same controls are checked in Terraform before deployment.

It is the consolidated output of several Prisma Cloud → Cortex Cloud migrations: the
custom controls that organisations had written in RQL over years, translated with
[rql2xql](https://github.com/neocortex-security/cortex-security-automation/tree/main/rql2xql-preview), validated, de-duplicated across
estates, and generalised so that they apply to any tenant rather than to the estate
they came from.

## Why it exists

Cortex Cloud ships a large default rule set. What it does not ship is the long tail of
controls that security teams wrote for their own environments — tagging policy,
naming, approved regions, specific logging destinations, encryption-key ownership,
network exposure patterns particular to a platform team's design. Those are the rules
that take the longest to rebuild after a migration and the ones most often lost. This
library is that tail, generalised.

## Catalogue

Counts as of 10 December 2026: the rules in the library that deploy on a Cortex Cloud 2.3 tenant
(rules a Cortex default already covers are not counted).

| Cloud | Posture rules | Correlation rules | Asset types covered | Last validated |
|---|---|---|---|---|
| AWS | 607 | 0 | 355 | 2026-12 |
| Azure | 366 | 0 | 244 | 2026-12 |
| GCP | 232 | 0 | 99 | 2026-12 |
| OCI | 17 | 0 | 17 | 2026-10 |
| Alibaba | 1 | 0 | 1 | 2026-10 |
| Kubernetes | — | — | — | — |
| **Total** | **1,223** | **0** | **712** | |

Of the 1,223, 88 deploy cleanly but could not be checked against a population, because the
validation tenants hold no assets of that type (AWS 28, Azure 25, GCP 20, OCI 14, Alibaba 1).
Kubernetes-API checks and correlation rules are not part of this release.

Compared with the posture rules Cortex Cloud ships by default (994 on 2.3 tenants,
exported through the rule API in November and again on 4 December 2026):

| Cloud | Library rules | Cortex default rules | Asset types, library | Asset types, defaults | Library asset types with no default rule |
|---|---|---|---|---|---|
| AWS | 607 | 382 | 355 | 112 | 259 |
| Azure | 366 | 285 | 244 | 64 | 190 |
| GCP | 232 | 213 | 99 | 45 | 69 |
| OCI | 17 | 66 | 17 | 23 | 10 |
| Alibaba | 1 | 48 | 1 | 11 | 0 |
| **Total** | **1,223** | **994** | **712** | **255** | **523** |

An asset type counts once in the total, so the per-cloud figures in the last column do not add up to it.

Severity, library vs defaults: High 186 vs 106, Medium 522 vs 405, Low 515 vs 177,
Informational 0 vs 306.

Where the defaults stop: read check by check against the same 994 defaults in December 2026,
the 5,205 customer policies behind the library still hold 947 distinct controls that no default
makes, or makes only in part (155 of them High), and 27 asset types that customers write checks
for have no posture default at all.

By control family — [docs/CATALOGUE.md](docs/CATALOGUE.md) shows ten sample rules per cloud
(name, severity, asset type, family, framework reference, how it was validated).

| Family | Rules |
|---|---|
| Logging & monitoring | 133 |
| Encryption & key management | 177 |
| Network exposure | 227 |
| Identity & access | 190 |
| Tagging, naming, governance | 148 |
| Backup & resilience | 65 |
| Data services (DB, storage, queues) | 117 |
| Compute & containers | 85 |
| AI services | 81 |

## Post-quantum readiness rules

New in this release: 9 rules that find classical public-key cryptography a quantum computer will break, so
the estate can be moved to post-quantum algorithms in priority order. They were written for this purpose, not
translated from Prisma Cloud policies, and no Cortex default checks these conditions.

| What the rules find | Rules | Severity |
|---|---|---|
| Key exchange and encryption (data recorded now can be decrypted later): AWS and GCP KMS asymmetric encryption keys, ALB / NLB secure listeners without a post-quantum TLS policy, Classic Load Balancers terminating TLS | 4 | High |
| Signatures and certificate authorities: AWS and GCP KMS classical signing keys, AWS Private CA with a classical key valid beyond 2030 | 3 | High / Medium |
| Inventory, where the provider has no post-quantum option yet (deployed disabled): Azure Application Gateway HTTPS listeners, ACM certificates in use | 2 | Low |

Each rule passed the rule API and was counted on two lab tenants with a control query beside it. The load
balancer rule was seen both ways on real resources: listeners on post-quantum policies were left alone,
listeners on older policies were flagged. The rules deploy with their own compliance standard, one control per
row of the table above. The full list is in [docs/CATALOGUE.md](docs/CATALOGUE.md#post-quantum-readiness).

## One library, your values — parameterised rules

Many controls are the same everywhere except for one value: the tag key every resource
must carry, the approved regions, the naming prefix, the log-archive account. In the
library those values are **parameters**, not literals, so the same rule deploys on any
tenant once the organisation's own values are filled in.

| | |
|---|---|
| Parameters in the registry | 43 in use, each with a type (scalar or list), description, format and example |
| Library rows that carry parameters | 73 |
| Family rows | 14 of the 48: one row stands for the same control on every asset type it applies to (mandatory tag, approved region, naming) |
| What a fill produces | with example values (26 November): 670 concrete rules, 633 of them expanded from the 14 family rows |
| Checked with a real tenant's values | 514 rules filled; 429 are the same text as that organisation's delivered rules; of the 55 new texts, 51 agree with Prisma or the delivered count |

How it works:

1. **You fill a values file** — one entry per parameter (`TAG_KEY`, `TAG_KEYS`,
   `APPROVED_REGIONS`, …). List values are one list parameter, not numbered slots.
2. **The fill step writes the rules** — scalar and list values are substituted, and
   each family row is expanded to one rule per asset type, using that type's own field
   for the value (tags sit in different places on different resources).
3. **The filled rules are validated and counted** on the tenant like any other rule
   before they are deployed.

Behind the library sits the **parameterised corpus**: every translation from the
source migrations (5,257 rules, 1,670 of them carrying parameters) with estate-specific
values replaced by placeholders. A census of that corpus against the library, done in
November 2026, is why the library is the generic set:

| Parameterised rules in the corpus | Rules | Where they are |
|---|---|---|
| Already in the library as generic rows | about 1,250 | most are the tag, region and naming families |
| The parameter is a value every organisation has (org trail, org id, identity domains, approved IP ranges, log-archive account or bucket) | 178 | 35 new generic rows written and counted (32 deployable); most of the rest fold into the existing tag, region and workspace rows |
| The parameter is only a scope or an exclusion | 143 | kept out of the rule text; applied through asset groups and labels (below) |
| One estate's own design (custom role lists, specific paths) | 44 | not generalised; available per client |
| Correlation rules | 27 | outside the posture library |

Scope and exclusions are deliberately not parameters in the XQL: which accounts a rule
applies to belongs to the deployment, not to the rule. In Cortex the scope is set by the
issue policy, which selects rules by standard or label and targets asset groups. So a
client's scope becomes a dynamic asset group (provisioned by
[cortex-cloud-terraform](../cortex-cloud-terraform-preview/)) and a label on the rules it
applies to (set by [cspm-rules-manager](../cspm-rules-manager-preview/)); the rule stays
generic.

## Build time and run time — IaC and CSPM

The same misconfiguration can be caught twice: in Terraform before it is deployed, by an
IaC rule, and in the cloud after, by a posture rule. Linking the two (`cspmRuleId` on the
IaC rule) makes a code finding and a cloud finding one control. The work runs in both
directions.

### IaC to CSPM — posture rules for the default IaC rules

Cortex Cloud ships IaC (build-time) rules and posture (run-time) rules. Where a pair
checks the same control, the IaC rule can be linked to its posture rule, so a finding
in code and a finding in the cloud are recognised as the same thing. On a 2.3 tenant in
November 2026, 664 default IaC rules on cloud resources had no such link (AWS 305,
Azure 196, GCP 87, Alibaba 41, OCI 29, IBM 6).

Each of the 664 was read check by check against the Cortex default posture rules, this
library and the source corpus:

| Outcome | IaC rules |
|---|---|
| A Cortex default posture rule already checks it (fully, or in part for 15) — only the link is missing | 190 |
| A library rule already checks it (fully, or in part for 15) | 238 |
| A source-corpus rule checks it | 1 |
| **New posture rule written, validated and added to the library — deployable** | **100** |
| Covered by one of those new rules | 8 |
| New rule added but held: a collection gap (3) or still under review (6) | 9 |
| Candidate not built: no assets of the type on the validation tenants to test against | 13 |
| Candidate dropped: the check is always satisfied at run time | 1 |
| Cannot be a posture rule: the data is not collected | 53 |
| Cannot be a posture rule: no Cortex asset type for the resource | 28 |
| IaC-only by nature (lifecycle settings, hard-coded secrets, retired resource kinds) | 23 |
| **Total** | **664** |

The 100 new rules are in the catalogue above, under their control families (AWS 49, Azure 44, GCP 7). Every one went
through the same route as the rest of the library: written from the control's intent,
translated, validated through the rule API, and counted on a tenant. The mapping
workbook — each IaC rule, its outcome and the posture rule it maps to — is delivered
with the library, and gives
[cspm-rules-manager](../cspm-rules-manager-preview/) the pairs it needs to set the
links.

### CSPM to IaC — IaC rules written from posture rules

The reverse direction: for posture rules that had no IaC counterpart, write the IaC rule.
Scope: the Cortex default posture rules and the library's deployable rules that could have
one (a single-resource configuration check whose attribute Terraform exposes).

Each IaC rule is generated from the posture rule's query, then:

- **validated** through the tenant's AppSec rule validation API — every created rule passes;
- **tested** with a pair of Terraform resources, one that must fail and one that must pass,
  run through `cortexcli code scan` against the rules on the tenant — correct on every
  created rule;
- **created** on the tenant through [cspm-rules-manager](../cspm-rules-manager-preview/),
  carrying the source rule's id as a label and in its description;
- **linked** to its custom posture rule, so the two report as one control.

Status on the lab tenant, 4 December 2026:

| IaC rules written from posture rules | Rules |
|---|---|
| On the tenant | **354** (AWS 179, Azure 88, GCP 83, Alibaba 3, OCI 1) |
| — linked to their custom posture rule | 303 |
| — written from a Cortex default posture rule (a custom IaC rule links only to a custom posture rule) | 44 |
| — no posture rule possible: the attribute is not collected at run time | 7 |
| Created, then removed: the definition still held placeholder values | 6 |
| Held for review | 7 |
| Not created (decided against; the reason is recorded per rule) | 10 |
| **Written** | **377** |

Severity of the 354: High 50, Medium 137, Low 162, Informational 5.

Posture rules in scope with no IaC rule written yet, and why (536):

| Reason | Rules |
|---|---|
| Terraform cannot express it: runtime state, attribute not exposed, a separate resource, no resource for the asset type, a cross-resource check | 144 |
| No Terraform attribute mapped yet, or no provider documentation found for the resource | 181 |
| The generator does not yet handle the query shape (list elements, map or JSON values, complex conditions) | 181 |
| Other: placeholder values, a query to correct first, a default IaC rule already covers it, the rule would fail every resource | 30 |

The IaC rules, their Terraform tests and the link register are delivered with the library.

## What "validated" means

Every rule in the library carries:

- the XQL, in the form the Cortex rule API accepts for that asset type;
- the asset types and raw-field paths it reads, checked against collected data (not
  documentation) for casing and shape;
- the control intent in one sentence, and the source (custom control generalised /
  gap in default coverage / framework requirement);
- the measurement: tenant class, date, population returned, and the comparison it was
  validated against;
- framework mappings where they exist (CIS, NIST, ISO 27001, PCI, …);
- its parameters, if it has any, by registry name;
- the IaC rule that checks the same control at build time, where there is one — a Cortex
  default IaC rule, or a custom IaC rule written for it and tested with Terraform.

Rules whose check cannot be fully expressed in Cortex Cloud (because a field is not
collected) are **in the library marked as partial**, with the gap stated, rather than
silently omitted — see the FAQ on coverage gaps.

## Sample rules

`docs/SAMPLE_RULES/` *(coming soon)* will contain <<5–8>> complete entries in the
library's format, one per cloud, chosen to show the range (a simple scalar check, a
list check, a join, a correlation rule, a partial).

## Distribution

The library is delivered as a workbook + JSON set that
[cspm-rules-manager](https://github.com/neocortex-security/cortex-security-automation/tree/main/cspm-rules-manager-preview) `cortex
--update` deploys directly, so a tenant goes from default rules to default + library in
one reviewed run. Updates are versioned; a changelog lists rules added, changed and
withdrawn per release.

## What is in this repository

| Path | Contents |
|---|---|
| [docs/CATALOGUE.md](docs/CATALOGUE.md) | Ten sample rules per cloud, no XQL |
| `docs/SAMPLE_RULES/` *(coming soon)* | Complete entries in library format |
| [docs/FORMAT.md](docs/FORMAT.md) | The entry schema, the parameter registry and the values file |
| [docs/FAQ.md](docs/FAQ.md) | Provenance, coverage gaps, parameters, IaC rules and links, licensing |
| [ACCESS.md](../ACCESS.md) | How to get the full library |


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
