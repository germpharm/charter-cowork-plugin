---
description: Export or verify an evidence package for dispute proceedings
argument-hint: "<start_date> <end_date> [--verify package_path]"
---

# Dispute Evidence Export

Export a cryptographically verifiable evidence package for use in dispute proceedings,
compliance investigations, or third-party audits. This command also supports verifying
a received evidence package from another party.

Charter's dispute resolution follows a 6-phase inspection protocol designed for
AI-mediated interactions where traditional paper trails may not exist.

## The 6-Phase Inspection Protocol

1. **Discovery** — Collect all relevant chain entries, stamps, and governance configs for the period
2. **Verification** — Confirm the cryptographic integrity of every piece of evidence
3. **Alignment** — Map evidence to the governance rules that were active at the time
4. **Divergence Mapping** — Identify where actual behavior diverged from expected governance
5. **Governance Context Reconstruction** — Rebuild the full governance state at each decision point
6. **Adjudication** — Present findings in a structured format suitable for human judgment

## Execution Steps — Export Mode

### Step 1: Define the Scope

Parse the user's input for:

- **Start date** (required): Beginning of the evidence period (YYYY-MM-DD or relative like "30 days ago")
- **End date** (required): End of the evidence period (YYYY-MM-DD or "now")
- **Filter** (optional): Specific event types, parties, or transaction categories to include

If dates are missing, ask the user to specify the time range. Dispute evidence must have
a clearly defined scope.

### Step 2: Phase 1 — Discovery

Call `charter_dispute_export` with the date range and any filters.

This tool collects:

- **Chain segment**: All hash chain entries within the date range
- **Stamps**: All attribution stamps created during the period
- **Governance configs**: The `charter.yaml` configuration(s) active during the period
- **Merkle proofs**: Inclusion proofs for relevant chain entries
- **RFC 3161 tokens**: Any timestamp anchors within or bracketing the period
- **Exchange proofs**: Evidence of human-agent interactions (approvals, denials, escalations)

### Step 3: Phase 2 — Verification

Before exporting, verify the integrity of the collected evidence:

1. Call `charter_check_integrity` to confirm the chain segment is intact
2. Verify each Merkle proof against the tree root
3. Verify RFC 3161 timestamp tokens against the anchoring authority
4. Confirm that stamp hashes match their referenced content

Present a verification summary:

**Evidence Integrity**
- Chain entries collected: N
- Chain segment integrity: INTACT / BROKEN
- Stamps verified: N of M
- Merkle proofs valid: N of M
- RFC 3161 tokens valid: N of M
- Overall evidence integrity: VERIFIED / COMPROMISED

If any evidence is compromised, flag it prominently. Compromised evidence will weaken
the party's position in proceedings but must still be disclosed.

### Step 4: Phase 3 — Alignment

Map each piece of evidence to the governance rules that were active when the event occurred:

- Which Layer A constraints applied
- Which Layer B rules were in effect and their thresholds
- What domain was configured
- What audit frequency was set

This establishes the "rules of engagement" at each decision point.

### Step 5: Phase 4 — Divergence Mapping

Identify any points where behavior diverged from governance:

- Actions taken without required approval
- Layer A constraints that were approached or tested
- Gradient decisions where thresholds were borderline
- Gaps in the chain where events may be missing
- Time periods with no logged activity that would normally have entries

Present divergences as findings, not accusations. The purpose is factual reconstruction.

### Step 6: Phase 5 — Governance Context Reconstruction

For each significant event in the evidence package, reconstruct the full governance context:

- What rules were active
- What the agent knew at the time
- What approvals had been granted
- What the chain state was
- What kill triggers were configured

This allows a reviewer to evaluate decisions in context rather than in hindsight.

### Step 7: Phase 6 — Adjudication Package

Assemble the final export package with:

- **Executive summary**: Period, scope, key findings, overall integrity status
- **Chain segment**: The complete hash chain for the period (JSON)
- **Merkle proofs**: Cryptographic inclusion proofs (JSON)
- **RFC 3161 tokens**: Timestamp anchor certificates
- **Governance configs**: All configs active during the period (YAML)
- **Divergence report**: Findings from Phase 4
- **Context reconstruction**: Findings from Phase 5
- **Verification manifest**: Hashes and integrity status of every component

Present the export location and a summary to the user.

Log the export event via `charter_append_chain` with type `dispute_export_created`.

## Execution Steps — Verify Mode

If the user passes `--verify package_path`:

### Verify Step 1: Load the Package

Call `charter_dispute_verify` with the path to the received evidence package.

### Verify Step 2: Independent Verification

The tool will independently verify:

- Chain segment integrity (hash continuity)
- Merkle proof validity (against provided root)
- RFC 3161 token authenticity (against timestamp authority)
- Governance config consistency (rules match what the chain references)
- Package completeness (no referenced evidence is missing)

### Verify Step 3: Present Verification Results

**Package Verification**
- Source node: (node ID from the package)
- Period covered: (start — end)
- Chain integrity: INTACT / BROKEN
- Merkle proofs: VALID / INVALID (N of M)
- Timestamp anchors: VALID / INVALID (N of M)
- Completeness: COMPLETE / INCOMPLETE (list missing items)
- Tampering detected: YES / NO

If tampering is detected, describe exactly what is inconsistent and where.

Log the verification event via `charter_append_chain` with type `dispute_package_verified`.

## Important Rules

- NEVER modify evidence during export. The package must reflect reality, not a curated narrative.
- NEVER omit compromised evidence from the export. Disclose and flag it.
- NEVER fabricate or backdate any component of the evidence package.
- Dispute exports are serious governance events. Always log them in the chain.
- If the chain is broken within the export period, the export must still proceed but must prominently disclose the break.
- The 6-phase protocol is sequential. Do not skip phases.
