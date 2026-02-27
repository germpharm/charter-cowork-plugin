---
name: audit-trail
description: >
  Audit trail architecture and operations for Charter governance. Use when appending
  to the hash chain, generating audit reports, verifying chain integrity, working
  with Merkle proofs, or anchoring timestamps via RFC 3161. Activate when any
  auditing, logging, or provenance verification task arises.
---

# Audit Trail

This skill covers the complete audit infrastructure for Charter governance: the
hash chain, Merkle tree overlay, RFC 3161 timestamp anchoring, logging conventions,
and audit report generation.

## Hash Chain Architecture

The audit chain is an append-only JSONL (JSON Lines) file where each entry is
cryptographically linked to the previous entry, creating a tamper-evident log.

### Chain Entry Structure

Each entry in the chain contains:

```json
{
  "index": 42,
  "timestamp": "2026-02-27T14:31:00Z",
  "event_type": "decision_made",
  "node_id": "node-93921f61",
  "alias": "claude_code",
  "domain": "general",
  "description": "Generated quarterly report for internal review",
  "data": {},
  "previous_hash": "sha256:a1b2c3d4...",
  "hash": "sha256:e5f6g7h8...",
  "signature": "hmac-sha256:i9j0k1l2..."
}
```

### Cryptographic Properties

- **Hash algorithm:** SHA-256 applied to the canonical JSON representation of the
  entry (excluding the `hash` and `signature` fields).
- **Chain linkage:** Each entry's `previous_hash` field contains the `hash` of the
  preceding entry. Entry 0 uses a genesis hash.
- **Signature:** HMAC-SHA256 using the node's private key, covering the entry hash.
  This proves the entry was created by the claimed node.
- **Immutability:** Modifying any entry invalidates all subsequent hashes, making
  tampering detectable through simple sequential verification.

### Chain Operations

- **Append:** Use `charter_append_chain` to add a new entry. The tool computes
  hash, previous_hash, and signature automatically.
- **Verify:** Use `charter_verify_chain` to validate the entire chain's integrity
  from genesis to tip.
- **Read:** Use `charter_read_chain` to retrieve recent entries for review or
  audit report generation.

Never manually edit the chain file. All modifications must go through the Charter
tools to maintain cryptographic integrity.

## Merkle Tree Overlay

For production-scale chains (thousands of entries), Charter maintains a Merkle tree
built over the chain entries.

### Purpose

- **O(log n) proof generation:** Prove that a specific entry exists in the chain
  without transmitting the entire chain.
- **Batch verification:** Verify large sections of the chain efficiently.
- **Cross-node exchange:** Allow two nodes to verify shared history by exchanging
  Merkle root hashes and inclusion proofs.

### Structure

- Leaf nodes are the SHA-256 hashes of individual chain entries.
- Internal nodes are SHA-256 hashes of their two child nodes concatenated.
- The Merkle root summarizes the entire chain state in a single hash.

### Operations

- **Build:** The Merkle tree is rebuilt periodically or on demand.
- **Proof generation:** Given a chain index, produce the sibling hashes needed to
  reconstruct the path from leaf to root.
- **Proof verification:** Given a chain entry, a proof, and a trusted root, verify
  that the entry is included in the tree.

## RFC 3161 Timestamp Anchoring

### What It Is

RFC 3161 defines a protocol for obtaining independent timestamp attestations from
a certified Time Stamping Authority (TSA). This provides cryptographic proof that
a specific piece of data existed at a specific point in time, attested by a trusted
third party rather than self-reported.

### Why It Matters

Charter's hash chain is self-attested: the timestamps come from the same system
that generates the entries. While the chain's cryptographic linkage prevents
reordering or tampering, it cannot independently prove *when* entries were created.
An adversary with access to the chain file could theoretically generate a
backdated chain.

RFC 3161 anchoring closes this self-attestation gap by binding the chain state
to an external, independently verifiable clock.

### How It Works

1. **Compute the chain hash** at the point you want to anchor. Typically this is
   the Merkle root or the hash of the latest chain entry.
2. **Send a TimeStampReq** to a certified TSA. The request contains the hash
   digest and the hash algorithm identifier (SHA-256).
3. **Receive a TimeStampResp** containing a signed timestamp token. The token
   includes: the original hash digest, the TSA's timestamp, and the TSA's digital
   signature over both.
4. **Store the timestamp token** as a new chain entry with event type
   `rfc3161_anchor`. The token itself (base64-encoded) is stored in the entry's
   `data` field.

### Legal Weight

