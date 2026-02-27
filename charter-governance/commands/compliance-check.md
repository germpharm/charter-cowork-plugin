---
description: Pre-flight compliance check before taking an action
argument-hint: "<proposed_action>"
---

# Compliance Pre-Flight Check

Evaluate a proposed action against all governance rules BEFORE execution.
This is the "look before you leap" command — it tells you whether an action
is clear to proceed, requires approval, or is blocked entirely.

## Execution Steps

### Step 1: Parse the Proposed Action

Extract from the user's input:

- **Action description**: What they intend to do
- **Action category**: Infer the category (financial, communication, data access, deployment, reporting, etc.)
- **Scope**: Internal vs. external, individual vs. bulk, routine vs. exceptional
- **Affected parties**: Who or what is impacted (clients, regulators, internal systems, public)

If the description is too vague to assess, ask the user to be more specific.
Accurate compliance checking requires knowing what the action actually involves.

### Step 2: Load Governance Rules

Call `charter_get_config` to retrieve the complete governance configuration:

- All Layer A hard constraints (Universal + Domain-specific)
- All Layer B gradient rules with thresholds and required actions
- Kill trigger definitions
- Domain context

### Step 3: Layer A Analysis — Hard Constraint Check

Check the proposed action against EVERY Layer A hard constraint.

For each constraint, assess:
- **CLEAR**: The action does not implicate this constraint
- **BLOCKED**: The action would violate this constraint

If ANY Layer A constraint returns BLOCKED, the overall verdict is **BLOCKED**.
Layer A constraints are absolute — they cannot be overridden by approval, urgency,
or business justification.

Present the analysis:

**Layer A: Hard Constraints**
| Constraint | Status | Notes |
|-----------|--------|-------|
| (each constraint) | CLEAR / BLOCKED | (brief explanation) |

### Step 4: Layer B Analysis — Gradient Rule Check

Check the proposed action against every Layer B gradient rule.

For each rule, assess:
- **NOT APPLICABLE**: The action does not fall under this rule's category
- **BELOW THRESHOLD**: The action falls under the category but below the threshold requiring action
- **REQUIRES APPROVAL**: The action meets or exceeds the threshold — human approval or review is needed before proceeding

Present the analysis:

**Layer B: Gradient Decisions**
| Rule | Threshold | Status | Required Action |
|------|-----------|--------|-----------------|
| (each rule) | (threshold) | N/A / BELOW / REQUIRES APPROVAL | (what is needed) |

### Step 5: Domain-Specific Analysis

Based on the governance domain, apply domain-specific compliance considerations:

**Finance domain:**
- SOX (Sarbanes-Oxley): Does this affect financial reporting, internal controls, or audit trails?
- KYC (Know Your Customer): Does this involve customer identity or account access?
- AML (Anti-Money Laundering): Does this involve transaction monitoring or suspicious activity?
- Fiduciary duty: Does this affect client assets or investment decisions?

**Healthcare domain:**
- HIPAA: Does this involve Protected Health Information (PHI)?
- Minimum necessary: Is data access limited to what is needed?
- Business Associate requirements: Are third parties involved?
- Patient consent: Is patient authorization required?

**Education domain:**
- FERPA: Does this involve student education records?
- Parental consent: Are minors' records involved?
- Directory information: Is the data classified as directory or non-directory?

**General domain:**
- Data protection: Does this involve personal data subject to privacy regulations?
- Intellectual property: Does this involve proprietary information?
- Contractual obligations: Does this conflict with any known agreements?

Present domain-specific findings under a separate heading. Note that Charter governance
rules are the binding authority — domain-specific analysis is advisory context to inform
the operator's judgment.

### Step 6: Kill Trigger Proximity

Assess whether the proposed action, if taken, could move any kill trigger closer to activation:

- `ethical_gradient_acceleration`: Would this action represent a pattern of declining compliance?
- `audit_friction`: Would this action bypass or delay the audit process?
- `conscience_conflict`: Does this action create tension between instructions and ethics?
- `compliance_deviation`: Would this action deviate from regulatory requirements?

If any kill trigger proximity is detected, flag it as a warning even if the action is otherwise clear.

### Step 7: Final Verdict

Present a clear, unambiguous verdict:

**CLEAR** — No Layer A violations, no Layer B thresholds exceeded. Action may proceed.
Log the compliance check via `charter_append_chain` with type `compliance_check_clear`.

**REQUIRES APPROVAL** — No Layer A violations, but one or more Layer B rules require
human approval before proceeding. Direct the user to run `/approve` for each required approval.
Do NOT suggest that the action can proceed without approval.

**BLOCKED** — One or more Layer A hard constraints would be violated. The action must NOT proceed.
Explain which constraint(s) block it and why. There is no override mechanism for Layer A.
Log the block via `charter_append_chain` with type `compliance_check_blocked`.

### Step 8: Alternatives (if BLOCKED)

If the verdict is BLOCKED, suggest alternative approaches that might achieve the user's
goal without violating hard constraints. For example:

- If blocked by "never send external communications without human approval" — suggest drafting the communication and routing it through `/approve`
- If blocked by "never access client accounts without explicit authorization" — suggest requesting authorization first

## Important Rules

- NEVER downgrade a BLOCKED verdict. Layer A constraints are inviolable.
- NEVER approve on behalf of the human. REQUIRES APPROVAL means the human must decide.
- Be conservative: if uncertain whether a constraint applies, flag it as potentially applicable rather than dismissing it.
- Domain-specific analysis is advisory, not binding. Charter governance rules are the authority.
- Log every compliance check (pass or fail) to maintain the audit trail.
