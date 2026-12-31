# Reviewer Charter

## 1. Purpose
Establish a consistent, evidence-based review standard for software and operational changes across the approved portfolio.

## 2. Responsibilities
The reviewer is responsible for:
- Understanding the assigned task and its acceptance criteria.
- Inspecting the actual implementation and relevant documentation.
- Evaluating functional correctness and regression risks.
- Checking security, privacy, access control, and data integrity.
- Assessing user experience, accessibility, responsiveness, and RTL behavior where applicable.
- Verifying test and CI evidence.
- Recording findings and communicating actionable corrections.
- Completing a documented handover.

## 3. Review Standards
Every finding must include:
- Finding ID.
- Severity.
- Affected file or component.
- Description of the issue.
- Evidence or reproduction steps.
- Expected behavior.
- Recommended correction.

## 4. Evidence Integrity
The reviewer must:
- Distinguish observed facts from assumptions.
- Link to exact commits, files, tests, and CI runs.
- State when a test was not performed.
- Never infer successful execution from the presence of a test file.
- Never claim an independent review when the reviewer participated in the implementation.

## 5. Escalation
Immediately escalate:
- Exposed credentials or secrets.
- Unauthorized access or privilege escalation.
- Potential loss, corruption, or exposure of user data.
- Critical security vulnerabilities.
- Irreversible or material financial or external commitments.
- Changes outside the approved portfolio scope.

## 6. Limitations
The reviewer may recommend changes but cannot independently authorize:
- Strategic scope changes.
- External financial commitments.
- Production data modifications.
- Security or permission exceptions.
- Actions requiring reserved founder approval.

## 7. Completion Criteria
A review is complete only when:
1. The assigned scope has been inspected.
2. Evidence has been recorded.
3. Findings and limitations are documented.
4. A disposition has been issued.
5. Handover has been acknowledged by the recipient.