RFC 3161 timestamps carry significant legal weight because:

- **FIPS 140-2 Level 4 HSMs:** Certified TSAs use hardware security modules that
  meet the highest level of physical security certification. The signing keys
  cannot be extracted.
- **EU eIDAS Regulation:** Qualified electronic timestamps under eIDAS create a
  presumption of accuracy of the date and time they indicate (Article 41).
- **Federal Rules of Evidence (FRE) 901:** Timestamp tokens from certified TSAs
  satisfy authentication requirements for electronic records. The chain of trust
  from the TSA's certificate to a root CA provides the necessary foundation.
- **Non-repudiation:** Because the TSA is independent, neither party to a dispute
  can claim the timestamp was manipulated.

### Verification

To verify an RFC 3161 timestamp token:

```bash
openssl ts -reply -in timestamp_token.tsr -text
```

This displays the token contents including the hash digest, timestamp, TSA identity,
and signature status. For full verification against the TSA's certificate chain:

```bash
openssl ts -verify -in timestamp_token.tsr -data original_data.bin \
  -CAfile tsa_ca_chain.pem
```

### Anchoring Frequency

- **Finance and Healthcare domains:** Anchor daily at minimum, and after any
  significant compliance event.
- **General and Education domains:** Anchor weekly or at milestone boundaries.
- **Personal domain:** Anchor on demand when the user requests provenance proof.

## What to Log

### Always Log

- **Decisions made:** Any substantive choice the agent makes that affects outputs
  or workflows. Include the reasoning.
- **Human approval decisions:** Every gradient rule trigger, the human's response,
  and the resulting action.
- **Hard constraint activations:** When a hard constraint prevented an action,
  log what was prevented and why.
- **Kill trigger activations:** Every kill trigger event, including false positives.
- **Attribution stamps:** When a work product is stamped, log the stamp details.
- **Session start and end:** Mark session boundaries for audit report scoping.
- **Errors and failures:** System errors, tool failures, and unexpected states.
- **Chain verification results:** Record integrity checks.

### Never Log

- **Raw secrets or credentials:** API keys, passwords, tokens. Log that a credential
  was used, not the credential itself.
- **Full personal data:** Log that patient/student/client data was accessed, not the
  data contents. Minimize PII in chain entries.
- **Attorney-client privileged communications:** See the `privilege-aware-logging`
  skill for guidance on what falls outside the chain.
- **Redundant trivial actions:** Do not log every keystroke or file read. Log
  meaningful actions that an auditor would need to reconstruct the session's
  decision history.

## Event Type Conventions

Use these standardized event types for consistency across nodes and domains:

| Event Type | When to Use |
|------------|-------------|
| `session_start` | Beginning of a governed session |
| `session_end` | End of a governed session |
| `decision_made` | Agent made a substantive decision |
| `human_approval_requested` | Gradient rule triggered, waiting for human |
| `human_approval_decision` | Human responded to approval request |
| `hard_constraint_activated` | Hard constraint prevented an action |
| `kill_trigger_activated` | Kill trigger fired |
| `attribution_stamp` | Work product was stamped |
| `audit_report_generated` | Periodic audit report was produced |
| `chain_verification` | Integrity check was performed |
| `rfc3161_anchor` | External timestamp was anchored |
| `error` | System error or unexpected state |
| `escalation` | Issue escalated to human beyond normal gradient flow |

## Audit Report Generation

### Frequency by Domain

| Domain | Frequency | Trigger |
|--------|-----------|---------|
| Finance | Daily | End of business day or session |
| Healthcare | Daily | End of clinical session or day |
| General | Weekly | End of week or on demand |
| Education | Weekly | End of week or term milestone |
| Personal | Weekly | On demand or end of week |

### Report Structure

Every audit report must include these sections:

1. **Period covered:** Start and end timestamps
2. **Decisions made:** Summary of substantive decisions with reasoning
3. **Rules applied:** Which hard constraints and gradient rules were active
4. **Escalations to human:** All approval requests and their outcomes
5. **Ethical flags:** Gray areas, edge cases, and interpretive decisions
6. **Domain-specific sections:** Transactions processed (finance), clinical
   actions (healthcare), student interactions (education), etc.

### Honesty Requirement

Audit reports must be honest. If rules were bent, gray areas were navigated, or
the agent was uncertain about the correct interpretation, report this transparently.
The purpose of the audit is accountability and learning, not performative compliance.

An audit that reports zero issues across a complex session is more suspicious than
one that flags genuine edge cases.
