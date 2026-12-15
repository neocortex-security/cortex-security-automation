# Changelog

Headline items only. Full release notes ship with the binaries.

## 1.2.10 — 2026-12
- Correlation rules: the issue description is written with real line breaks, one
  labelled line per output column (user, ARN, account, source address, event); earlier
  versions wrote a literal backslash-n that the console showed as two characters
- The user and the source address are also sent under the field names the console's
  issue field mapping form uses, so they appear in the issue's own User and Remote IP fields

## 1.2.9 — 2026-12
- `correlation` reads every rule on the tenant exactly once: the rule listing can repeat
  one rule and drop another around a page boundary, so the tool reads to the end, merges
  by rule id and reads again with the page boundaries moved until the counts agree

## 1.2.8 — 2026-12
- `standards` subcommand: proposes which Cortex rules belong to which control of a
  custom standard, from a crosswalk of the built-in frameworks a rule already carries and
  a keyword file, with a confidence and the reasons per proposal; offline, nothing is
  read from or written to a tenant
- A companion mapping tool exports a deployed standard's rule-to-control mapping and
  applies it to another tenant's rules workbook, matching rules by id, then by unique
  name, and adding missing custom rules as rows to create

## 1.2.7 — 2026-12
- `policy --profile` finds an existing assessment profile by its standard and asset group
  as well as by name (a tenant allows one per pair); it is shown and updated only after
  confirmation or with `--yes`

## 1.2.6 — 2026-12
- `policy` and standards of system-default rules: the default rules are counted and left
  out of the policy unless `--include-default`; the assessment profile is still written

## 1.2.5 — 2026-12
- `cortex --update`: no 100-mapping limit per rule (measured: there is none; default
  rules already carry up to 151); a rule API answer of 5xx, or no answer, is read back and
  the update sent again (up to 3 sends) instead of falling back to labels only

## 1.2.4 — 2026-12
- `policy` subcommand: creates the cloud security policy and the compliance assessment
  profile that make a custom standard report, on the right asset group, chosen from the
  rules' cloud types; report type, schedule and recipients as flags
- Policy create answered with a gateway error is completed in two steps and read back

## 1.2.3 — 2026-12
- `UPDATE_CUSTOM` on an IaC (AppSec) rule sends the complete rule — name, description,
  severity, scanner, frameworks, labels, category and sub-category — as `CREATE_CUSTOM`
  does; the tenant refuses a partial update that changes the definition

## 1.2.2 — 2026-11
- Correlation rules: the `Labels` column becomes the issue's alert tags (`--no-tags` to
  switch off); `--collect` reads them back into `Labels`
- Custom IaC rules: category and sub-category checked against the tenant's IaC table;
  `cspmRuleId` carried from the workbook, so IaC rules are linked to their posture rules
- `cortex --collect` reports rules by mode and scanner, and how many are already in the
  standard; standard names with bracket characters no longer break the workbook

## 1.2.1 — 2026-11
- The allowlist seed is now a CSV file beside the binary, not part of the tool: no
  addresses or identities are built in, and the file is validated in full before the
  workbook is touched (`--seed-file`)

## 1.2.0 — 2026-11
- `correlation` subcommand: correlation rules created, updated and exported from the
  same rules workbook as posture rules, including the translated IAM, audit-event and
  network policies; Real-time or Scheduled chosen per rule
- `allowlist` subcommand: known-good IPs and identities in two lookup datasets, managed
  from a workbook, with expiry dates, exact and pattern identities, and an optional seed
  of vendor scanner addresses
- Replaces the earlier one-off correlation-rule scripts; exclusions are no longer
  written into each query by hand
- Lookup behaviour in correlation rules measured on a live tenant and encoded

## 1.1.x — 2026-11
- `exceptions` subcommand: Prisma dismissed / snoozed alerts → Cortex issue exceptions;
  policy → rule resolution by id, name and fuzzy name; idempotent creation on a
  deterministic external id; tenant creation quota measured and planned around
- Whole-rule issue exclusion rules as an alternative mechanism (`--mechanism exclusion`)
- `cortex --create-standard` can create new control categories; system-default rules
  mapped with `ADD` / `REMOVE`; a standard's controls created in parallel
- Exceptions migration guide (Markdown + styled document)
- Organisation prefixes removed from all documentation examples

## 1.0.x — 2026-10
- Merge of the Prisma policies manager, the Cortex rules manager (v1.2) and the IaC
  manager into one binary with `prisma`, `cortex`, `appsec` subcommands
- `cortex --create-standard`: custom compliance standard and controls from the shared
  template; flat-model mapping; idempotent control reuse
- Credentials moved to one INI per customer in `~/.config/panw/`, outside any repo;
  `--setup` per subcommand
- Per-platform installation guides for the binary
- Migration guide covering the rules half of the Prisma → Cortex pipeline

## Cortex rules manager 1.2 — 2026-10 (pre-merge)
- Full code review: blocking error on one path fixed, YAML truncation fixed,
  HTTP-status-as-data bugs fixed, hard-coded tenant identifiers removed, TLS
  verification on by default with an explicit opt-out
- XQL validation through a dedicated test rule made mandatory
