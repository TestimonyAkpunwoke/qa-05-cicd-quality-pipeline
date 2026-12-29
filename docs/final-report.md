# Project 5 — CI/CD Quality Pipeline

## 1. Project Overview

**Project:** Central QA Quality Pipeline  
**Objective:** Build a centralized CI/CD quality pipeline that validates multiple software projects, evaluates their quality, and controls deployment authorization based on validation results.

The pipeline integrates automated testing and performance validation from three existing QA portfolio projects into one centralized workflow.

## 2. Architecture

The pipeline coordinates three independent validation jobs:

1. **UI Automation — Project 2**
   - Playwright
   - Chromium smoke tests
   - HTML test reports and execution evidence

2. **API Automation — Project 3**
   - TypeScript validation
   - Playwright API automation
   - API test reports and execution evidence

3. **Performance Testing — Project 4**
   - PostgreSQL 16 service
   - Database schema and seed setup
   - API health verification
   - k6 performance smoke testing
   - Performance summary and execution evidence

The results feed into a central quality gate. Deployment authorization runs only when the quality gate succeeds.

## 3. Pipeline Flow

```text
                 Code Push / Pull Request
                           |
                           v
                Central QA Pipeline
                           |
             +-------------+-------------+
             |             |             |
             v             v             v
          UI Tests      API Tests    Performance Tests
             |             |             |
             +-------------+-------------+
                           |
                           v
                    Central Quality Gate
                           |
                  +--------+--------+
                  |                 |
                PASS              FAIL
                  |                 |
                  v                 v
          Deployment          Authorization
          Authorization         Blocked
                  |
                  v
          Authorization Granted
          (No production deployment)
```

## 4. Quality Gate Policy

The quality gate requires all mandatory validation jobs to succeed.

Performance acceptance thresholds:

| Metric | Acceptance Threshold |
|---|---|
| HTTP request failure rate | Below 1% |
| HTTP request duration (p95) | Below 500 ms |
| k6 checks | 100% pass rate |

Warnings and non-mandatory observations do not replace mandatory validation results.

A failed mandatory job prevents the quality gate from passing.

## 5. Evidence and Test Results

The workflow uploads the following artifacts:

- `ui-smoke-evidence`
- `api-test-evidence`
- `performance-smoke-evidence`

Artifacts preserve test reports and relevant execution evidence for review.

### Successful Pipeline Execution

The integrated workflow completed successfully, with all validation jobs, the central quality gate, and deployment authorization passing.

### Controlled Failure Simulation

A deliberate failure was introduced into the UI validation job.

Observed behaviour:

- UI smoke job failed.
- API validation passed.
- Performance validation passed.
- Central quality gate failed.
- Deployment authorization was skipped.

The temporary failure was removed, and a subsequent execution returned to a fully successful state.

See [Failure Analysis](failure-analysis.md).

## 6. Deployment Authorization

The project implements a deployment authorization stage rather than a production deployment.

This stage demonstrates that deployment permission is conditional on the central quality gate succeeding.

No production infrastructure or application deployment was performed.

## 7. Engineering Decisions

- Independent validation jobs allow checks to run concurrently.
- A centralized quality gate provides one overall validation outcome.
- Mandatory checks prevent partial success from being treated as overall success.
- Artifacts preserve evidence for audit and troubleshooting.
- Controlled failure simulation verifies failure propagation and deployment blocking.
- Existing project workflows remain separate from the centralized orchestration workflow.

## 8. Current Limitations and Future Improvements

The current implementation is a portfolio-grade CI/CD quality pipeline.

Potential improvements include:

1. Configure GitHub branch protection or repository rulesets to require the quality-gate status check before merging into `main`.
2. Pin external project checkouts to specific commit SHAs for reproducible validation.
3. Introduce an actual staging deployment after successful authorization.
4. Add post-deployment health checks and rollback mechanisms.
5. Add security scanning, dependency auditing, and container image scanning.
6. Extend test execution to additional browser and environment combinations.
7. Introduce environment approvals and deployment secrets for controlled releases.

## 9. Conclusion

The project demonstrates centralized orchestration of UI, API, and performance validation.

It establishes a measurable quality gate, preserves execution evidence, and demonstrates that failed mandatory validation prevents deployment authorization.

The resulting pipeline provides a foundation for quality-controlled software delivery and further DevOps automation.