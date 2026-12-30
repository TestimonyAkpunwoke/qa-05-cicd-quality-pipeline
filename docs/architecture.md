# QA-05: CI/CD Quality Pipeline Architecture

## 1. Purpose

This document describes the implemented architecture of the Central QA Quality Pipeline.

The system coordinates three independent QA repositories and consolidates their validation results into one mandatory quality-gate decision.

The architecture separates validation, quality evaluation, deployment authorization, and upstream version monitoring.

## 2. Architectural Components

### 2.1 Central orchestration repository

The Project 5 repository contains:

- `.github/workflows/quality-pipeline.yml`
- `.github/workflows/upstream-drift.yml`
- Project documentation.

The central workflow checks out approved versions of the integrated repositories into temporary GitHub Actions runner directories.

The upstream repositories are not copied into or maintained as submodules in this repository.

### 2.2 Integrated validation systems

| Component | Technology | Responsibility |
|---|---|---|
| QA-02 | Playwright, TypeScript, Chromium | UI smoke validation |
| QA-03 | Playwright, TypeScript | API automation and type checking |
| QA-04 | Node.js, PostgreSQL 16, k6 | API readiness and performance smoke validation |

### 2.3 Central quality gate

The quality gate depends on all three mandatory validation jobs.

It evaluates their final GitHub Actions job results:

- `success`: validation passed.
- `failure`: validation failed.
- `cancelled`: validation was cancelled.
- `skipped`: validation did not execute.

Only three successful results produce a passing quality gate.

The gate uses `if: always()` so that it can evaluate the mandatory job results even when one or more validation jobs fail.

### 2.4 Deployment authorization

The deployment-authorization job depends on the central quality gate.

It runs only when the quality gate succeeds.

The implemented job prints authorization messages. It does not deploy an application or interact with production infrastructure.

### 2.5 Upstream drift detection

The separate upstream drift workflow checks the current `main` commit of each integrated repository.

It compares those commits with the approved SHAs in the central workflow.

A mismatch produces a failed drift-detection run. It does not automatically change the approved commits.

## 3. Logical Architecture

```text
                   GitHub Events
             Push / Pull Request / Manual
                         |
                         v
              Central Quality Pipeline
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
          QA-02        QA-03        QA-04
          UI Tests     API Tests    Performance
             |           |           |
             +-----------+-----------+
                         |
                         v
                Central Quality Gate
                         |
                   +-----+-----+
                   |           |
                  PASS        FAIL
                   |           |
                   v           v
             Deployment    Authorization
             Authorization   Blocked
                   |
                   v
             Authorization
                Granted
             (No deployment)


              Separate Scheduled Workflow
                         |
                         v
               Upstream Drift Check
                         |
             +-----------+-----------+
             |                       |
          No Drift                  Drift
             |                       |
             v                       v
          Success                  Failure
```

## 4. Validation Job Responsibilities

### 4.1 UI validation — QA-02

The central pipeline:

1. Checks out the approved QA-02 commit.
2. Installs Node.js dependencies using `npm ci`.
3. Installs Chromium and its required system dependencies.
4. Runs the tagged smoke tests using Playwright.
5. Uploads the HTML report and test-results directory.

The central workflow executes Chromium smoke tests only. The upstream project retains its broader browser test configuration.

### 4.2 API validation — QA-03

The central pipeline:

1. Checks out the approved QA-03 commit.
2. Installs dependencies.
3. Executes `npm run test:ci`.
4. Performs TypeScript validation.
5. Runs the API automation suite.
6. Uploads the Playwright report and test-results directory.

### 4.3 Performance validation — QA-04

The central pipeline:

1. Checks out the approved QA-04 commit.
2. Starts a PostgreSQL 16 service.
3. Installs dependencies.
4. Performs TypeScript validation.
5. Builds the booking API.
6. Initializes the database schema.
7. Seeds the database.
8. Starts the API.
9. verifies database connectivity through `/health/db`.
10. Executes the k6 smoke test.
11. Collects application logs when available.
12. Uploads the required k6 summary.

The k6 thresholds are defined in the upstream smoke script.

## 5. Quality Gate Data Flow

Each validation job produces a GitHub Actions result.

The central gate receives the results through the `needs` context.

The decision is equivalent to:

```bash
if [ "$UI_RESULT" != "success" ] ||
   [ "$API_RESULT" != "success" ] ||
   [ "$PERFORMANCE_RESULT" != "success" ]; then
  exit 1
fi
```

This prevents a skipped, cancelled, or failed mandatory job from being treated as successful validation.

## 6. Reproducibility and Version Control

The central workflow uses fixed commit SHAs:

| Repository | Approved commit |
|---|---|
| QA-02 | `1b71c1c6749742e36abcf585efb969fdbe850fc5` |
| QA-03 | `f6e56cdfbab58c7703831ade535a4ad98bd2d464` |
| QA-04 | `f7e3103d95bf15dcf561ff69e93ab10efd34f708` |

This makes each central run reproducible against known upstream revisions.

The separate drift workflow detects when an upstream `main` branch advances beyond its approved commit.

Updating a pin requires deliberate review and a corresponding change to the central workflow and drift policy.

## 7. Security and Permissions

The workflows declare:

```yaml
permissions:
  contents: read
```

The performance workflow uses a CI-only PostgreSQL password for its temporary service.

No production deployment credentials are required because deployment is not implemented.

Future deployment integration should use protected GitHub Environments and appropriately scoped secrets.

## 8. Architectural Boundaries

Implemented:

- Central GitHub Actions orchestration.
- Parallel UI, API, and performance validation.
- Central mandatory quality gate.
- Conditional deployment authorization.
- Artifact collection.
- Fixed upstream commit references.
- Scheduled and manual upstream drift detection.

Not implemented:

- Production or staging deployment.
- Post-deployment verification.
- Automated rollback.
- Cross-repository event triggers.
- Automated upstream pin updates.
- Cross-browser execution in the central pipeline.
- Explicit workflow concurrency controls.

## 9. Conclusion

The architecture establishes a centralized quality-validation and authorization layer across independent QA projects.

It emphasizes reproducibility, independent validation, explicit quality decisions, evidence preservation, and controlled awareness of upstream changes.

Actual application deployment remains outside the implemented architecture.
```

After saving, tell me. We'll proceed to `docs/pipeline-strategy.md`.