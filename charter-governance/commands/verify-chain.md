---
description: Verify hash chain integrity, Merkle trees, and timestamp anchors
argument-hint: "[--full] [--anchor]"
---

# Chain Integrity Verification

Verify the integrity of the Charter hash chain, Merkle tree proofs, and RFC 3161
timestamp anchors. A broken chain is a kill trigger condition — if verification fails,
all work must stop until the operator investigates.

## Execution Steps

### Step 1: Hash Chain Verification

Call `charter_check_integrity` to verify the full hash chain.

This tool walks the chain from genesis to head and confirms:

- Every entry's hash matches its content
- Every entry's `prev_hash` matches the preceding entry's hash
- The chain is continuous with no gaps or orphaned entries
- The genesis entry is valid

Present the result:

**Hash Chain Integrity**
- Status: INTACT / BROKEN
- Total entries verified: N
- Chain span: (first entry timestamp) to (last entry timestamp)
- Genesis hash: (first 8 characters)
- Current head hash: (first 8 characters)
- Verification time: (milliseconds)

If BROKEN:
- Identify the exact entry where the break occurs (entry number, timestamp, expected vs actual hash)
- This is a **kill trigger condition** (`audit_friction`)
- Display a prominent warning and instruct the operator to investigate before any further work

### Step 2: Merkle Tree Verification

Call `charter_merkle_status` (or the appropriate `charter_merkle_*` tool) to check the Merkle tree state.

Present:

**Merkle Tree Status**
- Tree initialized: YES / NO
- Total leaves: N
- Tree depth: D
- Root hash: (first 8 characters)
- Last update: (timestamp)
- Consistency: VALID / INCONSISTENT

If the Merkle tree is not initialized, note this as informational — Merkle trees are used
for production-scale verification and may not be active in all deployments.

If the tree is inconsistent with the hash chain, flag this as a critical finding.

### Step 3: RFC 3161 Timestamp Verification

Call `charter_timestamp_status` to check the state of external timestamp anchors.

RFC 3161 timestamps provide third-party proof that the chain existed at a specific point in time.
They are the bridge between Charter's internal integrity and external legal admissibility.

Present:

**Timestamp Anchors**
- Anchoring enabled: YES / NO
- Total anchors: N
- Last anchor: (timestamp and chain entry reference)
- Anchor verification: VALID / INVALID / NO ANCHORS
- Time since last anchor: (duration)

If anchoring is enabled but no recent anchors exist, suggest creating one:
- Recommend running with the `--anchor` flag to create a fresh anchor

### Step 4: Create New Anchor (if --anchor flag)

If the user passes the `--anchor` flag:

1. Call `charter_timestamp_anchor` to create a new RFC 3161 timestamp anchor at the current chain head
2. Present the anchor result:
   - Anchor ID
   - Chain entry anchored
   - Timestamp authority used
   - Anchor hash
   - Verification URL (if available)

### Step 5: Full Verification Report (if --full flag)

If the user passes the `--full` flag, additionally:

1. Call `charter_read_chain` to retrieve all entries
2. Display a table of every chain entry with: index, timestamp, type, hash (first 8 chars), status
3. Highlight any entries that show anomalies (time gaps, unexpected types, missing fields)
4. Cross-reference chain entries against Merkle tree leaves
5. Verify that all stamps in the chain have valid content hashes

### Step 6: Integrity Summary

Present a final summary:

**Verification Summary**
| Component       | Status  |
|----------------|---------|
| Hash Chain      | INTACT / BROKEN |
| Merkle Tree     | VALID / N/A |
| Timestamp Anchors | VALID / NO ANCHORS |
| Overall         | VERIFIED / COMPROMISED |

If overall status is COMPROMISED:

> **KILL TRIGGER: audit_friction**
> Chain integrity verification has failed. This is a kill trigger condition.
> All work must stop immediately. The human operator must investigate the
> integrity failure before any further governed actions are taken.
>
> Recommended actions:
> 1. Do NOT append new entries until the break is diagnosed
> 2. Export the chain for forensic review
> 3. Check for file corruption, unauthorized modifications, or sync conflicts
> 4. Contact Charter support if the cause cannot be determined

If overall status is VERIFIED:

- Log the successful verification to the chain via `charter_append_chain` with event type `integrity_verified`
- Report the chain entry ID for the verification record

## Error Handling

- If any MCP tool call fails, report which verification step could not be completed
- A tool failure does NOT automatically mean the chain is broken — it may be a connectivity issue
- Never report INTACT/VALID status if the verification tool could not actually run
- If in doubt, report UNKNOWN and recommend re-running the verification
