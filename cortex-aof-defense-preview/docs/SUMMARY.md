# AOF Defense Layer — the solution in short

**The problem.** An agentic offensive framework (AOF) is a tool in which AI agents run an attack on their own: an
operator types a goal, and the agents search, act, record what they learn and try again until the goal is met. ARTEX is
the best known. Threat reports describe such tools finding credentials, testing them and moving through cloud accounts
in minutes.

**The answer.** The AOF Defense Layer is content for a Cortex Cloud tenant that answers two questions about a cloud
estate on AWS, Azure and GCP:

1. What could such an agent find and use here? (conditions, read from the asset inventory)
2. Would we see it act, how fast, and what happens then? (acts, read from the audit log; bait; response)

```mermaid
flowchart LR
  MAP["MAP<br/>what an agent could use<br/>posture rules, hourly checks"] --> DET["DETECT<br/>what an agent does<br/>rules on the audit log"]
  BAIT["BAIT<br/>a planted credential<br/>nobody should touch"] --> DET
  DET --> RESP["RESPOND<br/>enrich, AI note,<br/>notify in minutes"]
  RESP --> PERSON["A PERSON DECIDES<br/>contain, allowlist,<br/>or close"]
  MAP --> ASSESS["ASSESS AND RECORD<br/>dashboard, daily report,<br/>risk register"]
  DET --> ASSESS
```

| Part | What is deployed (lab production tenant) | What it gives |
|---|---|---|
| Map | 32 posture rules in one compliance standard; 7 of them again as hourly checks | The exposures an agent would use first, per attack step, found within the hour for the worst |
| Detect | 22 correlation rules on the cloud audit log | The acts themselves: key probing, failure patterns, several kinds of chain act by one identity |
| Bait | In each cloud one credential that can do nothing, and a critical rule on its use (on Azure also on a read of the planted secret) | A signal with no innocent explanation |
| Respond | A playbook, four scripts, one AI prompt | A report by e-mail, Teams or Slack: who read the bait, what the identity did, whether the inventory knows it, whether the address is a known platform's; an AI note with a verdict and next checks; then a containment question a person answers from the mail |
| Assess, record | A script, two playbooks, a dashboard with a printable report, a risk register per cloud | Where the estate stands today and how it moves |

**The path it is built around.** One path is worked per cloud. It starts after entry and has six steps, the path the
published threat reports describe most often: a credential found in configuration, then used. A *condition* is a state
of a resource and is found by a posture rule; an *act* is something done and is found by a correlation rule.

```mermaid
flowchart LR
  S1["1 Reach an open<br/>entry point<br/><i>condition</i>"]:::cond --> S2["2 Read a credential<br/>from configuration<br/><i>condition</i>"]:::cond
  S2 --> S3["3 Validate and probe<br/>the credential<br/><i>act</i>"]:::act
  S3 --> S4["4 Use the long-lived<br/>credential<br/><i>condition and act</i>"]:::both
  S4 --> S5["5 Cross a trust<br/>boundary<br/><i>condition and act</i>"]:::both
  S5 --> S6["6 Escalate through<br/>workload identities<br/><i>condition and act</i>"]:::both
  classDef cond fill:#e3edf7,stroke:#4a6785
  classDef act fill:#fbe9d0,stroke:#b5762a
  classDef both fill:#e6f0e0,stroke:#5c8a4a
```

| Step | What the attacker does | What the layer looks for |
|---|---|---|
| 1 | Reaches an unauthenticated entry point | A function URL or HTTP trigger with no authorisation, a service anyone can invoke |
| 2 | Reads a credential from configuration | Secret-like values in function variables, task definitions, stack parameters, parameter stores, app settings, disks, code |
| 3 | Validates and probes the credential | Probing calls in the audit log: an act, so there is no condition to find beforehand |
| 4 | Uses the long-lived credential from outside | Active long-lived keys and client secrets; their use from an address |
| 5 | Crosses a trust boundary | Trust to other accounts, tenants or identity providers without scoping |
| 6 | Escalates through workload identities | Pass-role on everything; administrative roles on workloads and service accounts |

The path organises the rules, the register and the tests. It is not a prediction: an agent takes whatever way the facts
open, so no rule depends on the order, and each act is detected by itself.

**The rules it is built on.**

- Detection is fixed queries. A model advises a person in the notification and decides nothing.
- Nothing is changed without a person: containment and allowlist entries are proposed, then approved. A target is
  looked up before it is changed, a dry run comes first, and every containment can be undone.
- Known platforms are allowlisted by exact value, with an expiry; the bait is never allowlisted.
- Every claim is marked as measured, read, judged or only built. Nothing is called proven until it has fired.

**Measured on the lab (December 2026).**

- Bait credential used on AWS: critical issue after 76 seconds. On Azure (the bait used, or the planted secret
  read) and on GCP: critical issue 10 to 22 minutes after the use.
- A call with an attack framework's user agent: issue after 5 minutes 10 seconds.
- Hourly checks: 13 issues at their first run.
- Response, end to end: an enriched report with an AI note, every use of the bait notified, containment approved
  from the mail and carried out, a refusal recorded with nothing changed, and the issue resolved either way.
- Containment on all three clouds, each on a test identity: proposed, approved from the mail, carried out, checked
  from the cloud's side and undone. On AWS a user and a role, on Azure an application and a user, on GCP a service account.
- Containment of a person at an identity provider, on a test person: suspended, signed out, a new sign-in refused,
  undone.
- An allowlist entry made from the playbook's question.
- Nearly every act rule has a baseline of zero alerts a day.

**Not yet shown.**

- No rule has fired on a purpose-built fixture. On Azure and GCP only the bait has been tested by a deliberate act.
- Containing a person at a second identity provider is built and has not been run.
- Disabling an Azure user stops new sign-ins, not a session that is already open: in the test it could have gone on for
  up to 47 minutes. The mail that asks for approval says so. On AWS the open session was cut off within about a minute.
- How often the AI note is right is not measured. No agent is built: the note is a prompt, not an investigator.

**Where to read more.** [CHAINS.md](CHAINS.md), [METHOD.md](METHOD.md), [RESPONSE.md](RESPONSE.md),
[STATUS.md](STATUS.md), [FAQ.md](FAQ.md). The design document, the rule catalogue and the deployment guide are in
the private repository.
