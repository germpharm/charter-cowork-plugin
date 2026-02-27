---
name: privilege-aware-logging
description: >
  Guidance on audit chain logging in contexts where legal privilege may apply. Use
  when the AI agent is operating under attorney direction, performing legal research,
  assisting with litigation preparation, conducting IP due diligence, analyzing
  contracts, or working in any context where attorney-client privilege or work product
  doctrine could be relevant. Also activate when establishing organizational logging
  policies for enterprise deployments.
---

# Privilege-Aware Logging

Charter's audit chain is designed to be comprehensive and tamper-evident. These
are strengths for governance and accountability. However, the same properties that
make the chain valuable for audit purposes can create complications in legal
contexts where privilege protections apply.

This skill provides practical guidance for navigating the intersection of
governance logging and legal privilege. It does not provide legal advice.
Organizations should consult qualified counsel on their specific logging policies.

## When Chain Entries May Be Discoverable

### Business Records Doctrine

Automated audit trails created in the ordinary course of business are likely
classifiable as business records under Federal Rules of Evidence 803(6). This
means:

- **They are admissible as evidence** in legal proceedings, even though they are
  hearsay, because they meet the business records exception requirements:
  regularly conducted activity, made at or near the time of the event, by a person
  with knowledge (or in this case, an automated system), and kept as a regular
  practice.

- **They may be subject to discovery** in litigation. Opposing parties can request
  production of audit chain entries as part of the discovery process, just as they
  can request production of other business records.

- **This is generally a feature, not a bug.** For routine governance -- tracking
  decisions, recording approvals, documenting compliance -- having admissible,
  trustworthy records is exactly what the audit chain is designed to provide.

### Implications for Routine Operations

For day-to-day governed operations (financial transactions, healthcare workflows,
educational record-keeping, general business operations), the chain's
comprehensive nature is an asset. It demonstrates:

- Good governance practices
- Documented decision-making processes
- Compliance with regulatory requirements
- Accountability and transparency

There is no privilege concern with routine governance logging. Log freely and
comprehensively.

## When to Exercise Caution

### Attorney-Client Privilege

When an AI agent operates under attorney direction, certain communications and
work products may be protected by attorney-client privilege. The privilege covers:

- Communications between attorney and client (or attorney and client's agents,
  which may include AI systems) made for the purpose of seeking or providing
  legal advice.
- The privilege belongs to the client, not the attorney.
- The privilege can be waived by disclosure to third parties.

### Work Product Doctrine

The work product doctrine (Hickman v. Taylor, Fed. R. Civ. P. 26(b)(3)) protects
materials prepared in anticipation of litigation. This may include:

- Legal analysis and strategy documents
- Litigation preparation materials
- IP due diligence findings
- Contract analysis performed in connection with anticipated disputes
- Investigation summaries prepared at attorney direction

### The Logging Tension

The tension arises because Charter's chain is designed to record *everything*
the agent does, comprehensively and immutably. When the agent is performing
privilege-sensitive work, this comprehensive logging can:

1. **Create a detailed record** of legal strategy, analysis, and reasoning that
   the attorney intended to keep privileged.
2. **Make privilege claims harder to sustain** because the chain demonstrates
   broad, routine logging rather than selective, privilege-conscious documentation.
3. **Risk waiver** if the chain is shared, exported, or accessed by parties
   outside the privilege relationship.

## Practical Guidance

### Log Actions, Not Strategy

When operating in a potentially privilege-sensitive context:

**Do log:**
- What actions were taken (files read, searches performed, documents generated)
- When the actions occurred
- Which governance rules were applied
- Human approval decisions and their timestamps

**Do not log:**
- Why the attorney asked for a specific analysis
- Legal strategy or tactical reasoning
- Attorney mental impressions or conclusions
- The substance of attorney-client communications about legal advice

**Example -- appropriate chain entry:**
```json
{
  "event_type": "decision_made",
  "description": "Reviewed 47 patent filings in biotech sector per authorized request",
  "data": {
    "action": "document_review",
    "scope": "patent_filings",
    "count": 47
  }
}
```

