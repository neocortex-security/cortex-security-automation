# Response — summary

**Runs on every AOF issue of both lab tenants** (since 18 December 2026): the issue is
enriched, an AI triage note is added, and a report is mailed. Containment and allowlisting
are proposed and wait for a person. Run end to end on both tenants, from the bait being
used to the identity contained, or the containment declined, and the issue resolved.

```mermaid
flowchart TB
  START["AOF issue raised"] --> ENR["Enrich<br/>read-only, fixed queries"]
  ENR -- "fails" --> FB["Fallback notification:<br/>the issue as it is"]
  ENR --> AI["AI triage note<br/>advice only"]
  AI --> NOT["Notify: e-mail, Teams, Slack<br/>each only if configured"]
  NOT --> C1{{"Containment allowed,<br/>a target, an integration?"}}
  C1 -- "yes" --> C4{{"Does a person approve?"}}
  C4 -- "Yes" --> CONT["Contain, reversibly"]
  C1 -- "no" --> AL
  C4 -- "No" --> AL
  CONT --> AL{{"Known identity, not the bait,<br/>not escalated?"}}
  AL -- "yes" --> ASK{{"Ask a person:<br/>allowlist it?"}}
  ASK -- "Yes" --> ADD["One exact entry<br/>that expires"]
  AL -- "no" --> DONE["Done"]
  ASK -- "No, or no answer" --> DONE
  ADD --> DONE
  FB --> DONE
```

## The report (read-only enrichment)

- Who read the planted credential, and when.
- What the issue's own identity did in the audit log over the last days: operations,
  accounts, source addresses, tools.
- Whether the platform's asset inventory already holds the identity, and as what. The
  cloud's own console or shell is proposed only when it does not.
- Whether the source address is a published address of a security platform the owner
  listed.
- What else the source address did, and other AOF issues on the same identities.
- Next steps for the reader, the query behind the report, and a link to the tenant's own
  view of the source address.

A query that fails is tried once more; a part that could not be read says so, and is
never shown as empty. Who read the bait is read on AWS; for the Azure and GCP bait the
report says it was not read and names where to look.

Every query of the enrichment was measured for its cost, and the costly ones are bounded,
so a tenant's daily query allowance is not spent by a burst of issues.

## Escalation and notification

A tripwire issue always escalates, and every use of the bait is notified. Any other issue
escalates when several different AOF rules named the same identity within a short window —
the cross-rule speed check, done in the response.

The platform groups issues that name the same user into cases. The playbook keeps a small
record on the case so that, for rules other than the tripwire, the team is told again only
when something new happens (a new rule, a new address, a first escalation), and nobody is
asked to approve the same containment twice.

## The AI triage note

After the enrichment, the tenant's built-in model is asked for a verdict, up to three
reasons and up to three next checks. Two guards hold it in place:

| Guard | What it does |
|---|---|
| Before the model | It is given one line the enrichment script wrote: fixed words and values that passed a character check. No description, no user agent, no resource name — the adversary can choose those |
| After the model | A script accepts three verdicts only, cuts and escapes the text, and marks the note as advice |

No decision reads the answer. The step can be switched off, and the notification goes out
without it when it fails. On the lab it answers in seconds; how often its verdict is right
has not been measured.

## Containment

| Target | Action | Undo |
|---|---|---|
| AWS IAM user | Deny-all inline policy; its long-lived keys set Inactive | Remove the policy; set the keys Active |
| AWS IAM role | Deny for sessions issued before now | Remove the policy |

It runs only when the playbook input allows it, an AWS automation integration is present,
and a person answers Yes. The bait user, platform identities and allowlisted identities
are never targets. A tenant without the integration still gets the notification. Azure and
GCP issues are enriched and notified, not contained. Carried out on both lab tenants from
an answer given in the mail, and undone; a No was recorded with nothing changed. Either way
the person is told by mail and the issue is resolved.

## The allowlist question

The allowlist silences every rule that reads it for one identity, so an entry made from an
issue follows fixed rules: never for the bait, a chain or an escalated issue; only for an
identity the asset inventory holds; a person answers, by e-mail or in the case; one exact
entry with an expiry and a comment naming the issue. Off by default. The question has been
sent on the lab, and an entry has been made from a Yes in the e-mail.
