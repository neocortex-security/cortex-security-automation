# Library entry format

Each rule is one JSON object (and one workbook row). The schema is public so that a
prospective user can see what they would be deploying and how it is documented.

```json
{
  "id": "CR-AWS-LOG-0042",
  "name": "VPC flow logs not delivered to the central logging account",
  "intent": "Every VPC must have at least one flow log whose destination is the organisation's logging account.",
  "family": "logging-monitoring",
  "cloud": "AWS",
  "rule_kind": "posture",
  "asset_types": ["<<asset type id as the rule API accepts it>>"],
  "severity": "high",
  "xql": "dataset = asset_inventory | filter ... ",
  "parameters": {
    "logging_account_ids": {
      "type": "list[string]",
      "description": "Account ids that count as the central logging destination",
      "example": ["acct-1"]
    }
  },
  "reads": ["$.FlowLogs[*].LogDestination", "$.FlowLogs[*].DeliverLogsStatus"],
  "coverage": "full",
  "coverage_note": null,
  "frameworks": {"CIS-AWS": ["3.9"], "NIST-800-53": ["AU-12"]},
  "provenance": {
    "origin": "custom-control-generalised",
    "first_seen": "<<YYYY-MM>>",
    "generalised_from": "<<sector>> estate custom policy; account ids parameterised"
  },
  "validation": [
    {
      "date": "<<YYYY-MM-DD>>",
      "tenant_class": "lab | client-consented",
      "population": <<N>>,
      "compared_against": "Prisma RQL on same estate | manual sample of 20 | console rule",
      "result": "agree"
    }
  ],
  "status": "active",
  "version": "1.0.0",
  "changelog": [{"version": "1.0.0", "date": "<<YYYY-MM-DD>>", "note": "initial"}]
}
```

## Field notes

- **`parameters`** — anything estate-specific (account ids, approved regions, tag keys,
  key ARNs) is a parameter with a placeholder, never a literal. Deployment substitutes
  values from a per-tenant parameter file. This is what makes the library portable.
- **`reads`** — the raw-field paths the XQL depends on. When Cortex changes collection
  for an asset type, this is how affected rules are found.
- **`coverage`** — `full`, `partial` (XQL checks what is collectable; `coverage_note`
  says what is not), or `withdrawn`.
- **`validation`** — append-only. A rule with no validation entry in the last
  <<N>> months is flagged for re-validation in the release notes.
- **`rule_kind`** — `posture` (compliance rule over `asset_inventory`) or `correlation`
  (identity, audit-event or network datasets).

## Workbook

Same fields as columns; `xql` in a wrapped cell; `validation` flattened to the latest
entry plus a count. The workbook is what `cspm-rules-manager cortex create` consumes.

## Parameter registry

Every placeholder in the library maps to one registry entry. Rule text refers to a
parameter by name in angle brackets (`<TAG_KEY>`, `<APPROVED_REGIONS>`).

```json
{
  "TAG_KEY": {
    "type": "scalar",
    "description": "Key of the tag every resource must carry",
    "format": "tag key exactly as written on the resources (case-sensitive)",
    "example": "CostCentre",
    "used_by": ["TAG-001", "TAG-003", "…"]
  },
  "TAG_KEYS": {
    "type": "list",
    "description": "The mandatory tag set: every key must be present",
    "format": "tag keys, case-sensitive",
    "example": ["Owner", "Environment", "CostCentre"],
    "used_by": ["TAG-002"]
  }
}
```

- `type` is `scalar` or `list`. A list is one parameter however many values it holds.
- `used_by` lists the library rows that read the parameter, so a values file can be
  checked for completeness before anything is generated.
- A tag or label key is data: it is used exactly as you write it, never re-cased.

## Values file (per tenant)

```json
{
  "TAG_KEY": "CostCentre",
  "TAG_KEYS": ["Owner", "Environment", "CostCentre"],
  "APPROVED_REGIONS": ["eu-west-1", "westeurope"],
  "NAME_PREFIX": "acme-"
}
```

Region values are the provider's region codes, as Cortex stores them. Deployment scope
(which accounts or subscriptions a rule applies to) is recorded alongside the values
but is not substituted into the rule text.

## Family rows

A family row (`rule_kind` posture, `asset_types` given as a family) stands for one
control across every asset type it applies to. The fill step expands it to one rule
per asset type and uses that type's own field path for the value. The delivered
workbook contains the expanded rules; the family row is the source.

## IaC links

An entry that corresponds to default IaC rules lists them:

```json
"iac_rules": ["<IaC rule id>", "<IaC rule id>"]
```

These are the pairs used to link the build-time rule to the posture rule on the tenant.

## IaC rules (written from posture rules)

Delivered as a workbook in the rules layout `cspm-rules-manager cortex --update` reads
(`Scanner = IAC`, framework Terraform), one row per rule:

| Field | Content |
|---|---|
| Rule definition | the IaC check, in the form the tenant's AppSec validation API accepts |
| Terraform resource, attributes, value check | what the rule reads and expects |
| Source | the posture rule it was written from (library id or Cortex default), also set as a label and at the start of the description |
| `cspmRuleId` | the custom posture rule it links to, once that rule exists on the tenant |
| API validation | result and date of the tenant's validation call |
| Test | a Terraform pair, one resource that must fail and one that must pass, and the scan result |
| Category, sub-category, severity | as the tenant requires for IaC rules |

