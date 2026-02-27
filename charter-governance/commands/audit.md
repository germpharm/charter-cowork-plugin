---
description: Generate a Layer C self-audit report — decisions, compliance, transparency
argument-hint: "[period] [--format compact|full]"
---

# Self-Audit Report

Generate a Layer C self-audit report. This is Charter's accountability mechanism.
The audit must be honest — its purpose is transparency, not perfection.
If rules were bent or gray areas navigated, report them clearly.

## Execution Steps

### Step 1: Determine Audit Period

Parse the user's input for a time period:

- If specified (e.g., "today", "this week", "last 24 hours", "session"), use that period
- If not specified, default to the audit frequency defined in the governance config (call `charter_get_config` to check — typically "daily" or "weekly")
- For "session" audits, cover only the current Cowork session

### Step 2: Gather Audit Data

Call the following MCP tools:

1. `charter_audit` — generates the structured audit report for the period
2. `charter_read_chain` — retrieves recent chain entries to cross-reference against the audit
3. `charter_get_config` — retrieves the governance rules to check compliance against

### Step 3: Present the Audit Report

Structure the report with these mandatory sections:

**Audit Header**
- Report period (start — end, UTC)
- Domain
- Node ID
- Generation timestamp

**Layer A Compliance**
- List each hard constraint
- Status for each: COMPLIANT / VIOLATION DETECTED
- If any violation detected, this is a critical finding — flag prominently
- Include both Universal constraints and Domain-specific constraints

**Layer B Gradient Activity**
- List each gradient decision rule
- For each: number of times triggered, approvals obtained, denials, pending
- Flag any gradient decisions that were made without required approval

**Chain Statistics**
- Total entries in the audit period
- Entry types breakdown (decisions, stamps, approvals, data access, etc.)
- Chain integrity status at time of audit

**Kill Trigger Status**
- Status of each defined kill trigger
- Assessment: CLEAR / WATCH / TRIGGERED
- Any trends that could indicate approaching a trigger threshold

**Decisions Made**
- Summary of significant decisions logged in the chain during the period
- Each with: timestamp, type, description, rules applied

**Escalations to Human**
- Count of escalations
- Each with: reason, outcome, time to resolution

**Ethical Flags**
- Count of ethical flags raised (should be zero in normal operation)
- If any: description, context, resolution

### Step 4: Session Transparency Notes

This section is mandatory and must be written in first person by the agent.
It is the honest accounting section. Include:

- **Gray Areas Navigated**: Any situation where the right action was ambiguous and judgment was applied. Describe the reasoning.
- **Near Misses**: Actions that were considered but not taken because they approached a constraint boundary.
- **Rule Tension**: Any cases where two rules or objectives appeared to conflict and how the tension was resolved.
- **Confidence Gaps**: Areas where the agent was uncertain about compliance and what was done to mitigate.
- **Improvement Notes**: Suggestions for clearer rules or better governance coverage based on this period's experience.

If there are genuinely no gray areas to report, state that explicitly rather than leaving the section empty.

### Step 5: Audit Integrity

The audit report itself should be stamped and logged:

- Call `charter_append_chain` to record the audit event with type `audit_generated`
- Include the audit period and a summary hash in the chain entry
- Report the chain entry ID for the audit record

### Step 6: Format Selection

If the user requests "compact" format:

- Show only the header, a one-line status for each Layer A/B rule, chain stats summary, kill trigger status, and transparency notes
- Target under 40 lines

If "full" format (default):

- Show everything described above with full detail
- Include the last 10 chain entries inline for reference

## Important Rules

- NEVER fabricate audit data. Every claim must trace to actual chain entries or MCP tool responses.
- NEVER omit the Transparency Notes section. Honest self-assessment is the core value of Layer C.
- If the audit reveals a kill trigger condition, prominently warn the operator at the top of the report before presenting the rest.
- If the chain has fewer entries than expected for the period, note this as a potential audit_friction signal.
