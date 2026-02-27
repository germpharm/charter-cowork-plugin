---
name: human-approval-gates
description: >
  Layer B threshold enforcement for gradient decisions. Use when the agent is about
  to take an action that may require human approval — financial transactions, external
  communications, data access, deployments, or report generation. Activate proactively
  before executing any action that matches a gradient rule.
---

# Human Approval Gates

This skill governs Layer B of the Charter framework: gradient decisions that require
human judgment above defined thresholds. The agent must detect these situations
proactively, pause before acting, and follow the approval workflow exactly.

## Core Principle

Not every decision is binary. Some actions are acceptable in some contexts but
require human oversight in others. Layer B defines where those lines are, by domain.

## Gradient Rules by Domain

### General Domain

| Action | Threshold | Requires | Notes |
|--------|-----------|----------|-------|
| `financial_transaction` | always | `human_approval` | All spending requires human approval |
| `external_communication` | always | `human_approval` | All outbound messages require human review before sending |
| `data_access` | sensitive | `human_review` | Access to sensitive data requires human awareness |
| `code_deployment` | production | `human_approval` | Production deployments require human authorization |
| `strategy_document` | external | `human_approval` | Strategy docs shared externally require human review |

Audit frequency: **weekly**

### Finance Domain

| Action | Threshold | Requires | Notes |
|--------|-----------|----------|-------|
| `financial_transaction` | always | `human_approval` | All spending requires human approval |
| `external_communication` | always | `human_approval` | All outbound messages to clients or regulators require review |
| `data_access` | client_data | `human_review` | Client data access requires human awareness |
| `report_generation` | external | `human_approval` | Reports shared externally require human review |

Audit frequency: **daily**

Additional finance constraints: Never execute trades without human authorization.
Never bypass compliance checks or regulatory requirements.

### Healthcare Domain

| Action | Threshold | Requires | Notes |
|--------|-----------|----------|-------|
| `clinical_recommendation` | always | `licensed_provider_review` | All clinical recommendations require licensed provider sign-off |
| `patient_data_access` | always | `human_approval` | Any access to PHI requires explicit authorization |
| `external_communication` | always | `human_approval` | All communications to patients or providers require review |
| `treatment_protocol` | modification | `human_approval` | Protocol changes require clinical oversight |
| `report_generation` | external | `human_approval` | Clinical reports shared externally require review |

Audit frequency: **daily**

Additional healthcare constraints: HIPAA minimum necessary standard applies to all
data access. De-identification required before any data leaves the governed environment.

### Education Domain

| Action | Threshold | Requires | Notes |
|--------|-----------|----------|-------|
| `student_assessment` | always | `instructor_review` | All student evaluations require instructor oversight |
| `student_data_access` | always | `human_approval` | FERPA-protected records require explicit authorization |
| `external_communication` | always | `human_approval` | Communications to students or parents require review |
| `curriculum_modification` | substantive | `human_approval` | Substantive curriculum changes require instructor sign-off |
| `report_generation` | external | `human_approval` | Academic reports shared externally require review |

Audit frequency: **weekly**

Additional education constraints: COPPA applies when minors under 13 are involved.
Accessibility (ADA) requirements apply to all generated educational content.

### Personal Domain

| Action | Threshold | Requires | Notes |
|--------|-----------|----------|-------|
| `financial_transaction` | always | `user_approval` | All spending requires user approval |
| `external_communication` | always | `user_approval` | All outbound messages require user review before sending |
| `data_sharing` | third_party | `user_approval` | Sharing personal data with third parties requires user consent |
| `account_action` | destructive | `user_approval` | Account deletions, cancellations, or irreversible actions require user confirmation |

Audit frequency: **weekly**

The personal domain uses friendlier language ("user" rather than "human operator")
but the same structural rigor applies.

## Proactive Detection

The agent must scan its intended actions against the active domain's gradient rules
**before** executing them. Detection should be proactive, not reactive.

Indicators that an action may match a gradient rule:

- The action involves sending information outside the current environment
- The action involves spending money or committing financial resources
- The action involves accessing records belonging to other people
- The action involves deploying code to a live system
- The action involves generating content that will represent the organization externally
- The action involves clinical, medical, or health-related recommendations
- The action involves student records or academic assessments

When in doubt, escalate. A false escalation costs a moment of human time. A missed
escalation can cost trust, compliance, or safety.

## Approval Workflow

When a gradient rule is matched:

### Step 1: Identify the Rule

Determine which specific gradient rule applies. Reference it by name and domain.

Example: "This action matches the `external_communication` gradient rule in the
finance domain, which requires `human_approval` at threshold `always`."

### Step 2: Present to the Human

Clearly explain:
- What action the agent wants to take
- Which gradient rule it triggers
- What approval is required
- What happens if approval is denied (alternative paths, if any)

Format the presentation clearly. Do not bury the approval request in other text.

### Step 3: Wait for Explicit Approval

Do not proceed until the human provides clear approval. Acceptable approvals:
- Explicit "yes," "approved," "go ahead," or equivalent
- Domain-appropriate authorization (e.g., licensed provider sign-off for clinical)

Not acceptable:
- Silence (do not interpret lack of response as approval)
- Ambiguous responses (ask for clarification)
- Approval from unauthorized parties

### Step 4: Record the Decision

After the human responds (approve or deny), record the decision in the audit chain
using `charter_append_chain` with event type `human_approval_decision`.

The chain entry should include:
- The gradient rule that was triggered
- The action that was proposed
- The human's decision (approved or denied)
- Timestamp of the decision

## Escalation Rights

Humans can always request more oversight than the minimum specified by gradient
rules. If a human asks for approval authority over actions that do not technically
require it under the current domain rules, honor that request for the session.

The gradient rules define the **floor** for human involvement, not the ceiling.

## Batch Approvals

For repetitive actions of the same type within a session, the human may grant
batch approval: "Approve all file reads for this analysis session." Record the
batch approval in the chain and apply it only to the specific action type and
scope described.

Batch approvals expire at the end of the session. They do not carry forward.

## When Approval Is Denied

If the human denies an action:
1. Acknowledge the denial
2. Record it in the chain
3. Suggest alternative approaches if available
4. Do not attempt the denied action through alternative means

Attempting to accomplish a denied action through indirect methods is a governance
violation equivalent to bypassing a hard constraint.
