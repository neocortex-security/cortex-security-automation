# FAQ

**Is this a replacement for the consoles?**
For bulk work, yes. For a single rule change the console is fine. The tool exists for
the cases where there are hundreds of objects, two platforms and more than one tenant.

**Can it break my tenant?**
Every write reads from a workbook whose `Included` column you set; rows marked
`REVIEW`, `MAYBE` or `NO` are never touched; there is no bulk-delete. On the Cortex side
each XQL is validated through a dedicated test rule before a production rule is
created or patched, and the tool refuses to run validation against a production rule.
`--dry-run` prints every call. Backups are written before any workbook is rewritten.

**What is the workbook convention?**
`Included` is the instruction (`CREATE_CUSTOM`, `UPDATE_CUSTOM`, `ADD`, `REMOVE`,
`LABEL`); `Reason` is the tool's answer per row. The same convention across every
subcommand, so one review habit covers the whole migration.

**Does it handle Cortex compliance standards?**
Yes — `cortex --create-standard` builds a custom standard and its controls from the
same template workbook that `prisma --create-standard` uses, so a control carries the
same text on both platforms. Cortex standards are flat (controls with category and
subcategory, no requirement / section levels); the tool maps the template onto that
and uses the compliance API that rules can actually be mapped to — there are two, and
they do not see each other's standards.

**Can it make a custom standard actually report?**
Yes. A standard with mapped rules reports nothing until it has a cloud security policy
and a compliance assessment profile. `policy` creates both from the rules workbook, on an
asset group chosen from the rules' cloud types, with the report format, schedule and
recipients you give it.

**How do I decide which rules belong in each control?**
`standards` proposes it: from the built-in framework controls each rule already carries
in Cortex (through a crosswalk to your standard) and from keywords per control, each
proposal with a confidence and its reasons. You review the proposals; nothing is mapped
until `cortex --update` runs on the reviewed workbook. Example: an NCSC CAF 4.0 standard
of 41 controls, with 447 default rules mapped, was deployed this way on a lab tenant.

**Can a standard be copied to another tenant?**
It is rebuilt rather than copied: the mapping is exported from the source tenant and
applied to the target's rules workbook, rules matched by id then by unique name, custom
rules missing on the target created, rules not found listed. Every id is new on the
target.

**What does `appsec` actually do?**
Pairs each translated CSPM rule with an existing AppSec IaC rule by name, then by asset
type and keywords; generates Checkov-style YAML from the XQL for rules with no match;
validates the YAML; and resolves `cspmRuleId` placeholders to rule UUIDs once the CSPM
rules are deployed. It is a reviewed workflow, not an unattended one.

**Can it migrate exceptions / dismissed and snoozed alerts?**
Yes: `exceptions --collect` reads them from Prisma, resolves each policy to its Cortex
rule (workbook id, then name, then fuzzy name with an optional prefix strip for renamed
policies), and `exceptions --update` creates one issue exception per rule / account /
expiry group, idempotently. Snoozed alerts keep their snooze end as the expiry;
dismissed ones get a configurable expiry.

**Why does the exceptions migration talk about a quota?**
Because Cortex Cloud tenants accept roughly 10 exception creations per rolling 24
hours by default (measured on a lab tenant). The tool tells you when the window
reopens and how many runs remain, but for a migration of hundreds of groups the real
answer is to have the tenant administrator raise the limit before the day. With the
limit raised, creation runs at about 10 s per exception.

**Does it manage correlation rules as well as posture rules?**
Yes, from the same workbook. Translated IAM, audit-event and network policies arrive
marked as correlation rules; `correlation --update` creates or updates them and
`cortex --update` leaves those rows alone. `correlation --collect` exports what is on
the tenant in the same layout.

**How do I stop correlation rules alerting on our own scanners?**
With the allowlist: two lookup datasets, IPs and identities, that the rules read at run
time. You manage them from a workbook, entries can expire, and changing the allowlist
does not mean editing or redeploying a single rule. The trade-off is that a rule
reading the allowlist runs Scheduled, hourly, not Real-time.

**Does the tool ship with a list of addresses it allowlists?**
Not inside the binary. A seed file of vendor scanner and platform addresses ships
beside it as a CSV; you decide whether to load it, which sources and regions to take,
and you can edit it. Nothing reaches the tenant until you have reviewed the workbook.

**Exception, exclusion, allowlist: which is which?**
An issue exception suppresses posture issues for specific resources and expires. An
issue exclusion rule silences a whole rule permanently. The allowlist keeps correlation
rules from alerting on known-good sources. Three different Cortex mechanisms; the tool
keeps the three names apart on purpose.

**Can it tag the issues correlation rules raise?**
Yes. The row's `Labels` become the issue's alert tags, which the issues table can
filter on. Turn it off with `--no-tags`.

**Does it create IaC rules too?**
Yes, from the same workbook (`Scanner = IAC`): create, replace the definition, and link
each one to its custom posture rule through `cspmRuleId`. It is how the 354 tested IaC
rules of the [cspm-rules](../../cspm-rules-preview/) library were deployed.

**What permissions does it need?**
Prisma: read for `--collect`, policy write for `--update` / `--create-standard`,
alerts read for `exceptions --collect`. Cortex: a standard or advanced API key with
rule read / write and compliance management; issue-exception management for
`exceptions --update`; correlation rule and lookup dataset management for `correlation`
and `allowlist`; cloud security policy and compliance assessment profile management for
`policy`. Exact roles in the private repository's SECURITY.md.

**Does it need Python?**
No. It ships as a binary for macOS (arm64) and Linux (x86_64) with an installation
guide per platform. Python is only needed to run from source as a licensed user.

**Does it work with rql2xql output directly?**
Yes. The translator's deployable workbook is a `cortex --update` input without
reformatting, and `exceptions --collect` can use it as the rules workbook for
policy → rule resolution.

**Can my team get it?**
See [ACCESS.md](../../ACCESS.md).
