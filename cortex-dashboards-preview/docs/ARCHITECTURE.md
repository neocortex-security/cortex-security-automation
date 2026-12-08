# Architecture

## Files per dashboard

| File | Role |
|---|---|
| `dashboard.json` (+ variants) | the import file — generated, never edited by hand |
| generator or change script | the source of the widgets' XQL, layout and descriptions |
| `validate_dashboard.py` | parse-check and dry-run of every widget on a tenant |
| `dashboard_ids.json` | the pinned `global_id` of each variant |
| `README.md` | the measured reasoning behind each widget |

Shared across dashboards:

| Component | Role |
|---|---|
| a dashboard library | builds widgets of each view type (table, pie, column, line, single value) in the exact shape the importer expects, keeps the layout and the widget list in step, and numbers labels in page order |
| triage rules | the one copy of the health-event ownership rules (below) |
| account-status query | the query behind the Environment Security Status scorecard, KPIs and status charts |
| dashboards API client | `get`, `insert` (with update by name or id) and `delete` on the dashboards public API, plus XQL start / results for the validators |

## Triage rules — one copy, many widgets

The onboarding dashboards decide who owns each `cloud_health_auditing` event:

| Owner | Examples |
|---|---|
| `1-Customer` | a permission not granted, an onboarding role behind the current template, a service control policy denial, a quota, a resource provider not registered, a scanner blocked by network rules (13 rules) |
| `2-Support` | back-end and scanner failures, and events that carry a vendor support reference |
| `4-Noise` | the same message in every account (service not enabled, regional API), an asset deleted during the scan |
| `5-Review` | not classified yet — listed so new patterns get a rule |

Rules are tested in order and the first match wins. They are pasted into every widget
that needs them as three generated blocks between marker comments:

- **ladder** — the owner;
- **perm** — "do permissions block this?", the ladder cut off after its last permission
  rule, so the scorecard's `1-CRITICAL` and the readiness page's `1-Customer - permissions`
  cannot disagree about an event;
- **pattern** — the error text with identifiers stripped, so the same fault in a hundred
  accounts groups as one row.

Changing a rule is one edit, a `--write` that rewrites every stored copy, and a
`--check` that fails if any dashboard is out of date.

## Profiles

A dashboard that has to reflect an organisation's own standard takes it as a profile in
its generator. A profile carries its own dashboard name and `global_id`, so several
profiles can sit on one tenant without overwriting each other. The generic profile is the
lab reference; organisation profiles are delivered with an engagement and are not
published.

## Validation before import

The dashboard import dialog reports one opaque error for most faults. The validator
replaces trial and error:

1. Parse the file and check the layout and widget list agree (every cell references a
   widget, every widget is placed).
2. Run every widget's XQL through the XQL public API on a lab tenant, with the widget's
   time frame, and report the error text per widget.
3. Check label numbering and the cross-references in widget descriptions.

Only a file where every widget runs is imported.

## Import and update

Imports go through the dashboards public API. With update-by-name, an existing dashboard
of the same name is replaced in place using its pinned `global_id`; a renamed dashboard
is found by id. Re-importing after a change never creates a duplicate.

## What a widget may not contain

Measured on Cortex Cloud tenants, October–November 2026 — the dashboard importer and
widget runtime reject several things the query builder accepts:

- some alias names are reserved inside widgets (for example `by`, `desc`, `dataset`,
  `filter`, `target`);
- the order of `sort` and `fields` changes which columns a chart receives;
- a chart's axis label is the measure's name, so the measure must be named for what it
  counts;
- integer arithmetic needs explicit conversion before division to give a percentage.
