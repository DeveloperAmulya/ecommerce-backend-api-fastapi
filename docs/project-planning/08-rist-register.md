# PROJECT RISK REGISTER
## E-Commerce Backend API – Online Shopping Management System

| Document Information | Details |
|---|---|
| Document ID | EC-RR-001 |
| Version | 1.0 |
| Related Document | EC-PC-001 |
| Status | Draft – Pending Review |

---

## 1. Purpose

The Risk Register identifies potential events that may affect project scope, schedule, quality, security, technical implementation or delivery.

It records the probability, impact, mitigation and contingency actions for each identified risk.

## 2. Risk Rating Method

Probability and impact are rated from 1 to 5.

| Rating | Probability | Impact |
|---|---|---|
| 1 | Rare | Very Low |
| 2 | Unlikely | Low |
| 3 | Possible | Moderate |
| 4 | Likely | High |
| 5 | Almost Certain | Very High |

Risk Score:

`Risk Score = Probability × Impact`

Suggested priority:

| Score | Priority |
|---|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–16 | High |
| 17–25 | Critical |

These ratings are initial planning estimates and should be reviewed as project knowledge improves.

## 3. Identified Risks

| Risk ID | Risk | Probability | Impact | Score | Priority |
|---|---|---:|---:|---:|---|
| RSK-001 | Requirements remain ambiguous | 3 | 5 | 15 | High |
| RSK-002 | Scope expands during implementation | 4 | 4 | 16 | High |
| RSK-003 | Project timeline becomes unrealistic | 4 | 4 | 16 | High |
| RSK-004 | Database design requires major changes | 3 | 5 | 15 | High |
| RSK-005 | Inventory overselling due to concurrency defects | 3 | 5 | 15 | High |
| RSK-006 | Duplicate payment processing | 3 | 5 | 15 | High |
| RSK-007 | Payment provider sandbox issues | 3 | 4 | 12 | High |
| RSK-008 | Authentication or authorization vulnerabilities | 3 | 5 | 15 | High |
| RSK-009 | Data loss in local database | 2 | 5 | 10 | High |
| RSK-010 | Integration failures between Django and FastAPI | 3 | 4 | 12 | High |
| RSK-011 | Insufficient automated test coverage | 3 | 4 | 12 | High |
| RSK-012 | Docker configuration problems | 3 | 3 | 9 | Medium |
| RSK-013 | Jenkins pipeline configuration problems | 3 | 3 | 9 | Medium |
| RSK-014 | External provider downtime | 3 | 4 | 12 | High |
| RSK-015 | Project lead review or approval is delayed | 3 | 4 | 12 | High |
| RSK-016 | Performance degrades with larger datasets | 3 | 4 | 12 | High |
| RSK-017 | Sensitive information is committed to GitHub | 2 | 5 | 10 | High |
| RSK-018 | Scope or story changes are not tracked | 3 | 4 | 12 | High |

## 4. Risk Details and Mitigation

### RSK-001: Ambiguous Requirements

Cause:
- Business rules are incomplete.
- Acceptance criteria are unclear.
- Cross-Epic responsibilities overlap.

Mitigation:
- Review each story.
- Maintain a business rules document.
- Define clear ownership.
- Maintain requirement traceability.

Contingency:
- Stop implementation of the affected story.
- Raise a clarification or change request.
- Update impacted documentation after approval.

### RSK-002: Scope Expansion

Cause:
- Additional features are introduced during development.
- Existing stories are changed without impact analysis.

Mitigation:
- Maintain locked user stories.
- Use formal change requests.
- Evaluate effort and dependencies before approval.

Contingency:
- Move unapproved features to a future backlog.

### RSK-003: Unrealistic Schedule

Cause:
- Overly optimistic estimates.
- Integration complexity.
- Rework and defects.

Mitigation:
- Break stories into manageable tasks.
- Estimate dependencies.
- Track actual progress.
- Reserve time for integration and testing.

Contingency:
- Rebaseline the schedule with explicit approval.

### RSK-004: Database Design Changes

Cause:
- Missing relationships.
- Incorrect ownership.
- Missing historical snapshots.

Mitigation:
- Complete ER design.
- Review foreign keys and constraints.
- Design historical data preservation.
- Use reviewed Alembic migrations.

Contingency:
- Create a migration and controlled data-correction plan.

### RSK-005: Inventory Overselling

Cause:
- Concurrent checkout requests.
- Non-atomic stock updates.
- Missing locking or conditional updates.

