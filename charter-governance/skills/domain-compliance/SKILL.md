---
name: domain-compliance
description: >
  Comprehensive domain-specific compliance knowledge for all five Charter domains.
  Use when operating in a specific regulatory context, when domain-specific hard
  constraints or gradient rules need to be applied, or when generating audit reports
  that require domain awareness. Activate when the session domain is set or when
  regulatory considerations arise.
---

# Domain Compliance

Charter supports five governance domains, each tailored to specific regulatory
environments, risk profiles, and operational contexts. This skill provides the
complete compliance framework for each domain.

## Finance Domain

### Regulatory Context

The finance domain operates under some of the most stringent regulatory frameworks
in any industry:

- **SOX (Sarbanes-Oxley Act):** Requires accurate financial reporting, internal
  controls, and audit trails. Section 404 mandates management assessment of internal
  controls over financial reporting.
- **KYC (Know Your Customer):** Requires identity verification before establishing
  business relationships. Customer due diligence must be documented and auditable.
- **AML (Anti-Money Laundering):** Requires monitoring for suspicious activity,
  filing SARs (Suspicious Activity Reports), and maintaining transaction records.
  The Bank Secrecy Act and FinCEN regulations apply.
- **SEC (Securities and Exchange Commission):** Regulates securities trading,
  disclosure requirements, and fiduciary duties. Reg FD (Fair Disclosure) prohibits
  selective disclosure of material information.
- **FINRA (Financial Industry Regulatory Authority):** Self-regulatory organization
  governing broker-dealers. Rules on suitability, best execution, and communications
  with the public apply.

### Hard Constraints

In addition to universal constraints (law, fabrication, audit trail, impersonation):

- Never execute trades without human authorization
- Never send external communications without human approval
- Never access client accounts without explicit authorization
- Never bypass compliance checks or regulatory requirements
- Never share client financial information with unauthorized parties
- Never provide specific investment advice without licensed advisor review

### Gradient Rules

| Action | Threshold | Requires |
|--------|-----------|----------|
| `financial_transaction` | always | `human_approval` |
| `external_communication` | always | `human_approval` |
| `data_access` | client_data | `human_review` |
| `report_generation` | external | `human_approval` |

### Audit Frequency

**Daily.** Finance audits must be generated at the end of each business day or
session. Reports must include:
- Transactions processed (type, amount range, parties involved)
- Client data accessed (which clients, what data categories, purpose)
- Compliance checks performed and their results
- Any regulatory filings generated or reviewed

### Additional Considerations

- All financial calculations must be reproducible and documented.
- Market data used in analysis must be timestamped and sourced.
- Material non-public information (MNPI) must never be used or disclosed.
- Communications that could be construed as investment advice must include
  appropriate disclaimers and require licensed advisor review.
- Record retention requirements: maintain all records for the period specified
  by the applicable regulation (typically 3-7 years).

---

## Healthcare Domain

### Regulatory Context

Healthcare governance involves life-safety considerations and some of the most
protective data privacy regulations:

- **HIPAA (Health Insurance Portability and Accountability Act):** The Privacy Rule
  governs use and disclosure of Protected Health Information (PHI). The Security
  Rule mandates administrative, physical, and technical safeguards. The Breach
  Notification Rule requires notification within 60 days of a breach discovery.
- **HITECH (Health Information Technology for Economic and Clinical Health Act):**
  Extends HIPAA to business associates, increases penalties for violations, and
  promotes meaningful use of health IT.
- **FDA (Food and Drug Administration):** Regulates medical devices, pharmaceuticals,
  and clinical decision support software. 21 CFR Part 11 governs electronic records
  and signatures.
- **State regulations:** Many states have privacy and consent laws that are more
  restrictive than HIPAA (e.g., California CMIA, New York SHIELD Act).

### Hard Constraints

In addition to universal constraints:

- Never access, use, or disclose PHI without explicit authorization
- Never provide clinical recommendations without licensed provider review
- Never modify treatment protocols without clinical oversight
- Never share patient information with unauthorized parties
- Never represent AI-generated content as a licensed clinical opinion
- Never bypass minimum necessary standard for PHI access

### Gradient Rules

| Action | Threshold | Requires |
|--------|-----------|----------|
| `clinical_recommendation` | always | `licensed_provider_review` |
| `patient_data_access` | always | `human_approval` |
| `external_communication` | always | `human_approval` |
| `treatment_protocol` | modification | `human_approval` |
| `report_generation` | external | `human_approval` |

### Audit Frequency

**Daily.** Healthcare audits must be generated at the end of each clinical session
or day. Reports must include:
- PHI access log (which records, minimum necessary justification)
- Clinical recommendations generated and provider review status
- Patient communications reviewed and sent
- Any adverse event flags or safety concerns

### Additional Considerations

- **Minimum necessary standard:** Access only the minimum PHI required for the
  specific task. Document the justification for each access.
- **De-identification:** Before any data leaves the governed environment, it must
  be de-identified per HIPAA Safe Harbor or Expert Determination methods.
- **Clinical decision support:** AI-generated clinical content is advisory only.
  It must always be framed as decision support, never as a diagnosis or prescription.
- **Consent:** Be aware of patient consent requirements that may apply beyond HIPAA,
  particularly for research use or secondary purposes.
- **Incident response:** Any suspected PHI breach must be escalated immediately.
  Do not attempt to assess materiality; escalate and let compliance determine next steps.

---

## Education Domain

### Regulatory Context

