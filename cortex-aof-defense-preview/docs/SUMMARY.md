# AOF Defense Layer — the solution on one page

**What it is.** Content for a Cortex Cloud tenant that defends a cloud estate (AWS, Azure,
GCP) against agentic offensive frameworks: tools in which AI agents find credentials, test
them and move through cloud accounts on their own, in minutes. It answers two questions:
what could such an agent find and use here, and would we see it act — how fast, and what
happens then?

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
| Assess, record | A script, two playbooks, a dashboard, a risk register per cloud | Where the estate stands today and how it moves |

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
  from the cloud's side and undone.
- Containment of a person at an identity provider, on a test person: suspended, signed out, a new sign-in refused,
  undone.
- An allowlist entry made from the playbook's question.
- Nearly every act rule has a baseline of zero alerts a day.

**Not yet shown.**

- No rule has fired on a purpose-built fixture. On Azure and GCP only the bait has been tested by a deliberate act.
- Containing a person at a second identity provider is built and has not been run.
- How often the AI note is right is not measured. No agent is built: the note is a prompt, not an investigator.

**Where to read more.** [CHAINS.md](CHAINS.md), [METHOD.md](METHOD.md), [RESPONSE.md](RESPONSE.md),
[STATUS.md](STATUS.md), [FAQ.md](FAQ.md). The design document, the rule catalogue and the deployment guide are in
the private repository.
