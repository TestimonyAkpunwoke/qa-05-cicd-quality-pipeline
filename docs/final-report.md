# QA-05: Central CI/CD Quality Pipeline — Final Report

## 1. Executive Summary

QA-05 implements a centralized CI/CD quality pipeline that coordinates automated validation across three independent QA portfolio projects.

The pipeline integrates:

- UI automation from QA-02.
- API automation from QA-03.
- Performance smoke testing from QA-04.

It consolidates their results through a central quality gate and controls deployment authorization based on the outcome.

The project demonstrates practical CI/CD orchestration, automated quality enforcement, evidence collection, failure handling, and repository governance.

## 2. Project Objectives

The project aimed to:

1. Integrate existing QA automation projects into one workflow.
2. Execute independent validation jobs in parallel.
3. Establish measurable quality acceptance criteria.
4. Enforce a central pass/fail quality gate.
5. Preserve test evidence for inspection.
6. Prevent deployment authorization when mandatory validation fails.
7. Demonstrate controlled failure handling.
8. Improve reproducibility through pinned upstream revisions.

## 3. Implemented Architecture

The pipeline contains four logical stages:

1. Workflow initialization.
2. Parallel UI, API, and performance validation.
3. Central quality-gate evaluation.
4. Conditional deployment authorization.

The three validation jobs operate independently. The central gate evaluates their final results.

Deployment authorization is granted only when every mandatory validation job succeeds.

The authorization stage does not perform an actual deployment.

## 4. Integrated Projects

| Project | Responsibility | Validation |
|---|---|---|
| QA-02 | UI quality | Playwright Chromium smoke tests |
| QA-03 | API quality | TypeScript validation and API automation |
| QA-04 | Performance quality | PostgreSQL-backed application and k6 smoke test |

### Upstream repositories

