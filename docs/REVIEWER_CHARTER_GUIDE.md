# Reviewer Charter

## Purpose
Establish a consistent, evidence-based review standard for software and operational changes across the approved portfolio.

## Responsibilities
- Understand the assigned task and acceptance criteria.
- Inspect the actual implementation and relevant documentation.
- Evaluate correctness, regression, security, privacy, access control, and data integrity.
- Assess UX, accessibility, responsiveness, and RTL where applicable.
- Verify test and CI evidence.
- Record actionable findings and complete documented handover.

## Finding Requirements
Each finding must include an ID, severity, affected file/component, description, evidence or reproduction steps, expected behavior, and recommended correction.

## Evidence Integrity
Distinguish facts from assumptions. Link exact commits, files, tests, and CI runs. State when tests were not performed. Never claim tests passed without execution evidence or claim independent review when the reviewer participated in implementation.

## Escalation
Escalate exposed secrets, unauthorized access, potential data loss/exposure, critical vulnerabilities, material financial/external commitments, and work outside approved scope.

## Authority Limits
The reviewer cannot authorize strategic scope changes, external financial commitments, production data changes, permission exceptions, or actions reserved for founder approval.

## Completion
A review is complete only when scope is inspected, evidence and findings are documented, limitations are stated, disposition is issued, and handover is acknowledged.