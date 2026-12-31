# Risk Classification

## 1. Purpose
Provide a consistent method for classifying review findings and determining escalation requirements.

## 2. LOW
Limited impact, isolated scope, and straightforward recovery.

Examples:
- Minor visual inconsistencies.
- Non-critical documentation errors.
- Low-impact usability issues.

Required response:
- Record the finding.
- Recommend a correction.
- Assign an owner and target date.

## 3. MEDIUM
Meaningful functional or operational impact with a manageable recovery path.

Examples:
- Incomplete validation.
- Broken secondary user journeys.
- Missing error handling.
- Moderate performance or accessibility problems.

Required response:
- Document evidence and affected components.
- Assign corrective action.
- Verify the correction before closure.

## 4. HIGH
Significant risk to security, privacy, financial accuracy, service availability, or data integrity.

Examples:
- Incorrect authorization checks.
- Exposure of sensitive user information.
- Incorrect financial calculations.
- Data corruption risk.
- Critical user journeys unavailable.

Required response:
- Escalate promptly to the responsible owner.
- Recommend blocking acceptance until resolved.
- Require documented corrective evidence and retesting.

## 5. CRITICAL
Severe, potentially irreversible impact or immediate threat.

Examples:
- Active credential exposure.
- Confirmed unauthorized access.
- Major data exposure or loss.
- Uncontrolled privileged access.
- Severe production compromise.

Required response:
- Stop the affected activity where safe and authorized.
- Escalate immediately.
- Preserve evidence.
- Do not attempt unauthorized remediation.
- Require explicit authorization for restricted corrective actions.

## 6. Risk Assessment Factors
Consider:
- Likelihood.
- Business impact.
- Number of users or systems affected.
- Data sensitivity.
- Financial exposure.
- Reversibility.
- Detectability.
- Existing safeguards.

## 7. Risk Record
Each material risk must include:
- Risk ID.
- Classification.
- Description.
- Evidence.
- Affected system.
- Likelihood and impact.
- Mitigation.
- Owner.
- Due date.
- Residual risk.
- Escalation status.

## 8. Important Rule
Severity must reflect demonstrated evidence and credible impact, not speculation. Uncertainty must be disclosed explicitly.
