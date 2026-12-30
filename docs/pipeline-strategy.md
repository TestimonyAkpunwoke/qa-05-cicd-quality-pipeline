# QA-05: Central CI/CD Pipeline Strategy

## 1. Purpose

This document defines how the central quality pipeline is triggered, how its validation jobs execute, how evidence is collected, and how validation outcomes affect deployment authorization.

The strategy integrates three independent QA projects into one centralized GitHub Actions workflow.

The objective is to establish a reproducible and enforceable quality-control process before deployment authorization.

## 2. Pipeline Objectives

The pipeline is designed to:

- Coordinate independent UI, API, and performance validation.
- Execute mandatory checks in parallel where possible.
- Enforce measurable quality acceptance criteria.
- Aggregate validation outcomes through a central quality gate.
- Preserve diagnostic evidence.
- Prevent deployment authorization when mandatory checks fail.
- Detect changes in approved upstream repositories.
- Maintain reproducible validation through pinned revisions.

## 3. Workflow Triggers

The main quality workflow supports three triggers.

| Trigger | Purpose |
|---|---|
| Push to `main` | Validate changes merged into the main branch |
| Pull request targeting `main` | Validate proposed changes before merging |
| Manual dispatch | Allow an authorized user to execute the workflow manually |

The upstream drift-detection workflow is independent of the main quality pipeline.

It supports:

- A daily schedule at 06:00 UTC.
- Manual execution through `workflow_dispatch`.

The drift workflow does not automatically update approved upstream revisions.

## 4. Integrated Validation Projects

The central pipeline integrates three upstream repositories.

| Project | Validation responsibility | Execution |
|---|---|---|
| QA-02 | UI automation | Playwright Chromium smoke tests |
| QA-03 | API automation | TypeScript validation and API tests |
| QA-04 | Performance testing | PostgreSQL-backed application and k6 smoke test |

Each project is checked out at an approved commit revision.

## 5. Pipeline Execution Strategy

The central workflow is organized into four logical stages.

### Stage A: Workflow Initialization

GitHub Actions initializes the workflow and prepares the runner environment.

The workflow checks out the central repository and the relevant upstream project revisions.

Dependencies are installed using the projects' lockfiles through `npm ci`.

### Stage B: Parallel Quality Validation

Three independent jobs execute.

#### 5.2.1 UI Validation

**Project:** QA-02

Execution:

1. Check out the approved QA-02 revision.
2. Configure Node.js.
3. Install dependencies.
4. Install Chromium.
5. Execute the tagged smoke suite.
6. Upload Playwright evidence.

Command:

```bash
npx playwright test --grep @smoke --project=chromium
```

The central workflow runs Chromium smoke tests only. It does not execute the complete cross-browser suite.

#### 5.2.2 API Validation

**Project:** QA-03

Execution:

1. Check out the approved QA-03 revision.
2. Configure Node.js.
3. Install dependencies.
4. Run TypeScript validation.
5. Execute API automation.
6. Upload Playwright evidence.

Command:

```bash
npm run test:ci
```

This uses the existing upstream script to perform TypeScript validation and API tests.

#### 5.2.3 Performance Validation

**Project:** QA-04

Execution:

1. Start PostgreSQL 16 as a GitHub Actions service.
2. Check out the approved QA-04 revision.
3. Configure Node.js.
4. Install dependencies.
5. Run TypeScript validation.
6. Build the application.
7. Initialize the database schema.
8. Seed the database.
9. Start the booking API.
10. Verify database readiness through the health endpoint.
11. Install k6 2.4.0.
12. Execute the performance smoke test.
13. Collect application logs when available.
14. Upload performance evidence.

The performance workflow uses the existing QA-04 smoke script.

### Stage C: Central Quality Gate

The central quality gate depends on all three mandatory validation jobs:

- `ui-tests`
- `api-tests`
- `performance-tests`

The gate evaluates their final GitHub Actions results.

A successful outcome requires all three jobs to report `success`.

The gate fails when any mandatory job reports:

- `failure`
- `cancelled`
- `skipped`

The gate uses `if: always()` so that it can evaluate mandatory job outcomes even after validation failures.

### Stage D: Deployment Authorization

Deployment authorization depends on a successful central quality gate.

When the gate passes, the authorization job runs and reports that deployment is authorized.

This is an authorization demonstration only. No application deployment is performed.

## 6. Performance Acceptance Criteria

The QA-04 k6 smoke script defines the performance acceptance thresholds.

| Metric | Threshold |
|---|---|
| HTTP request failure rate | Below 1% |
| p95 response duration | Below 100 ms |
| k6 checks | At least 99% pass rate |

These thresholds are intended for the controlled CI smoke environment.

They are not production service-level objectives or guarantees of production capacity.