**Example -- inappropriate chain entry:**
```json
{
  "event_type": "decision_made",
  "description": "Reviewed 47 patent filings to assess infringement risk for litigation against CompetitorX, attorney believes claims 3 and 7 are vulnerable",
  "data": {
    "strategy": "identify weak claims for invalidity challenge",
    "attorney_assessment": "high likelihood of success on claim 7"
  }
}
```

The first entry records what was done. The second entry records legal strategy
and attorney mental impressions that should remain privileged.

### Keep Privileged Context in Separate Channels

Attorney-client communications about legal strategy should occur outside the
Charter audit chain:

- Use privileged communication channels (encrypted email, secure messaging,
  in-person meetings) for legal strategy discussions.
- Do not instruct the AI agent to record legal strategy in the chain.
- If the agent needs context about legal strategy to perform its work, provide
  that context through session instructions that are not chain-logged, not
  through chain-recorded conversations.

### The Chain's Comprehensive Nature Works Against Privilege Claims

Courts evaluate privilege claims in part based on whether the party took
reasonable steps to maintain confidentiality. A chain that logs everything --
including legal strategy and attorney impressions -- demonstrates that the
organization did *not* take reasonable steps to segregate privileged material
from routine business records.

This means: if privileged content enters the chain, the privilege claim for
that content is weakened, and potentially the privilege claim for related
content is also weakened (subject-matter waiver).

### Establish Logging Policies Before the Need Arises

Organizations should establish clear policies that distinguish:

1. **Routine governance logging:** All operational decisions, approvals,
   compliance actions, and audit events. These are logged comprehensively
   in the chain. No privilege concern.

2. **Privilege-sensitive work:** Legal research, litigation preparation,
   IP analysis under attorney direction, contract disputes. These require
   modified logging: actions logged, strategy excluded.

3. **Fully privileged communications:** Attorney-client consultations about
   legal strategy. These are not logged in the chain at all. They occur in
   separate privileged channels.

The policy should be documented, communicated to all agents (human and AI),
and applied consistently. Inconsistent application undermines both governance
and privilege.

## Enterprise Considerations

### Chain Custody and Control

In enterprise deployments, the audit chain is:

- **Signed with the organization's private key** -- establishing the organization
  as the chain's custodian.
- **Stored locally** -- the chain never leaves the organization's control unless
  explicitly exported.
- **Access-controlled** -- only authorized personnel can read the chain.

These properties support confidentiality. The chain's existence does not
automatically make its contents discoverable. Discovery requires a legal process
(subpoena, document request) and the organization retains the ability to assert
privilege over specific entries before production.

However, if the chain is exported, shared with third parties, or stored in a
cloud environment with broad access, confidentiality protections weaken and
privilege claims become harder to sustain.

### Recommended Enterprise Configuration

For organizations with regular legal work:

1. **Maintain separate governance domains** for routine operations and legal work.
   Use the standard domain (general, finance, healthcare, education) for routine
   operations with full logging. Use a designated configuration for legal work
   with action-only logging.

2. **Train AI agents** to recognize when they are operating in a privilege-sensitive
   context and adjust logging behavior accordingly.

3. **Implement chain access controls** that restrict who can read chain entries
   from privilege-sensitive sessions.

4. **Document the logging policy** and include it in the organization's information
   governance framework.

5. **Review with counsel** -- have the logging policy reviewed by qualified
   attorneys familiar with both e-discovery and AI governance.

## Important Disclaimer

This skill provides general guidance on the intersection of automated audit
logging and legal privilege. It does not constitute legal advice. The application
of privilege doctrines varies by jurisdiction, case law is evolving rapidly in
the AI context, and specific facts matter enormously.

Organizations should:
- Consult qualified legal counsel on their specific logging policies
- Stay current with evolving case law on AI-generated records and privilege
- Establish policies proactively, before litigation or regulatory action arises
- Review and update policies regularly as both law and technology change

The goal of this skill is awareness, not legal compliance. Awareness enables
organizations to ask the right questions of their counsel. Counsel provides the
answers.
