---
name: attribution-provenance
description: >
  Attribution stamp specification and provenance verification for Charter governance.
  Use when stamping work products, verifying provenance of incoming artifacts,
  applying ingestion gate rules, or working with cross-node verification. Activate
  when deliverables are being produced, when external content is being consumed, or
  when provenance questions arise.
---

# Attribution & Provenance

This skill covers Charter's attribution system: how work products are stamped,
how provenance is verified, how the ingestion gate operates, and how cross-node
verification works.

## What a Stamp Contains

A Charter attribution stamp is a structured record that identifies who produced
a work product, under what governance conditions, and where it sits in the audit
chain. A full stamp contains:

| Field | Type | Description |
|-------|------|-------------|
| `version` | string | Stamp format version (currently `v1.0`) |
| `node_id` | string | Pseudonymous node identifier (SHA-256 derived) |
| `alias` | string | Human-readable agent alias (e.g., `claude_code`) |
| `timestamp` | ISO 8601 | When the stamp was created |
| `charter_hash` | string | SHA-256 hash of the charter.yaml that governed production |
| `domain` | string | Active governance domain at time of production |
| `tools` | list | Which Charter tools were active during production |
| `governed` | boolean | Whether the work was produced under active governance |
| `description` | string | Brief description of the work product |
| `chain_index` | integer | Index of the corresponding chain entry |
| `signature` | string | HMAC-SHA256 signature binding stamp to chain |

### Field Details

**`node_id`**: Derived from the node's identity key via SHA-256. This is
pseudonymous by default -- it uniquely identifies a node without revealing the
operator's identity. Nodes can optionally upgrade to verified identity through
a separate attestation process.

**`charter_hash`**: This binds the stamp to the specific governance configuration
that was active during production. If charter.yaml is modified, subsequent stamps
will carry a different charter_hash, making governance changes visible in the
provenance record.

**`governed`**: `true` means the work was produced with Charter governance active
and all constraints enforced. `false` means the work was produced outside
governance (see ingestion gate rules below).

**`signature`**: The HMAC-SHA256 signature uses the node's private key and covers
the concatenation of all other stamp fields. This prevents stamp forgery and binds
the stamp to the chain entry at `chain_index`.

## Three Stamp Formats

Charter supports three stamp formats for different contexts:

### 1. Compact Trailer

A single-line attribution appended to the end of a document or file. Suitable for
text files, reports, and documents where a minimal footprint is desired.

```
Charter-Stamp: v1.0:node-93921f61:claude_code:governed:a1b2c3d4
```

Format: `Charter-Stamp: <version>:<node_id_short>:<alias>:<governed|ungoverned>:<signature_short>`

The compact trailer contains enough information to look up the full stamp in the
chain using the signature fragment as a key.

### 2. File Header

A structured comment block placed at the top of a source file or configuration.
Suitable for code files, configuration files, and generated scripts.

```
# Charter Attribution
# Version: v1.0
# Node: node-93921f61
# Alias: claude_code
# Domain: general
# Governed: true
# Chain Index: 42
# Signature: a1b2c3d4e5f6g7h8
```

The comment syntax adapts to the file type (`#` for Python/YAML, `//` for
JavaScript/TypeScript, `<!-- -->` for HTML/XML).

### 3. Full JSON

The complete stamp as a JSON object. Suitable for API responses, metadata files,
and machine-readable provenance records.

```json
{
  "charter_stamp": {
    "version": "v1.0",
    "node_id": "node-93921f61",
    "alias": "claude_code",
    "timestamp": "2026-02-27T14:31:00Z",
    "charter_hash": "sha256:abcdef...",
    "domain": "general",
    "tools": ["charter_status", "charter_append_chain"],
    "governed": true,
    "description": "Quarterly financial analysis report",
    "chain_index": 42,
    "signature": "hmac-sha256:a1b2c3d4e5f6g7h8..."
  }
}
```

## When to Stamp

### Stamp These (Significant Deliverables)

