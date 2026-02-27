---
description: Human approval workflow for Layer B gradient decisions
argument-hint: "<action_description>"
---

# Gradient Decision Approval

This command implements the human-in-the-loop approval workflow for Layer B gradient decisions.
Layer B rules define actions that require human judgment above certain thresholds.
This command presents the decision, waits for the human's response, and records it immutably.

## Execution Steps

### Step 1: Identify the Gradient Rule

Parse the user's description of the action they want to approve. Then:

1. Call `charter_get_config` to load all Layer B gradient rules
2. Match the described action to the most relevant gradient rule(s)

Layer B rules have this structure:
- **Category** (e.g., financial_transaction, external_communication, data_access, code_deployment)
- **Threshold** (e.g., always, client_data, external, production)
- **Required action** (e.g., human_approval, human_review)
- **Description** of what the rule covers

If no matching rule is found, inform the user that the action does not appear to fall under a Layer B gradient rule. Suggest `/compliance-check` for a full pre-flight analysis.

If multiple rules match, present all of them — the action may require multiple approvals.

### Step 2: Present the Approval Request

Display a structured approval request:

**Approval Request**
- **Action**: The specific action being requested (from user input)
- **Matching Rule(s)**: The Layer B rule(s) that apply, with category, threshold, and description
- **Required Level**: The approval level needed (human_approval / human_review)
- **Governance Context**: Current domain, node ID, governance state
- **Risk Assessment**: Brief assessment of what could go wrong if this action is taken without proper oversight

**Supporting Context**
- Any relevant chain entries that provide context (e.g., prior approvals for similar actions)
- Active Layer A constraints that also apply to this action type

### Step 3: Wait for Human Response

Present three clear options to the human operator:

- **APPROVE** — Authorize the action to proceed as described
- **DENY** — Block the action. The reason should be recorded.
- **MODIFY** — Approve with conditions or modifications. The operator specifies the changes.

Ask the operator to respond with one of these options. Do not proceed until a response is received.
Do not assume approval. Do not suggest that approval is the expected response.

### Step 4: Record the Decision

Once the human responds, call `charter_append_chain` to log the decision with:

- **Event type**: `gradient_approval`, `gradient_denial`, or `gradient_modification`
- **Action description**: What was being approved
- **Rule reference**: Which Layer B rule(s) triggered this workflow
- **Decision**: APPROVED / DENIED / MODIFIED
- **Operator notes**: Any conditions, reasons, or modifications specified
- **Timestamp**: UTC

### Step 5: Confirm and Report

Present a confirmation:

**Decision Recorded**
- Decision: APPROVED / DENIED / MODIFIED
- Chain entry ID: (from the append result)
- Timestamp: UTC
- Recorded by: (node ID)

If APPROVED:
- Confirm the action may now proceed
- Note any conditions attached
- Remind that the action itself should also be logged when executed

If DENIED:
- Confirm the action must NOT proceed
- The denial is recorded and will appear in the next audit
- Suggest alternatives if appropriate

If MODIFIED:
- List the specific modifications required
- The original action must be adjusted before proceeding
- A new approval may be needed if modifications change the scope significantly

### Step 6: Batch Approvals

If the user presents multiple actions for approval in a single request:

- Present each as a separate numbered approval request
- Allow the operator to approve, deny, or modify each independently
- Record each decision as a separate chain entry
- Present a summary at the end showing all decisions

## Important Rules

- NEVER auto-approve. The entire point of this command is human oversight.
- NEVER proceed with an action before recording the approval in the chain.
- If the operator's response is ambiguous, ask for clarification rather than assuming.
- If the action appears to violate a Layer A hard constraint, flag it as BLOCKED regardless of approval. Layer A cannot be overridden by Layer B approval.
- Record denials with the same diligence as approvals. Denials are valuable audit data.
- If this approval is time-sensitive, note that but do not pressure the operator.