A threshold violation causes the performance smoke test to fail.

## 7. Evidence Collection Strategy

Evidence collection is part of the quality pipeline.

| Project | Artifact | Contents |
|---|---|---|
| QA-02 | `ui-smoke-evidence` | Playwright HTML report and test-results directory |
| QA-03 | `api-test-evidence` | Playwright HTML report and test-results directory |
| QA-04 | `performance-smoke-evidence` | Mandatory k6 summary JSON and application log when available |

Artifact uploads use `if: always()` to attempt evidence collection after preceding validation failures.

The upload configuration uses `if-no-files-found: error`.

This ensures that missing required evidence is not silently ignored.

Optional screenshots and traces depend on the test execution and failure conditions.

The QA-04 performance summary is mandatory. Application logs are supplementary diagnostic evidence and are included when available.

Artifact retention is configured in the workflow.

## 8. Failure Handling Strategy

The pipeline separates validation execution from quality evaluation.

If one validation job fails, independent validation jobs can still complete.

The central quality gate evaluates all mandatory job results after they finish.

If any mandatory job does not succeed:

1. The central gate fails.
2. Deployment authorization is skipped.
3. Available test evidence remains available for diagnosis.

This design prevents partial validation success from being interpreted as overall quality approval.

## 9. Upstream Revision Management

The central workflow uses approved commit SHAs rather than tracking upstream `main` branches directly.

Approved revisions:

| Project | Commit SHA |
|---|---|
| QA-02 | `1b71c1c6749742e36abcf585efb969fdbe850fc5` |
| QA-03 | `f6e56cdfbab58c7703831ade535a4ad98bd2d464` |
| QA-04 | `f7e3103d95bf15dcf561ff69e93ab10efd34f708` |

This provides deterministic source selection for the central validation process.

The separate drift-detection workflow compares each approved revision with the current upstream `main` branch.

When drift is detected, the workflow reports a failure.

The expected response is to review the upstream changes, assess their impact, update the approved revision deliberately, and validate the central pipeline again.

Automatic revision updates are not implemented.

## 10. Execution Environment

The central pipeline uses:

- GitHub-hosted Ubuntu runners.
- Node.js 24.
- PostgreSQL 16.
- Playwright from the upstream projects.
- k6 2.4.0.
- GitHub Actions workflow orchestration.

Dependencies are installed from project lockfiles to improve reproducibility.

The performance database uses a CI-only test credential. It is not a production credential.

## 11. Security and Permissions

The central workflow declares read-only repository contents permissions.

The workflow does not require production deployment credentials because actual deployment is outside the implemented scope.

The current implementation does not configure production secrets or deployment environments.

Future deployment integration should use protected GitHub Environments, appropriately scoped secrets, and approval controls.

## 12. Timeouts and Execution Control

The main validation jobs have configured execution timeouts.

| Job | Timeout |
|---|---|
| UI tests | 15 minutes |
| API tests | 15 minutes |
| Performance tests | 15 minutes |
| Central quality gate | 5 minutes |

The drift-detection workflow also has a bounded execution timeout.

Explicit workflow concurrency controls are not currently configured.

## 13. Repository-Level Enforcement

The `main-quality-gate` ruleset protects the `main` branch.

It requires pull-request changes and the `Central Quality Gate` status check.

This means that a failed required quality gate prevents the corresponding pull request from satisfying the configured branch protection requirement.

The workflow's internal gate and repository-level branch protection provide complementary enforcement.

## 14. Success Criteria

The pipeline is considered successful when:

- UI validation succeeds.
- API validation succeeds.
- Performance validation succeeds.
- Required evidence is uploaded.
- The central quality gate succeeds.
- Deployment authorization executes.

A failed mandatory validation must prevent deployment authorization.

A green validation workflow demonstrates permission to proceed, not proof that a production deployment occurred.

## 15. Current Scope and Limitations

Implemented:

- Centralized validation orchestration.
- Parallel UI, API, and performance jobs.
- Central quality-gate enforcement.
- Performance smoke thresholds.
- Test evidence collection.
- Conditional deployment authorization.
- Controlled failure demonstration.
- Pinned upstream revisions.
- Scheduled and manual upstream drift detection.
- Protected main branch.

Not implemented:

- Actual production or staging deployment.
- Post-deployment verification.
- Automated rollback.
- Automatic upstream revision updates.
- Full cross-browser execution in the central UI workflow.
- Explicit concurrency controls.
- Advanced release strategies.

## 16. Strategy Summary

The pipeline combines mandatory quality enforcement, failure evidence collection, deployment authorization, and upstream change monitoring.

It establishes a controlled path from automated validation to an explicit quality decision.

The strategy deliberately separates quality validation from actual deployment automation.
