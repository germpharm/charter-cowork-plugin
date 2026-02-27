---
description: Create a cryptographic attribution stamp for a work product
argument-hint: "<description> [--tool tool_name] [--tags tag1,tag2]"
---

# Attribution Stamp

Create a Charter attribution stamp — a cryptographic proof that a specific work product
was created under governance. Stamps are immutable evidence of provenance, tool identity,
and governance state at the moment of creation.

## Execution Steps

### Step 1: Parse the Request

Extract from the user's input:

- **description** (required): A brief description of the work product being stamped (e.g., "Q4 financial report draft", "patient data export script", "client presentation deck")
- **tool** (optional): The tool or agent that produced the work. Defaults to the current session tool (e.g., `claude_code`). Common values: `claude_code`, `copilot`, `gpt4`, `gemini`, `human`
- **tags** (optional): Comma-separated metadata tags for categorization (e.g., `finance,quarterly,draft`)

If the description is missing, ask the user to provide a brief description of what they are stamping.

### Step 2: Ingestion Gate Assessment

Before creating the stamp, perform a pre-flight check:

1. Call `charter_status` to confirm governance is active
2. Call `charter_get_config` to check if the work product type requires Layer B approval

Assess whether the work product passes the ingestion gate:

- **ACCEPTED**: Governance is active, no blocking rules apply, stamp can proceed
- **REQUIRES APPROVAL**: The work product falls under a Layer B gradient rule (e.g., external report requires human_approval). Do NOT stamp until approval is recorded. Direct the user to `/approve` first.
- **REJECTED**: Governance is inactive, chain integrity is broken, or the work product violates a Layer A hard constraint. Do NOT stamp. Explain the blocking reason.

Present the ingestion gate result clearly before proceeding.

### Step 3: Create the Stamp

If the ingestion gate result is ACCEPTED, call the `charter_stamp` MCP tool with:

- The work product description
- The tool identifier
- Any tags provided

### Step 4: Present the Stamp

Display the stamp result in two formats:

**Full Stamp Record:**
- Stamp ID
- Timestamp (UTC)
- Node ID
- Tool
- Governance state (governed/ungoverned)
- Content hash
- Description
- Tags (if any)

**Compact Trailer Format:**
Display the single-line attribution trailer suitable for embedding in documents, code comments, commit messages, or email footers:

```
Charter-Stamp: v1.0:<node>:<tool>:<state>:<hash>
```

Example:
```
Charter-Stamp: v1.0:93921f61:claude_code:governed:a1b2c3d4
```

### Step 5: Chain Confirmation

Confirm that the stamp was recorded in the hash chain. The stamp creation should
automatically append to the chain. Report:

- Chain entry number
- Previous hash (for chain continuity)
- New chain head hash

### Step 6: Usage Guidance

Suggest where to place the stamp trailer:

- **Code**: As a comment at the top of the file or in the commit message
- **Documents**: In the footer or metadata section
- **Emails**: In the signature block (if approved for external communication)
- **Reports**: In the provenance section

## Error Handling

- If governance is not active, do NOT create a stamp. An ungoverned stamp has no integrity value.
- If the chain is broken, do NOT stamp. Chain integrity is a prerequisite for meaningful attribution.
- If the MCP tool call fails, report the error and suggest running `/governance-status` to diagnose.
- Never fabricate stamp data. Every field must come from the actual MCP tool response.