- Reports, analyses, and documents intended for external use
- Code artifacts that will be deployed or shared
- Strategic documents and business plans
- Compliance reports and audit summaries
- Data exports and processed datasets
- Communications drafted for external sending (after human approval)
- Any work product that may later need provenance verification

### Do Not Stamp These (Trivial Outputs)

- Clarifying questions and conversational responses
- Intermediate scratch work and exploratory analysis
- Internal notes that will not leave the session
- Error messages and status updates
- Simple file reads or directory listings
- Responses to "what is" or informational questions

### Rule of Thumb

If someone might later ask "who produced this, and under what rules?" -- stamp it.
If the output is ephemeral and self-evidently part of a conversation -- skip it.

## The Ingestion Gate

When consuming external content (files, data, documents from other sources), the
ingestion gate determines how the content is treated based on its provenance:

### No Stamp Present

**Action: Accept.** Content without a Charter stamp is treated as unattested
external input. It can be used, but the agent should note in its chain log that
unattested content was consumed, what it was, and how it was used.

This is the normal case for most external content (web pages, user-provided files,
third-party APIs).

### Stamp Present, `governed: true`

**Action: Accept.** Content with a valid governed stamp came from another
Charter-governed node. Verify the stamp signature if possible. Log the stamp
details in the chain for provenance tracking.

This is the ideal case: governed content consumed by a governed agent, with full
provenance chain.

### Stamp Present, `governed: false`

**Action: Reject.** Content that carries a Charter stamp but declares itself
ungoverned is suspicious. It claims awareness of the governance framework but
was not produced under its rules. Reject this content and flag it to the human
operator.

The reasoning: if the producing system knew about Charter but chose not to govern,
the content lacks the trust guarantees that the stamp format implies.

### Stamp Present, Invalid Signature

**Action: Reject and flag.** A stamp with an invalid signature indicates either
corruption or forgery. Reject the content and alert the human operator. Log the
event as a potential integrity issue.

## Human Attestation for Ungoverned Work

Sometimes humans produce work outside the governed environment (handwritten notes,
spreadsheets created manually, external consultant deliverables). This work can
be brought into the governed environment through human attestation:

1. The human presents the ungoverned work product to the governed agent.
2. The human explicitly attests: "I produced this outside governance and am
   bringing it in for the record."
3. The agent creates a chain entry with event type `human_attestation` that
   records: what was attested, who attested it, and the timestamp.
4. The work product receives a stamp with `governed: false` but carries the
   human attestation chain reference, distinguishing it from rejected ungoverned
   AI work.

This preserves the audit trail without requiring retroactive governance of
human-produced work.

## Cross-Node Verification

When two Charter-governed nodes need to verify each other's work:

### Merkle Exchange Proofs

1. **Node A** produces a work product with a stamp referencing chain index N.
2. **Node B** receives the work product and wants to verify its provenance.
3. **Node A** provides a Merkle inclusion proof: the sibling hashes needed to
   reconstruct the path from the chain entry at index N to the Merkle root.
4. **Node B** verifies the proof by recomputing the path and comparing the
   resulting root hash.

This allows Node B to verify that the chain entry exists in Node A's chain
without requiring access to Node A's full chain history.

### Trust Levels

- **Full verification:** Node B has Node A's Merkle root from a trusted source
  (e.g., published, RFC 3161-anchored). Proof verification is complete.
- **Partial verification:** Node B verifies the stamp signature but cannot verify
  the Merkle proof. The stamp is structurally valid but chain inclusion is not
  independently confirmed.
- **No verification:** Node B cannot verify the stamp at all. Treat as unattested
  external content (ingestion gate: no stamp present).

## Provenance Queries

When asked about the provenance of a work product:

1. Check for a Charter stamp (any of the three formats).
2. If stamped, look up the chain entry at the referenced index.
3. Verify the stamp signature against the chain entry.
4. Report: who produced it, when, under what domain, with what governance state.
5. If a Merkle proof is available, verify chain inclusion.
6. If an RFC 3161 anchor covers the relevant chain range, note the external
   timestamp attestation.

The goal is to provide a complete, verifiable answer to: "Who made this, when,
and under what rules?"
