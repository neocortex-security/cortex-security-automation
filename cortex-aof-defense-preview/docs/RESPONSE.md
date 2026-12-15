# Response — summary

**Built and deployed on both lab tenants; not yet run end to end.** A playbook runs on
every issue raised by an AOF rule.

```mermaid
flowchart TB
  START["AOF issue raised"] --> ENR["Enrich<br/>read-only"]
  ENR --> NOT["Notify: e-mail, Teams, Slack<br/>each only if configured"]
  NOT --> C1{{"Containment allowed by the playbook input?"}}
  C1 -- "yes" --> C2{{"Any containment target?"}}
  C2 -- "yes" --> C3{{"AWS automation integration present?"}}
  C3 -- "yes" --> C4{{"Does a person approve?"}}
  C4 -- "Yes" --> CONT["Contain, reversibly"]
  CONT --> RES["Report the containment result"]
  C1 -- "no" --> STOP["Nothing is changed;<br/>the run records why"]
  C2 -- "no" --> STOP
  C3 -- "no" --> STOP
  C4 -- "No" --> STOP
```

## Enrichment (read-only)

- Who read the planted credential, and when.
- What else the source address did over the look-back window.
- Other AOF issues on the same identities.

## Escalation

A tripwire issue always escalates. Any other issue escalates when two or more different
AOF rules named the same identity within two hours — the cross-rule speed check, done in
the response because a correlation rule cannot read issues. The notification then says
ESCALATE.

The platform also groups issues that name the same user into one case; on the lab, the
tripwire issue and an identity-check issue raised 26 minutes apart for the same user
arrived as one case. The playbook keeps a small record on that case so the team is told
again only when something new happens (a new rule, a new address, a first escalation),
and nobody is asked to approve the same containment twice.

## Containment

| Target | Action | Undo |
|---|---|---|
| AWS IAM user | Deny-all inline policy; its long-lived keys set Inactive | Remove the policy; set the keys Active |
| AWS IAM role | Deny for sessions issued before now | Remove the policy |

It runs only when the playbook input allows it, an AWS automation integration is present,
and a person answers Yes. The bait user, platform identities and allowlisted identities
are never targets. A tenant without the integration still gets the notification. Azure and
GCP issues are enriched and notified, not contained.
