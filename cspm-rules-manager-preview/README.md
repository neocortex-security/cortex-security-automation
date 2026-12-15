# cspm-rules-manager — one CLI for Prisma Cloud policies, Cortex Cloud posture and correlation rules, allowlists and AppSec rules

> **Preview repository.** Documentation, CLI reference, architecture and sample output.
> Binaries are in the private repository — see
> [Getting the full tooling](#getting-the-full-tooling).

<!-- TODO add file, then uncomment: ![demo](docs/demo.gif) -->

## The problem

A CSPM migration or a multi-tenant Cortex Cloud estate means the same rule logic has to
be collected from, compared across, and pushed to several systems: Prisma Cloud custom
policies and compliance standards, Cortex Cloud compliance / posture rules and
correlation rules, and the IaC (Checkov-style) rules that enforce the same controls
before deployment. Each has its own API, its own object model and its own
rate-limiting. Doing it from the consoles does not scale past a few dozen rules;
doing it from ad-hoc scripts does not survive the second tenant.

## What cspm-rules-manager does

One binary, eight subcommands, one workbook convention. Every change to a tenant goes
through a workbook a human has reviewed.

| Subcommand | Side | Does |
|---|---|---|
| `prisma` | Prisma Cloud | Export every policy of a custom standard with its RQL, mode, labels, saved search and standard mapping; create / update custom policies and saved searches; map to standards; create a custom standard from a template workbook |
| `cortex` | Cortex Cloud | Export CSPM and AppSec rules of a custom standard with their compliance mapping; create / patch / map / label rules — **every XQL validated through a dedicated test rule first**; create a custom standard and its controls from the same template; create, update and link custom IaC rules (Terraform) to their posture rules |
| `appsec` | Cortex Cloud | Pair translated CSPM rules with existing AppSec IaC rules (by name, then asset type + keywords) or generate Checkov-style YAML from the XQL; validate; resolve rule-id placeholders after deployment |
| `exceptions` | both | Carry Prisma alert exceptions (dismissed / snoozed) to Cortex issue exceptions: collect, resolve policy → rule, review, create idempotently — with the tenant's creation quota measured and planned around. Optionally creates whole-rule issue exclusion rules instead |
| `correlation` | Cortex | Correlation rules from the same rules workbook: the translated IAM, audit-event and network policies, or an export of the tenant's rules. Creates and updates them, chooses Real-time or Scheduled, writes the filters that read the allowlist, and turns the row's labels into the issue's alert tags |
| `allowlist` | Cortex | Known-good IPs and identities that correlation rules ignore, kept in two lookup datasets and managed from a workbook with `ADD` / `REMOVE`, expiry dates and an optional seed file of vendor scanner addresses |
| `policy` | Cortex | The cloud security policy and the compliance assessment profile that make a custom standard report: asset group chosen from the rules' cloud types, report format, schedule and recipients |
| `standards` | offline | Proposes which rules belong to which control of a custom standard — from the built-in framework controls each rule already carries and a keyword file — with a confidence and the reasons, ready for review |

A companion **mapping tool** exports a deployed standard's rule-to-control mapping and
applies it to another tenant, so a custom standard is rebuilt from files rather than by
hand: every id is new on the target, only names carry over.

A companion **rule test pipeline** (Terraform fixtures for AWS / Azure / GCP + runner)
provisions a deliberately misconfigured resource in a lab account, confirms the
deployed rule fires on exactly that resource, then destroys it.

```
cspm-rules-manager prisma      --collect | --update | --create-standard   --config <customer>.ini
cspm-rules-manager cortex      --collect | --update | --create-standard   --config <customer>.ini
cspm-rules-manager appsec      --cspm-excel … --appsec-excel … --output …  [--validate | --resolve-cspm-ids]
cspm-rules-manager exceptions  --collect | --update [--dry-run]           --config <customer>.ini
cspm-rules-manager correlation --collect | --update [--dry-run]           --config <customer>.ini
cspm-rules-manager allowlist   --collect [--seed-file <csv>] | --update [--dry-run]  --config <customer>.ini
cspm-rules-manager policy      --standard <name> [--profile] [--dry-run]  --config <customer>.ini
cspm-rules-manager standards   --rules <workbook> --crosswalk <csv> --keywords <csv>
```

Run any subcommand without an action flag for a numbered menu.

## Results

Measured in November and December 2026 on lab tenants (Cortex Cloud 2.2 and 2.3).

| Task | Scale | Time |
|---|---|---|
| Collect a custom standard's Cortex rules with mapping, one tenant | 4,653 rules (2,633 CSPM, plus IaC, secrets and CI/CD) | about 2 min |
| Create a custom compliance standard and its controls from the template | 65 controls in 31 new categories | 2-4 min |
| Correlation rules created from the rules workbook, with all three allowlist stages | 36 of 36 rows deployed, 0 failed | one run |
| Custom IaC rules created from a rules workbook and linked to their custom posture rules | 354 created, 303 linked | batched runs; the link call retried where the tenant answered 500 |
| A custom standard for NCSC CAF 4.0 deployed end to end: controls, rule mapping, policy, assessment profile | 41 controls in 14 categories; 447 system-default rules mapped to 15 controls; policy and profile on a three-cloud asset group | rule mapping in two runs (290 in 35 min, then 157 in 32 min, 0 failed); every other step one run |
| Allowlist seeded from the shipped seed file of vendor scanner and platform addresses | 366 addresses, six role-name patterns | one run |
| Alert exceptions → issue exceptions, lab migration | 39 dismissed alerts in 20 rule-account groups | 2 runs a day apart (the tenant allows 10 creations per rolling 24 h); ~10 s per exception, 10 in 3.7 min |

## Where it fits

```
Prisma policies ──prisma --collect──► workbook ──rql2xql──► Cortex rules ──cortex --update──► Cortex tenant
       │                                  │                                        │
       │                                  └──appsec──► Checkov rules               └──test pipeline──► fires? ✓
       └──exceptions --collect──► review ──exceptions --update──► Cortex issue exceptions

IAM / event / network policies ──rql2xql──► same workbook ──correlation --update──► Cortex correlation rules
                                                                    ▲ reads
                    allowlist --collect --seed-file ──► review ──allowlist --update──► lookup datasets

Template ──cortex --create-standard──► standard + controls
cortex --collect ──standards──► proposed mapping ──review──► cortex --update ──► rules mapped
                                                             policy --profile ──► policy + assessment profile ──► report
Deployed standard ──export mapping──► mapping file ──apply on another tenant──► same standard, new ids
```

`cspm-rules-manager` is the collection, deployment and testing half; translation is
[rql2xql](https://github.com/neocortex-security/cortex-security-automation/tree/main/rql2xql-preview). The two share config and
workbook formats.

## What is in this repository

| Path | Contents |
|---|---|
| [docs/USAGE.md](docs/USAGE.md) | CLI reference, credentials file layout, workbook convention, measured limits |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Subcommand → module → API map; the compliance-API and exceptions findings |
| `docs/SAMPLE_OUTPUT/` *(coming soon)* | Sanitised collect workbook, exceptions review workbook, dry-run output |
| [docs/FAQ.md](docs/FAQ.md) | Scope, limits, safety |
| [CHANGELOG.md](CHANGELOG.md) | Release history (headline items) |
| [ACCESS.md](../ACCESS.md) | How to get the full tooling |

## What is **not** in this repository

The API client layer (including the request shapes the public documentation
does not spell out), the test-pipeline Terraform fixtures, the binaries, and the
per-platform installation and migration guides that ship with them.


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
