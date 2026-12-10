# FAQ

**Where do the rules come from?**
Three sources, each marked in the entry's provenance: custom controls written by
organisations in Prisma Cloud and generalised (estate-specific values turned into
parameters); controls written to close gaps in the default Cortex Cloud rule set; and
framework requirements with no default rule. Nothing in the library is a copy of a
vendor default rule.

**Is anything in here a client's rule?**
The *intent* of many rules originated in a specific estate — that is the point of
consolidating. The *entries* are generalised: no account ids, regions, tag values,
naming conventions or other estate-specific literals; those are parameters. Rule names
are rewritten. Where a control was too specific to generalise, it is not in the
library.

**Is anything in here Palo Alto Networks' intellectual property?**
The library contains no Prisma Cloud default policy text and no Cortex Cloud default
rule text. XQL is the vendor's query language, as RQL was; writing rules in it does not
make the rules the vendor's. Where a library rule covers the same control as a default
rule, the entry says so and recommends the default.

**How often is it re-validated?**
Every library release re-runs every rule against the lab tenants; rules whose
population changes unexpectedly are investigated before release. Validation entries are
append-only so you can see a rule's history.

**What about controls Cortex Cloud cannot check?**
They are in the library as **partial**, with the gap written down. A migration that
silently drops the controls it cannot express is worse than one that documents them.
A separate coverage-gap document is available to licensed users: controls with no or
partial Cortex default, and asset types with no posture default. Re-read against the 994
posture defaults in December 2026, it lists 947 controls (155 High) and 27 asset types with
no posture default; its AI-services companion lists 99 controls and 38 AI asset types.

**Our tagging standard, regions and naming are our own. Do the rules still fit?**
Yes. Those values are parameters. You fill a values file once — tag keys, approved
regions, naming prefix, log-archive account and so on — and the fill step writes the
rules with your values, expanding each family row to one rule per asset type. The
filled rules are validated and counted on your tenant before deployment.

**What if we excluded things in our old rules, such as vendor-managed resources or certain accounts?**
Scope and exclusions are kept out of the rule text and applied at deployment. That
keeps the library generic, but it means a generic rule can flag more than your old
rule did until the scope is set; the count run before deployment shows the difference.

**We want our own policies back exactly, not a generic set.**
That is what the parameterised corpus is for: every source translation with
estate-specific values replaced by placeholders, kept per client. The library is the
generic set; the corpus is the record.

**What is the IaC-to-CSPM mapping?**
A check-by-check mapping of the default IaC rules that had no linked posture rule to
the posture rule that checks the same control at run time: a Cortex default, a library
rule, or one of 100 rules written for the purpose. It also records which IaC checks
cannot be posture rules and why (data not collected, no asset type, build-time only).

**Why can some IaC checks never be posture rules?**
Three reasons. The attribute is not collected at run time; there is no Cortex asset
type for the resource; or the check is about the code itself (a lifecycle setting, a
hard-coded secret) and has no run-time equivalent.

**Does the library come with IaC rules?**
Yes: 354 IaC rules created and tested on a lab tenant, written from the library's posture
rules and from Cortex default posture rules that had no IaC counterpart. Each is validated
through the tenant's AppSec validation API and tested with a failing and a passing
Terraform resource. They deploy with the posture rules through the same workbook.

**Why are some IaC rules not linked to a posture rule?**
A custom IaC rule can be linked only to a custom posture rule. The 44 written from
Cortex default posture rules check the same control but cannot carry the link; 7 more
check attributes Cortex does not collect at run time, so there is no posture rule to
link to.

**Why do some posture rules have no IaC rule?**
Either Terraform cannot express the check (runtime state, an attribute it does not
expose, a check across two resources), or the attribute or query shape has not been
handled yet. The reason is recorded for every rule, and the second group shrinks with
each release.

**Does the library cover post-quantum cryptography?**
Yes, from this release: 9 rules find classical public-key cryptography in AWS, Azure and GCP - KMS keys,
TLS policies on load balancers, private certificate authorities and certificates. Seven point at something
that can be changed today; two are inventory for services with no post-quantum option yet and are deployed
disabled. Internet-facing services observed without post-quantum key exchange are not posture rules (the rule
API does not accept their asset type); they are reported on a dashboard instead.

**How do I deploy it?**
With `cspm-rules-manager cortex --update` from the delivered workbook, after filling the
per-tenant parameter file. One reviewed run; refusals (rule API not yet accepting a
type id, for instance) are reported per rule.

**Can I get just the rules for one cloud?**
Yes; the workbook filters by cloud and family, and licensing is for the library as a
whole.

**Can my team get it?**
See [ACCESS.md](../../ACCESS.md).
