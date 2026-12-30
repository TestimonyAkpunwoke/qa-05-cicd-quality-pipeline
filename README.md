# QA-05: Central CI/CD Quality Pipeline

[![Central QA Quality Pipeline](https://github.com/TestimonyAkpunwoke/qa-05-cicd-quality-pipeline/actions/workflows/quality-pipeline.yml/badge.svg?branch=main)](https://github.com/TestimonyAkpunwoke/qa-05-cicd-quality-pipeline/actions/workflows/quality-pipeline.yml)

## 1. Project Overview

**Project:** Central QA Quality Pipeline

**Objective:** Build a centralized CI/CD quality pipeline that validates multiple software projects, evaluates their quality, and controls deployment authorization based on validation results.

The pipeline integrates automated testing and performance validation from three independent QA portfolio projects.

It demonstrates centralized CI orchestration, automated quality enforcement, evidence collection, failure handling, and delivery governance.

## 2. How to Read This Repository

This repository contains the central pipeline implementation and its supporting engineering documentation.

Important evidence:

- **Last verified green baseline before the hardening pass:** [Central QA Quality Pipeline — Run #7](https://github.com/TestimonyAkpunwoke/qa-05-cicd-quality-pipeline/actions/runs/52503616046).
- **Historical controlled failure:** [Central QA Quality Pipeline — Run #3](https://github.com/TestimonyAkpunwoke/qa-05-cicd-quality-pipeline/actions/runs/52494772738). The UI validation job was deliberately failed; the central quality gate failed and deployment authorization was skipped.
- **Branch protection:** The `main-quality-gate` ruleset requires pull requests and the `Central Quality Gate` status check.

The linked runs document the earlier implementation. The current hardening changes require a fresh successful workflow execution before they can be considered validated.

## 3. Integrated QA Projects

| Project | Responsibility | Technology |
|---|---|---|
| QA-02 | UI automation | Playwright, TypeScript |
| QA-03 | API automation | Playwright, TypeScript |
| QA-04 | Performance testing | k6, PostgreSQL, Node.js |

### Upstream repositories

- [QA-02 — Playwright UI Automation Framework](https://github.com/TestimonyAkpunwoke/qa-02-playwright-ui-framework)
- [QA-03 — API Manual and Automated Testing](https://github.com/TestimonyAkpunwoke/qa-03-api-manual-and-automatic-testing)
- [QA-04 — Performance Testing and Analysis](https://github.com/TestimonyAkpunwoke/qa-04-performance-testing-and-analysis)

## 4. Pipeline Architecture

The central workflow coordinates four logical stages:

1. Workflow initialization.
2. Parallel UI, API, and performance validation.
3. Central quality-gate evaluation.
4. Conditional deployment authorization.

```mermaid
flowchart TD
    A[Workflow Trigger] --> B[UI Smoke Tests]
    A --> C[API Tests]
    A --> D[Performance Smoke Tests]

    B --> E[Central Quality Gate]
    C --> E
    D --> E

    E -->|Success| F[Deployment Authorization]
    E -->|Failure| G[Authorization Blocked]

    F --> H[No Production Deployment]
```

The three validation jobs execute independently. The central quality gate evaluates their final outcomes.

All mandatory validation jobs must succeed before deployment authorization can proceed.

The authorization job does not perform an actual deployment.

## 5. Workflow Triggers

The central quality workflow supports:

- Pushes to `main`.
- Pull requests targeting `main`.
- Manual execution through `workflow_dispatch`.

A separate upstream drift-detection workflow supports:

- Daily scheduled execution at 06:00 UTC.
- Manual execution.

The drift workflow compares approved upstream commit references with the current upstream `main` branches.

It does not automatically update the approved revisions.

## 6. Quality Acceptance Criteria

The pipeline enforces the following performance smoke thresholds from the QA-04 k6 script:

| Metric | Acceptance criterion |
|---|---|
| HTTP request failure rate | Below 1% |
| HTTP request duration (p95) | Below 100 ms |
| k6 checks | At least 99% pass rate |

Additional mandatory conditions include:

- Successful dependency installation.
- Successful TypeScript validation where configured.
- Successful UI smoke tests.
- Successful API automation.
- Successful PostgreSQL initialization.
- Successful application build and startup.
- Successful database health check.
- Successful performance smoke execution.

These thresholds are engineering acceptance criteria for the controlled test environment, not production service-level objectives.

## 7. Central Quality Gate

The `Central Quality Gate` job evaluates:

- `ui-tests`
- `api-tests`
- `performance-tests`

All three must report `success`.

A failed, cancelled, or skipped mandatory job prevents the gate from passing.

The deployment-authorization job runs only after the central quality gate succeeds.

## 8. Evidence and Artifacts

The pipeline attempts to preserve validation evidence even when preceding test steps fail.

| Artifact | Contents |
|---|---|
| `ui-smoke-evidence` | Playwright HTML report and test-results directory |
| `api-test-evidence` | Playwright HTML report and test-results directory |
| `performance-smoke-evidence` | Mandatory k6 summary JSON and application log when available |

The performance job collects application logs when available.

The k6 summary JSON is mandatory. The application log is supplementary diagnostic evidence.

Artifact uploads use `if: always()` to attempt evidence collection after failures.

Missing required artifact files are treated as errors.

## 9. Deployment Authorization

A separate deployment-authorization job runs only when the central quality gate succeeds.

It demonstrates the decision to permit a deployment to proceed.

It does not perform an actual production or staging deployment.

No production deployment, post-deployment verification, or rollback was implemented.

## 10. Upstream Version Control

The central pipeline uses approved commit SHAs for the three upstream repositories.

| Project | Approved commit |
|---|---|
| QA-02 | `1b71c1c6749742e36abcf585efb969fdbe850fc5` |
| QA-03 | `f6e56cdfbab58c7703831ade535a4ad98bd2d464` |
| QA-04 | `f7e3103d95bf15dcf561ff69e93ab10efd34f708` |

Pinning revisions improves reproducibility and prevents upstream changes from silently altering the central validation environment.

The separate drift-detection workflow identifies when an upstream `main` branch moves beyond its approved revision.

## 11. Repository Governance

The `main-quality-gate` branch ruleset protects the main branch.

It requires:

- Pull-request-based changes.
- The `Central Quality Gate` status check.

This provides a repository-level enforcement mechanism in addition to the workflow's internal quality gate.

The central workflow uses read-only repository contents permissions.

## 12. Repository Structure

```text
qa-05-cicd-quality-pipeline/
├── .github/
│   └── workflows/
│       ├── quality-pipeline.yml
│       └── upstream-drift.yml
├── docs/
│   ├── architecture.md
│   ├── failure-analysis.md
│   ├── final-report.md
│   ├── pipeline-strategy.md
│   └── quality-gate-policy.md
├── .gitignore
└── README.md
```

## 13. Engineering Decisions

### Independent validation jobs

UI, API, and performance validation execute independently so that one failure does not prevent other useful validation evidence from being collected.

### Centralized quality gate

A dedicated quality gate provides one authoritative result for all mandatory validation jobs.

### Pinned upstream revisions

Fixed commit SHAs improve reproducibility and make upstream changes explicit.

### Required evidence

Missing mandatory evidence is treated as a pipeline failure rather than silently ignored.

### Separate drift detection

Upstream change monitoring is independent of the main quality pipeline. Detected changes require review before approved revisions are updated.

### Authorization instead of deployment

The project demonstrates a deployment-control decision without introducing production infrastructure or claiming to deploy an application.

## 14. Known Limitations

- The central UI workflow executes Chromium smoke tests only.
- The central pipeline does not execute the full cross-browser suite.
- Upstream revisions require deliberate manual review and updating.
- Drift detection identifies changes but does not automatically adopt them.
- No production or staging deployment is implemented.
- No post-deployment verification or rollback is implemented.
- Advanced release strategies are outside the current project scope.

## 15. Future Improvements

1. Integrate a controlled staging deployment.
2. Add post-deployment health checks.
3. Implement rollback procedures.
4. Introduce security and dependency vulnerability scanning.
5. Add automated code-quality analysis.
6. Extend central UI validation to additional browsers.
7. Introduce protected deployment environments and approval controls.
8. Improve operational observability and failure notifications.

## 16. Final Outcome

QA-05 demonstrates how multiple independent QA projects can be integrated into a centralized CI/CD quality pipeline.

The implementation establishes measurable acceptance criteria, collects validation evidence, evaluates mandatory job outcomes, and prevents deployment authorization when quality requirements are not satisfied.

The controlled failure demonstration confirms that a failed mandatory validation prevents deployment authorization.

The result is a foundation for quality-controlled software delivery, with actual deployment automation deliberately left as future work.