- [QA-02 — Playwright UI Automation Framework](https://github.com/TestimonyAkpunwoke/qa-02-playwright-ui-framework)
- [QA-03 — API Manual and Automated Testing](https://github.com/TestimonyAkpunwoke/qa-03-api-manual-and-automatic-testing)
- [QA-04 — Performance Testing and Analysis](https://github.com/TestimonyAkpunwoke/qa-04-performance-testing-and-analysis)

## 5. Quality Acceptance Criteria

The central pipeline enforces the following performance smoke thresholds from the QA-04 k6 script:

| Metric | Acceptance criterion |
|---|---|
| HTTP request failure rate | Below 1% |
| HTTP request duration | p95 below 100 ms |
| k6 checks | At least 99% |

Additional mandatory conditions include:

- Successful dependency installation.
- Successful TypeScript validation where configured.
- Successful UI and API automation.
- Successful PostgreSQL initialization and readiness checks.
- Successful application build and startup.
- Successful execution of the performance smoke test.

The performance thresholds are acceptance criteria for the controlled CI environment, not production service-level objectives.

## 6. Central Quality Gate

The `Central Quality Gate` job evaluates:

- `ui-tests`
- `api-tests`
- `performance-tests`

All three must report `success`.

A failed, cancelled, or skipped mandatory job prevents the gate from passing.

The deployment-authorization job depends on the successful completion of this gate.

## 7. Failure Simulation

A controlled failure was introduced into the UI validation job.

Observed outcome:

| Job | Result |
|---|---|
| UI validation | Failed |
| API validation | Passed |
| Performance validation | Passed |
| Central Quality Gate | Failed |
| Deployment Authorization | Skipped |

The temporary failure was subsequently removed, and a later execution completed successfully.

This demonstrates that the pipeline can isolate an individual validation failure while preventing overall quality approval.

See [Failure Analysis](failure-analysis.md).

## 8. Pipeline Evidence

The last verified green baseline before this hardening pass was:

- [Central QA Quality Pipeline — Run #7](https://github.com/TestimonyAkpunwoke/qa-05-cicd-quality-pipeline/actions/runs/52503616046)

The historical controlled failure demonstration was:

- [Central QA Quality Pipeline — Run #3](https://github.com/TestimonyAkpunwoke/qa-05-cicd-quality-pipeline/actions/runs/52494772738)

These runs document the earlier pipeline implementation. The current hardening changes require a new successful workflow execution before they can be considered validated.

The pipeline is configured to upload:

- QA-02 Playwright HTML report and test-results evidence.
- QA-03 Playwright HTML report and test-results evidence.
- QA-04 k6 performance summary JSON and application log when available.

Artifact upload is attempted even when preceding validation steps fail.

The k6 summary JSON is mandatory. The application log is supplementary diagnostic evidence collected when available.

Missing required evidence is treated as an error.

## 9. Reproducibility and Upstream Change Control

The central pipeline references specific approved upstream commit SHAs for QA-02, QA-03, and QA-04.

This prevents upstream changes from silently altering the code under test in the central pipeline.

A separate Upstream Drift Detection workflow compares the approved revisions with the upstream repositories' current `main` branches.

It runs on a daily schedule and supports manual execution.

Detected drift requires review and an intentional update of the approved revisions.

## 10. Repository Governance

The `main` branch is protected by the `main-quality-gate` ruleset.

The ruleset requires pull-request changes and the `Central Quality Gate` status check.

This establishes a repository-level enforcement mechanism in addition to the workflow's internal quality gate.

The workflow uses read-only repository contents permissions.

## 11. Technology Stack

- GitHub Actions
- Git and GitHub
- Node.js
- TypeScript
- Playwright
- PostgreSQL 16
- k6 2.4.0
- YAML
- Bash

## 12. Engineering Decisions

### Independent validation jobs

The validation jobs run independently so that one failure does not prevent other useful validation evidence from being collected.

### Centralized quality gate

A dedicated quality gate provides one authoritative result for the mandatory validation jobs.

### Pinned upstream revisions

Fixed commit SHAs improve reproducibility and make upstream changes explicit.

### Required evidence

Artifact upload failures are treated as pipeline failures when required evidence is missing.

### Separate drift detection

Upstream change monitoring is separated from the main quality pipeline. A detected change does not automatically modify approved revisions.

### Authorization instead of deployment

The project demonstrates a deployment-control decision without introducing production infrastructure or claiming to deploy an application.

## 13. Scope and Limitations

### Implemented

- Central orchestration of three QA projects.
- Parallel automated validation.
- Performance smoke thresholds.
- Central quality-gate enforcement.
- Conditional deployment authorization.
- Test evidence collection.
- Controlled failure simulation.
- Upstream commit pinning.
- Scheduled and manual upstream drift detection.
- Protected main branch with required quality status check.

### Not implemented

- Actual production or staging deployment.
- Post-deployment health verification.
- Automated rollback.
- Automatic upstream pin updates.
- Cross-browser execution in the central UI job.
- Automated deployment infrastructure.
- Advanced release strategies such as canary or blue-green deployment.

These limitations define the current project boundary and provide opportunities for future development.

## 14. Future Improvements

Potential enhancements include:

1. Integrate a real deployment target.
2. Add post-deployment smoke tests.
3. Implement rollback procedures.
4. Add security scanning and dependency vulnerability checks.
5. Add automated code-quality analysis.
6. Extend central UI validation to additional browsers.
7. Introduce release approval and environment protection rules.
8. Improve operational observability and failure notifications.

## 15. Final Assessment

QA-05 demonstrates how independent quality-engineering projects can be integrated into a centralized CI/CD workflow.

The implementation establishes measurable acceptance criteria, collects validation evidence, evaluates mandatory job outcomes, and prevents deployment authorization when quality requirements are not satisfied.

Combined with the controlled failure demonstration and repository protection rules, the project provides practical evidence of CI/CD quality governance and delivery-control engineering.

The project is complete within its documented scope. The current hardening changes remain subject to a fresh successful pipeline execution and review before final acceptance.