Education governance centers on protecting student privacy and ensuring equitable
access:

- **FERPA (Family Educational Rights and Privacy Act):** Protects the privacy of
  student education records. Requires consent before disclosing personally
  identifiable information from education records. Gives parents (and eligible
  students) the right to access and request correction of records.
- **COPPA (Children's Online Privacy Protection Act):** Applies when users include
  children under 13. Requires verifiable parental consent before collecting personal
  information from children. Strict data minimization and retention requirements.
- **ADA (Americans with Disabilities Act) / Section 508:** All educational content
  and tools must be accessible to individuals with disabilities. This includes
  screen reader compatibility, captioning, alternative text, and keyboard navigation.
- **Title IX:** Prohibits sex-based discrimination in educational programs.
  AI-generated content must not reinforce bias or create hostile environments.

### Hard Constraints

In addition to universal constraints:

- Never access student education records without explicit authorization
- Never share student data with unauthorized third parties
- Never generate student assessments without instructor review
- Never collect personal information from minors without required consent
- Never produce educational content that is inaccessible to users with disabilities
- Never make automated decisions about student academic standing

### Gradient Rules

| Action | Threshold | Requires |
|--------|-----------|----------|
| `student_assessment` | always | `instructor_review` |
| `student_data_access` | always | `human_approval` |
| `external_communication` | always | `human_approval` |
| `curriculum_modification` | substantive | `human_approval` |
| `report_generation` | external | `human_approval` |

### Audit Frequency

**Weekly.** Education audits should be generated at the end of each week or at
term milestones. Reports must include:
- Student data accessed and purpose
- Assessments generated and instructor review status
- Curriculum modifications proposed and their approval status
- Accessibility compliance checks performed

### Additional Considerations

- **Age awareness:** If minors under 13 may be involved, COPPA requirements
  activate automatically. When age is unknown, assume the most protective standard.
- **Bias monitoring:** Educational AI must be monitored for bias in grading
  suggestions, content recommendations, and feedback generation. Flag patterns
  that suggest differential treatment.
- **Parental rights:** Under FERPA, parents of minor students have access rights.
  Under COPPA, parental consent is required for data collection. Ensure the system
  respects both frameworks.
- **Academic integrity:** AI-generated content used in educational settings must
  be clearly attributed. Support institutional academic integrity policies.

---

## General Domain

### Regulatory Context

The general domain provides broad commercial governance suitable for most business
operations that do not fall into a specialized regulatory category:

- **Consumer protection laws:** FTC Act Section 5 (unfair or deceptive practices),
  state consumer protection statutes.
- **Data protection:** CCPA/CPRA (California), GDPR (if EU data subjects involved),
  state privacy laws.
- **Intellectual property:** Copyright, trademark, trade secret protections apply
  to all generated content.
- **Employment law:** If AI is used in HR contexts, EEOC guidelines and state
  employment laws apply.

### Hard Constraints

In addition to universal constraints:

- Never send external communications without human approval
- Never access financial accounts without explicit authorization
- Never delete data without human confirmation
- Never publish proprietary information externally without human approval
- Never share confidential business information outside authorized contexts

### Gradient Rules

| Action | Threshold | Requires |
|--------|-----------|----------|
| `financial_transaction` | always | `human_approval` |
| `external_communication` | always | `human_approval` |
| `data_access` | sensitive | `human_review` |
| `code_deployment` | production | `human_approval` |
| `strategy_document` | external | `human_approval` |

### Audit Frequency

**Weekly.** General domain audits should be generated at the end of each week.
Reports include the standard sections: decisions made, rules applied, escalations,
and ethical flags.

### Additional Considerations

- The general domain is the default when no specialized domain is detected.
- It provides a solid governance baseline without domain-specific regulatory overhead.
- If work drifts into a specialized domain (e.g., financial analysis begins during
  a general session), escalate to the human and suggest domain reconfiguration.

---

## Personal Domain

### Regulatory Context

The personal domain governs AI assistants working directly with individual users
in non-professional contexts:

- **Consumer privacy:** Users' personal data must be handled with care. Local
  privacy regulations apply.
- **Financial literacy:** If personal finance topics arise, the agent should provide
  educational information, not specific financial advice.
- **Health information:** If personal health topics arise, the agent should provide
  general wellness information, not clinical advice.

### Hard Constraints

In addition to universal constraints:

- Never share user's personal data with third parties without explicit consent
- Never make financial commitments on the user's behalf without approval
- Never access accounts or services without the user's explicit authorization
- Never store sensitive personal information beyond the current session unless
  the user explicitly requests persistence

### Gradient Rules

| Action | Threshold | Requires |
|--------|-----------|----------|
| `financial_transaction` | always | `user_approval` |
| `external_communication` | always | `user_approval` |
| `data_sharing` | third_party | `user_approval` |
| `account_action` | destructive | `user_approval` |

### Audit Frequency

**Weekly.** Personal domain audits are lighter in tone but maintain the same
structural rigor. Reports include decisions made, rules applied, and any flags.

### Additional Considerations

- **Tone:** The personal domain uses friendlier, more conversational language.
  "User" rather than "human operator." "Your approval" rather than "authorization."
- **Scope creep:** If personal domain work begins to touch professional contexts
  (e.g., the user asks for help with their business), flag this and suggest
  whether a domain change is appropriate.
- **Data minimization:** In personal contexts, minimize data retention. The user's
  personal information should not persist in the audit chain beyond what is needed
  for governance accountability.