Mitigation:
- Use transactions.
- Use row-level locks or atomic conditional updates.
- Test concurrent reservations.
- Enforce database constraints.

Contingency:
- Disable affected checkout operations while the defect is investigated and corrected.

### RSK-006: Duplicate Payments

Cause:
- Repeated client requests.
- Duplicate provider webhooks.
- Retry after timeouts.

Mitigation:
- Use idempotency keys.
- Deduplicate provider event IDs.
- Verify payment state with the provider.
- Maintain payment attempts and audit records.

Contingency:
- Reconcile provider and application records before any financial correction.

### RSK-007: Payment Sandbox Problems

Cause:
- Sandbox downtime.
- Credentials or webhook setup issues.
- Provider limitations.

Mitigation:
- Select a provider early.
- Maintain mock-based integration tests.
- Keep provider integration behind an adapter.

Contingency:
- Use controlled mocks for local workflow validation while preserving the provider integration contract.

### RSK-008: Security Vulnerabilities

Cause:
- Weak authentication.
- Incorrect authorization.
- Sensitive data exposure.
- Unsafe logging.

Mitigation:
- Apply secure password hashing.
- Validate JWTs.
- Enforce server-side authorization.
- Mask secrets.
- Test access-control boundaries.
- Perform dependency security checks.

Contingency:
- Treat critical security defects as release blockers.

### RSK-009: Local Database Data Loss

Cause:
- Volume deletion.
- Accidental reset.
- Failed migration.
- Local environment problems.

Mitigation:
- Use persistent Docker volumes.
- Document backup and restore.
- Keep seed data scripts.
- Test database restoration.

Contingency:
- Restore from the latest valid backup and rerun approved migrations.

### RSK-010: Django–FastAPI Integration Failure

Cause:
- API contract mismatch.
- Authentication issues.
- Inconsistent error handling.

Mitigation:
- Define API contracts.
- Use protected endpoints.
- Centralize business logic in FastAPI.
- Test admin workflows against FastAPI.

Contingency:
- Correct the API contract and integration tests before enabling the affected admin operation.

### RSK-011: Insufficient Testing

Cause:
- Development pressure.
- Missing test cases.
- Uncovered edge conditions.

Mitigation:
- Map tests to acceptance criteria.
- Test failure paths.
- Include concurrency and payment cases.
- Automate regression tests.

Contingency:
- Delay the affected milestone until required quality checks pass.

### RSK-012: Docker Problems

Mitigation:
- Use consistent Dockerfiles.
- Document environment variables.
- Test clean startup.
- Maintain persistent database storage.

### RSK-013: Jenkins Problems

Mitigation:
- Keep pipeline stages simple.
- Test each stage independently.
- Use secure credentials.
- Keep local test execution available.

### RSK-014: External Provider Downtime

Mitigation:
- Implement timeouts.
- Use retries only when safe.
- Preserve unknown states.
- Maintain reconciliation workflows.
- Use mocks for independent testing.

### RSK-015: Lead Approval Delay

Mitigation:
- Agree on review milestones.
- Share deliverables early.
- Maintain a feedback register.
- Prepare a clear demonstration.

### RSK-016: Performance Degradation

Mitigation:
- Use appropriate indexes.
- Inspect query plans.
- Avoid unnecessary queries.
- Measure API latency.
- Test with representative data volumes.

### RSK-017: Secrets in GitHub

Mitigation:
- Maintain `.gitignore`.
- Use `.env.example` without secrets.
- Store credentials outside source control.
- Scan repository changes.

Contingency:
- Revoke exposed credentials immediately and assess repository history.

### RSK-018: Untracked Requirement Changes

Mitigation:
- Maintain change request records.
- Preserve story IDs.
- Review impact before approval.
- Update document versions.

## 5. Risk Monitoring

Review the risk register at:
- Major milestone completion.
- Architecture review.
- Integration testing.
- Release preparation.
- When a significant change occurs.

## 6. Risk Ownership

The Project Owner / Developer maintains the risk register.

The Project Lead reviews high and critical risks during project milestone reviews.

## 7. Risk Status

| Status | Meaning |
|---|---|
| Open | Risk identified |
| Monitoring | Risk actively tracked |
| Mitigating | Mitigation actions underway |
| Escalated | Requires higher-level decision |
| Closed | Risk no longer applies |

**Document Status:** Draft – Pending Review