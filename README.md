# QA Project 5: CI/CD Quality Pipeline

A centralized CI/CD quality pipeline that integrates UI automation, API testing, and performance validation into one automated quality-control process using GitHub Actions.

The pipeline evaluates multiple QA projects, aggregates their results through a central quality gate, preserves execution evidence, and controls deployment authorization based on validation outcomes.

## 1. Project Overview

### Objective

Build a centralized quality pipeline that ensures software changes pass mandatory validation before they are authorized for delivery.

### Engineering Goals

- Integrate multiple independent QA automation projects.
- Automate UI, API, and performance validation.
- Execute independent validation jobs in parallel.
- Establish a centralized quality gate.
- Prevent deployment authorization when mandatory checks fail.
- Preserve test execution evidence through GitHub Actions artifacts.
- Enforce quality requirements through GitHub branch protection.

## 2. Architecture

The pipeline integrates three existing QA projects:

| Integrated Project | Validation Responsibility | Technology |
|---|---|---|
| QA Project 2 | UI smoke testing | Playwright, Chromium |
| QA Project 3 | API automation and type checking | Playwright, TypeScript |
| QA Project 4 | Database, API readiness and performance validation | PostgreSQL, Node.js, k6 |

### Pipeline Execution Flow

```text
             Push / Pull Request / Manual Trigger
                           |
                           v
                 Central QA Pipeline
                           |
              +------------+------------+
              |            |            |
              v            v            v
           UI Tests     API Tests   Performance Tests
              |            |            |
              +------------+------------+
                           |
                           v
                    Central Quality Gate
                           |
                    +------+------+
                    |             |
                   PASS          FAIL
                    |             |
                    v             v
             Deployment       Authorization
             Authorization      Blocked
                    |
                    v
            Authorization Granted
            (No production deployment)
```

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| GitHub Actions | CI/CD orchestration |
| Git and GitHub | Version control and repository management |
| Playwright | UI and API automation |
| TypeScript | Automated test implementation |
| Node.js and npm | Runtime and dependency management |
| PostgreSQL 16 | Database service for performance validation |
| k6 | Performance smoke testing |
| YAML | Workflow configuration |

## 4. Pipeline Jobs

### UI Tests — Chromium

- Checks out the UI automation repository.
- Installs Node.js dependencies.
- Installs Chromium.
- Executes tagged UI smoke tests.
- Uploads UI execution evidence.

### API Tests

- Checks out the API testing repository.
- Installs dependencies.
- Runs TypeScript validation.
- Executes automated API tests.
- Uploads API execution evidence.

### Performance Tests

- Starts PostgreSQL 16 as a CI service.
- Builds and validates the application.
- Applies database schema and seed data.
- Starts the API.
- Verifies database-backed API health.
- Executes k6 performance smoke tests.
- Uploads performance evidence.

### Central Quality Gate

Evaluates all mandatory validation jobs.

The quality gate succeeds only when all required jobs succeed. A failed or skipped mandatory job prevents an overall successful result.

### Deployment Authorization

Runs only when the central quality gate succeeds.

This project implements deployment authorization, not an actual production deployment.

## 5. Quality Gate Criteria

| Metric | Acceptance Threshold |
|---|---|
| HTTP request failure rate | Below 1% |
| HTTP request duration (p95) | Below 500 ms |
| k6 checks | 100% pass rate |
| UI smoke tests | All required tests pass |
| API validation | Type checking and automated tests pass |
| Database readiness | Successful |
| API readiness | Successful |

The performance thresholds apply to the controlled performance test environment, not production service-level objectives.

## 6. Execution Evidence

The pipeline publishes three GitHub Actions artifacts:

- `ui-smoke-evidence`
- `api-test-evidence`
- `performance-smoke-evidence`

These preserve relevant reports and execution results for investigation and review.

## 7. Failure Simulation

A controlled failure was introduced into the UI validation job to verify the pipeline's failure-handling behaviour.

### Observed Results

| Job | Result |
|---|---|
| UI Smoke Tests | Failed |
| API Tests | Passed |
| Performance Tests | Passed |
| Central Quality Gate | Failed |
| Deployment Authorization | Skipped |

The simulation demonstrated that independent jobs continued running while the central quality gate correctly rejected the unsuccessful pipeline.

The temporary failure was subsequently removed, and a successful pipeline execution was restored.

See [Failure Analysis](docs/failure-analysis.md).

## 8. Repository Structure

```text
qa-05-cicd-quality-pipeline/
├── .github/
│   └── workflows/
│       └── quality-pipeline.yml
├── config/
├── scripts/
├── docs/
│   ├── architecture.md
│   ├── pipeline-strategy.md
│   ├── quality-gate-policy.md
│   ├── failure-analysis.md
│   └── final-report.md
├── .gitignore
└── README.md
```

## 9. GitHub Repository Protection

A GitHub ruleset named `main-quality-gate` is active.

It requires the `Central Quality Gate` status check to pass before a pull request can be merged into the default `main` branch.

This provides repository-level enforcement in addition to the validation performed by GitHub Actions.

## 10. Documentation

Further project documentation:

- [Architecture](docs/architecture.md)
- [Pipeline Strategy](docs/pipeline-strategy.md)
- [Quality Gate Policy](docs/quality-gate-policy.md)
- [Failure Analysis](docs/failure-analysis.md)
- [Final Project Report](docs/final-report.md)

## 11. Limitations and Future Improvements

The current implementation demonstrates centralized CI validation and deployment authorization.

Potential improvements include:

- Pinning external project checkouts to specific commit SHAs.
- Adding security and dependency vulnerability scanning.
- Introducing a real staging deployment.
- Adding post-deployment health checks and rollback mechanisms.
- Implementing environment approvals and deployment secrets.
- Extending validation to additional browsers and environments.

## 12. Conclusion

This project demonstrates how independent QA automation projects can be integrated into a centralized CI/CD quality pipeline.

It combines automated validation, measurable quality criteria, execution evidence, failure handling, deployment authorization, and GitHub repository protection.

The result is a practical foundation for quality-controlled software delivery and further DevOps engineering.