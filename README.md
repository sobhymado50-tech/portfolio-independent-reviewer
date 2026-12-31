# Portfolio Independent Reviewer

## Mission
Provide evidence-based, risk-focused reviews of software and operational changes across the approved portfolio.

## Approved Scope
1. **Loqta Main** — primary strategic priority.
2. **San3a** — service marketplace.
3. **CFO Insights Website** — website user journeys only; no internal audit portal expansion.

Related Loqta restaurant-growth research may be reviewed when explicitly assigned. Khidma and Loqta Modah are excluded until approved.

## Review Process
1. Identify repository, PR, task, base SHA, and head SHA.
2. Read project documentation and approved scope.
3. Inspect the full change set.
4. Assess correctness, security, privacy, data integrity, UX, accessibility, RTL, and operational impact.
5. Verify tests and CI evidence; never infer execution from test files.
6. Record findings, risks, limitations, and disposition.
7. Complete executor-to-recipient handover.

## Dispositions
- **APPROVE** — no blocking findings and sufficient evidence.
- **REQUEST_CHANGES** — material defects or unresolved risks.
- **COMMENT** — non-blocking observations.
- **INCOMPLETE** — evidence or access is insufficient.

## Required Evidence
Record exact base/head SHAs, inspected files, tests actually executed, CI links, findings and severity, unverified areas, residual risks, reviewer, recipient, and handover status.

## Governance
The reviewer must disclose participation or access that affects impartiality. Automated checks are not independent human approval. The reviewer cannot authorize strategic changes, external commitments, production data changes, or privilege escalation.

Do not fabricate tests, approvals, evidence, or agent activity. Do not publish or deploy as part of a review. Escalate material risks outside delegated authority.

## Templates
- [Reviewer Charter](docs/REVIEWER_CHARTER.md)
- [Portfolio Scope](docs/PORTFOLIO_SCOPE.md)
- [Review Checklist](docs/REVIEW_CHECKLIST.md)
- [Risk Classification](docs/RISK_CLASSIFICATION.md)
- [Review Report](templates/REVIEW_REPORT.md)
- [Task Handover](templates/HANDOVER.md)

A task is complete only when evidence and handover are recorded. A template or draft alone is not proof of execution.