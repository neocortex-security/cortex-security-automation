# Response — summary

**Runs on every AOF issue of both lab tenants** (since 18 December 2026): the issue is
enriched, an AI triage note is added, and a report is mailed. Containment and allowlisting
are proposed and wait for a person. Run end to end, from the bait being used to the
identity contained, or the containment declined, and the issue resolved - on AWS, Azure
and GCP, and for a person at an identity provider (state: 24 December 2026).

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
never shown as empty. Who read the bait is read on AWS. On Azure a read of the planted
secret raises its own critical issue, which names the reader. For a use of the Azure or
GCP bait the report says the readers were not read and names where to look.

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
| Azure user | Account disabled; sign-in sessions revoked | Enable the account |
| Azure service principal | Sign-in disabled | Enable it |
| GCP service account | Disabled: its keys give no new token | Enable it |
| A person at an identity provider | Suspended and signed out | Unsuspend |

It runs only when the playbook input allows it, an automation integration for the target's
cloud is present, and a person answers Yes. The bait, platform identities and allowlisted
identities are never targets. A tenant without the integration still gets the notification.

Five safeguards, each added after something seen on the lab:

- Only what the enrichment of that issue proposed can be contained; nothing typed by hand
  is accepted in its place.
- An Azure, GCP or identity provider target is looked up first, and nothing is changed
  unless what is found is the identity the audit log named and not a protected one.
- A dry run lists the calls without making them, set per cloud. It is the default for Azure, GCP and
  identity provider targets, and a containment started by hand is a dry run unless it says
  otherwise.
- The list of protected identities can be added to, never shortened.
- A call that timed out is reported as unknown, not as failed, with an instruction to check
  the target: a timed-out call may have been carried out.

Carried out on a test identity in each of the three clouds from an answer given in the
mail, checked from the cloud's side, and undone; a No was recorded with nothing changed.
Either way the person is told by mail and the issue is resolved.

Containment and access that is already open are two things. On AWS the policy also applies to open sessions: in the test
one was refused within about a minute. Disabling an Azure user stops new sign-ins only: a token issued before works until
it expires, up to 47 minutes in the test. The question and the result mail say which of the two applies, and what else to
remove. Every mail names the tenant that sent it, for owners with several.

People are a separate case. A person seen on a bait issue - a cloud user, or the person
behind a single sign-on session - can be suspended at the identity provider they sign in
with, which blocks new sign-ins to every cloud and application behind it at once. A cloud
session that is already open runs until it expires, so the cloud's own containment is
proposed beside it where there is one. This is built for two identity providers, off by
default and limited to e-mail domains the owner lists. On one of them it was carried out on
a test person from an answer given in the mail - suspended, signed out, a new sign-in
refused - and undone; on the other it has not been run.

## The allowlist question

The allowlist silences every rule that reads it for one identity, so an entry made from an
issue follows fixed rules: never for the bait, a chain or an escalated issue; only for an
identity the asset inventory holds; a person answers, by e-mail or in the case; one exact
entry with an expiry and a comment naming the issue. Off by default. The question has been
sent on both lab tenants, and an entry has been made from a Yes in the e-mail on each.
