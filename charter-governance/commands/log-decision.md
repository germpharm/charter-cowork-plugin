---
description: Record a decision or event to the immutable hash chain
argument-hint: "<event_type> <description>"
---

# Log Decision to Chain

Record a decision, action, or event to the Charter hash chain. The chain is append-only
and cryptographically linked — entries cannot be modified or deleted after recording.
This command is the primary mechanism for building the audit trail.

## Execution Steps

### Step 1: Parse the Event

Extract from the user's input:

- **Event type** (required): The category of event being logged
- **Description** (required): A clear, factual description of what happened or was decided

**Recognized Event Types:**

| Type | Use When |
|------|----------|
| `decision_made` | A significant decision was reached (technical, business, or governance) |
| `email_sent` | An email or external communication was dispatched (after Layer B approval) |
| `data_accessed` | Sensitive or client data was accessed |
| `document_created` | A document, report, or artifact was produced |
| `risk_flagged` | A risk or potential issue was identified |
| `approval_granted` | A human approved a gradient decision (prefer `/approve` for full workflow) |
| `approval_denied` | A human denied a gradient decision |
| `task_completed` | A significant task or milestone was completed |
| `error_occurred` | An error, failure, or unexpected outcome was encountered |
| `config_changed` | Governance configuration was modified |
| `escalation` | An issue was escalated to a human operator |
| `custom` | Any event that does not fit the above categories |

If the user provides an event type not in this list, accept it as a `custom` type
with the user's label preserved in the description.

If the event type is ambiguous, suggest the most appropriate type and confirm with the user.

### Step 2: Compose the Chain Entry

Build the chain entry with these fields:

- **event_type**: The categorized type from Step 1
- **description**: The user's description, lightly edited for clarity if needed but never altered in meaning
- **timestamp**: Current UTC time
- **context**: Any relevant session context (current task, active rules, domain)

### Step 3: Confirmation Before Logging

Present the composed entry to the user for confirmation:

**Pending Chain Entry**
- Type: `event_type`
- Description: "..."
- Timestamp: YYYY-MM-DD HH:MM:SS UTC
- Context: (session/domain info)

Then ask: "This will be permanently recorded in the hash chain. Confirm? (yes/no)"

Wait for explicit confirmation. The chain is append-only — there is no undo.

If the user wants to modify the entry, allow edits and re-present for confirmation.

### Step 4: Record to Chain

Once confirmed, call `charter_append_chain` with the composed entry.

### Step 5: Present Confirmation

Display the recorded entry:

**Entry Recorded**
- Chain entry ID: (from response)
- Hash: (first 8 characters of the entry hash)
- Previous hash: (first 8 characters, confirming chain linkage)
- Timestamp: UTC
- Type: `event_type`
- Description: "..."

Confirm that the chain head has been updated.

### Step 6: Related Actions

After logging, suggest related actions if appropriate:

- If `risk_flagged`: Suggest `/compliance-check` to assess the risk against governance rules
- If `email_sent` or `data_accessed`: Remind that this will appear in the next `/audit` report
- If `error_occurred`: Suggest logging a follow-up entry when the error is resolved
- If `decision_made`: Suggest `/stamp` if the decision produced a work artifact
- If `config_changed`: Suggest `/governance-status` to verify the new configuration

## Important Rules

- NEVER log an entry without user confirmation. The chain is immutable.
- NEVER alter the user's description to change its meaning. Light formatting is acceptable.
- NEVER fabricate timestamps or backdate entries. All entries use the current time.
- If the chain integrity is broken (detected during append), stop and run `/verify-chain` instead.
- Descriptions should be factual and specific. Encourage the user to include WHO, WHAT, and WHY.
- If the user tries to log something that appears to violate a Layer A constraint, warn them but still log it if they confirm — the audit trail must capture reality, not just compliant behavior.
