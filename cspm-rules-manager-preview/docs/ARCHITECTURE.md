# Architecture

```mermaid
flowchart TB
    CLI[cspm-rules-manager<br/>single binary · dispatcher]
    CLI --> P[prisma]
    CLI --> C[cortex]
    CLI --> A[appsec]
    CLI --> E[exceptions]
    CLI --> CO[correlation]
    CLI --> AL[allowlist]

    subgraph Shared
        CFG[Credential resolution<br/>~/.config/panw/&lt;customer&gt;.ini]
        WB[Workbook I/O<br/>Included / Reason · timestamped backups]
        HTTP[API clients<br/>auth · paging · retry]
    end

    P --> PC[collect · update<br/>standard_create]
    C --> CC[collect · update<br/>XQL validation via test rule<br/>standard_create]
    A --> AM[pair · generate YAML<br/>validate · resolve ids]
    E --> EX[collect dismissed/snoozed<br/>resolve policy→rule<br/>create idempotently]

    CO --> COR[collect · update<br/>mode selection<br/>allowlist stages in XQL]
    AL --> ALM[collect · seed file · update<br/>two lookup datasets]
    COR -. reads .-> ALM

    PC & CC & AM & EX & COR & ALM --> WB
    PC & CC & EX & COR & ALM --> HTTP
    CFG --> HTTP
    HTTP --> PAPI[(Prisma Cloud API)]
    HTTP --> XAPI[(Cortex public API)]

    T[testing/rule_test_pipeline.py<br/>+ terraform/aws · azure · gcp] --> XAPI
    T --> LAB[(lab cloud accounts)]
```

## Design points

- **One binary, eight subcommands.** Earlier there were three repos and three scripts
  (Prisma manager, Cortex manager, IaC manager) sharing most of their code and all of
  their config; they were merged in October 2026 and the exceptions subcommand added
  in November. Correlation rules and their allowlist followed in 1.2, replacing a set of
  one-off scripts: correlation rules now live in the same workbook as every other rule. `policy` and `standards` (December 2026) complete a custom standard: what makes it report, and which rules belong in each control. The translator stays a separate binary because its release cadence is
  different. The test pipeline stays a script because it needs Terraform and the cloud
  CLIs beside it.
- **Workbook as the review surface.** Every write to a tenant reads from a workbook
  whose `Included` column a human has set; the tool answers per row in `Reason` and
  backs the file up before rewriting it. There is no "update everything" mode and no
  bulk delete.
- **XQL validated before deployment.** On the Cortex side every rule body is run
  through a dedicated validation rule on the tenant before a production rule is
  created or patched. The validation rule id is mandatory in the config; a tenant
  without one fails closed.
- **Credentials out of band.** One INI per customer holding both tenants, outside any
  repository; never logged, never on the command line.
- **Idempotent by construction.** Re-running a collect-then-update cycle changes
  nothing the second time; exceptions carry a deterministic external id and are
  searched for before being created; standards reuse existing controls by name.

## Findings encoded in the tool

These are the behaviours that are not in the vendor documentation and that the tool
exists to handle. Stated here at the level a user needs; the handling is private.

| Area | Finding | What the tool does |
|---|---|---|
| Cortex compliance standards | Two compliance APIs coexist: a hierarchical one whose standards are invisible to the other and cannot be mapped to rules, and a flat one (controls with category / subcategory) that rules map to but which cannot create new categories | Uses the flat API so created standards are usable for rule mapping; matches template rows to existing categories; names controls so the same text appears on both platforms |
| Cortex rule creation | The rule API accepts a narrower set of asset-type identifiers than the dataset exposes, and some constructs are refused at creation despite running as queries | Validates through the test rule first; reports refusals per row with the API reason |
| Issue exceptions | A default tenant quota of roughly 10 exception creations per rolling 24 h (measured, not per calendar day); some resource types are excluded; renamed policies need fuzzy name matching | Computes when the window reopens from timestamps in the workbook and how many runs remain; chunks assets per exception; `--strip-prefix` and name-map for renamed policies; recommends raising the quota with the tenant administrator before migration day |
| Correlation rules and lookups | A filter of the form `field not in (lookup)` silently drops rows where the field is empty; a rule that reads a lookup is refused as Real-time; an empty lookup makes every form return all rows; regular-expression entries need a join, not a sub-query | Writes a null-safe filter for IPs, an exact filter plus a pattern join for identities, puts expiry inside the sub-query, deploys allowlisted rules as Scheduled with window equal to schedule, and warns on an empty dataset |
| Issue exclusion rules | The exclusion API accepts no asset field in a condition, so an exclusion can only cover a whole rule | Offered as an explicit alternative mechanism, created disabled on request, with the wider scope stated before anything is created |
| Rule compliance mapping | There is no limit of 100 control mappings per rule (default rules carry up to 151); the rule API answers 5xx or times out intermittently on reads and updates | No mapping guard; after a 5xx or no answer, reads the rule back and repeats the update (up to 3 sends) before calling it failed |
| Policies and assessment profiles | A policy create with a rule list can answer a gateway error; one assessment profile is allowed per standard and asset group, whatever its name | Creates the policy by filter, patches it to the rule list and reads it back; finds an existing profile by standard and group and asks before changing it |
| Correlation rule listing | The listing takes no sort and, around a page boundary, can return one rule twice and leave another out | Reads to an empty page, merges by rule id, re-reads with shifted boundaries until counts agree |
| Correlation issue fields | The fields the API stores and the fields the console's mapping form shows have different names; saving a rule in the console drops the mappings the form does not show | Sends the user and source address under both names; writes the description with real line breaks; documents not to save tool-deployed rules in the console |
| Prisma policy export | Custom policies, saved searches and standard mappings live behind separate calls with different paging | One collect produces one row per policy with everything a review needs |

## What is public vs private

| Layer | Public |
|---|---|
| CLI surface, flags, menu, exit behaviour | yes (USAGE.md) |
| Workbook convention (`Included` / `Reason`, backups, file names) | yes |
| Credentials file layout | yes |
| The findings above, at user level | yes |
| API client code, request shapes, identifier maps, the handling of each finding | no |
| Subcommand implementations | no |
| Terraform test fixtures | no |
| Binaries, installation guides, migration guides | licensed users |
