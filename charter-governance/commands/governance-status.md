---
description: Check governance health — identity, chain integrity, rules, kill triggers
argument-hint: "[detailed]"
---

# Governance Status Dashboard

Display the current governance state for this Charter-governed project.
This is the primary health check command. Run it at the start of sessions
and whenever governance state needs confirmation.

## Execution Steps

### Step 1: Gather Governance State

Call the following MCP tools in parallel:

- `charter_status` — returns overall governance state, identity, chain health, and kill trigger status
- `charter_get_config` — returns the full governance configuration including Layer A constraints, Layer B gradient rules, Layer C audit settings, and kill triggers

### Step 2: Present the Dashboard

Format the output as a clean, scannable dashboard with these sections:

**Identity**
- Node ID (pseudonymous hash)
- Identity tier (pseudonymous / verified)
- Governance version

**Chain Health**
- Total entries in the hash chain
- Last entry timestamp
- Integrity status (INTACT / BROKEN)
- If integrity is BROKEN, immediately flag this as a kill trigger condition and warn the operator

**Governance State**
- Domain (e.g., finance, healthcare, general)
- Status: GOVERNED or UNGOVERNED
- Layer A hard constraints: count and summary
- Layer B gradient rules: count and summary
- Layer C audit frequency
- Kill triggers: list each trigger and its current status (CLEAR / TRIGGERED)

**Session Summary**
- Escalations pending human review
- Gradient decisions awaiting approval
- Last audit timestamp

### Step 3: Detailed Mode

If the user passes "detailed" as an argument:

- List every Layer A hard constraint verbatim, grouped by Universal and Domain-specific
- List every Layer B gradient rule with its threshold, required action, and description
- List every kill trigger with its detection criteria
- Show the last 5 chain entries (call `charter_read_chain` with count=5)
- Show Merkle tree status if available

### Step 4: Health Assessment

End with a one-line health assessment:

- **HEALTHY** — All systems nominal, chain intact, no kill triggers active
- **ATTENTION** — Non-critical issues detected (e.g., audit overdue, pending approvals)
- **CRITICAL** — Kill trigger active or chain integrity compromised

If status is CRITICAL, prepend the assessment with:
> KILL TRIGGER CONDITION DETECTED. All work must stop until the human operator reviews this status.

## Output Format

Use a structured format with clear headers and consistent spacing.
Prefer tables for rule listings in detailed mode.
Use monospace formatting for hashes, node IDs, and stamps.
Keep the default (non-detailed) view to under 30 lines for quick scanning.

## Error Handling

- If `charter_status` fails, report that governance state cannot be determined and recommend running `charter bootstrap`
- If `charter_get_config` fails, report that governance rules are not loaded and check for a valid `charter.yaml`
- Never fabricate governance state. If a field is unavailable, display "UNKNOWN" and flag it for attention.
