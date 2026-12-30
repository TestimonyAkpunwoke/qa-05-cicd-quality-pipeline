# QA-05: Quality Gate Policy

## 1. Purpose

This policy defines the minimum quality conditions that must be satisfied before a change can receive deployment authorization through the Central QA Quality Pipeline.

The quality gate provides an explicit pass/fail decision based on the results of mandatory automated validation jobs.

A successful pipeline must demonstrate that the required quality conditions were satisfied, not merely that workflow steps executed.

## 2. Quality Gate Principles

The pipeline follows these principles:

- Mandatory quality checks must pass.
- Failed mandatory checks must block deployment authorization.
- Independent checks should execute even when another check fails.
- Test evidence should be retained for successful and failed runs where possible.
- Warnings must be distinguished from blocking failures.
- Deployment authorization must depend on a successful quality gate.
- Quality thresholds must be explicit and measurable.
- Missing mandatory validation results must never be interpreted as success.

## 3. Mandatory Quality Checks

| Check | Requirement | Failure consequence |
|---|---|---|
| Dependency installation | `npm ci` succeeds | Block |
| TypeScript validation | Type checking succeeds | Block |
| UI automation | Chromium smoke command succeeds | Block |
| API automation | API test command succeeds | Block |
| PostgreSQL readiness | Database service becomes healthy | Block |
| Database initialization | Schema and seed operations succeed | Block |
| API readiness | Database health endpoint responds successfully | Block |
| Performance smoke | All configured k6 thresholds pass | Block |
| Central quality gate | All mandatory jobs report `success` | Block |
| Deployment authorization | Runs only after successful gate | Authorization withheld |

## 4. UI Automation Criteria

**Project:** QA-02

The central pipeline executes the Chromium smoke suite.

Pass conditions:

- Dependencies install successfully.
- Chromium installation succeeds.
- The Playwright smoke command completes successfully.
- The test process exits with code zero.

The central pipeline does not execute the full cross-browser suite. The upstream project retains its broader Chromium, Firefox, and WebKit configuration.

## 5. API Automation Criteria

**Project:** QA-03

The central pipeline executes:

- TypeScript validation.
- API automation tests.

Pass conditions:

- Dependencies install successfully.
- TypeScript validation succeeds.
- API automation succeeds.
- The test process exits with code zero.

The pipeline uses the existing `npm run test:ci` script.

## 6. Database and Application Readiness Criteria

**Project:** QA-04

The performance validation environment requires:

- PostgreSQL 16 service starts successfully.
- Database schema initialization succeeds.
- Database seeding succeeds.
- Application build succeeds.
- Application starts successfully.
- The database health endpoint responds successfully.

Failure of any required setup or readiness step blocks the performance validation job.

## 7. Performance Quality Thresholds

The central pipeline executes the existing QA-04 k6 smoke script.

Its executable threshold configuration is the source of truth.

| Metric | Acceptance threshold |
|---|---|
| HTTP request failure rate | `rate < 0.01` |
| HTTP request duration | `p(95) < 100 ms` |
| k6 checks | `rate >= 0.99` |

These thresholds represent engineering acceptance criteria for the controlled test environment. They are not production service-level objectives.

A failed k6 threshold causes the performance smoke command to fail and prevents the central quality gate from passing.

## 8. Quality Gate Decision

The central quality gate depends on:

- `ui-tests`
- `api-tests`
- `performance-tests`

The gate evaluates their final GitHub Actions results.

### PASS

The gate passes only when:

- UI validation reports `success`.
- API validation reports `success`.
- Performance validation reports `success`.

### FAIL

The gate fails when any mandatory job reports a result other than `success`.

This includes:

- `failure`
- `cancelled`
- `skipped`

The gate uses `if: always()` so that it can evaluate the mandatory job outcomes after independent validation jobs finish.

A failed quality gate prevents the deployment-authorization job from running.

## 9. Blocking Failures and Non-Blocking Warnings

### Blocking failures

Examples include:

- Failed UI smoke test.
- Failed API test.
- TypeScript compilation error.
- Dependency installation failure.
- Database startup or readiness failure.
- Application build or startup failure.
- Performance threshold violation.
- Missing required test evidence.
- Failed mandatory quality gate.

### Non-blocking observations

Examples include:

- Optional diagnostic information unavailable.
- Non-critical performance observations outside defined acceptance criteria.
- Informational findings that do not violate mandatory thresholds.

A warning must never silently override a mandatory failure.

## 10. Artifact and Evidence Requirements

The pipeline attempts to preserve evidence after validation failures.

Required artifacts:

| Project | Required evidence |
|---|---|
| QA-02 | Playwright HTML report and test-results directory |
| QA-03 | Playwright HTML report and test-results directory |
| QA-04 | Mandatory k6 performance summary JSON and application log when available |

The performance job also attempts to collect application logs.

The QA-04 performance evidence artifact includes the k6 summary JSON and the application log when available.

The k6 summary JSON is mandatory. The application log is supplementary diagnostic evidence.

Artifact upload steps use `if: always()` so that evidence collection is attempted even when preceding validation steps fail.

The upload action uses `if-no-files-found: error`. Missing expected files are reported as failures rather than silently ignored.

Optional screenshots and traces are not individually required because they depend on test failure conditions.

## 11. Deployment Authorization

Deployment authorization is permitted only when:

1. All mandatory quality jobs succeed.
2. The central quality gate succeeds.
3. The workflow reaches the authorization stage.

The implemented authorization job reports that deployment is authorized.

It does not perform an actual production or staging deployment.

Post-deployment verification and rollback are not implemented and remain future enhancements.

## 12. Failure Demonstration

The project includes a controlled failure simulation.

A temporary deliberate failure was introduced into the UI validation job.

Observed outcome:

| Job | Result |
|---|---|
| UI Smoke Tests - Chromium | Failed |
| API Tests | Passed |
| Performance Tests | Passed |
| Central Quality Gate | Failed |
| Deployment Authorization | Skipped |

The temporary failure was removed, and a subsequent execution completed successfully.

This experiment demonstrates that a failed mandatory validation prevents deployment authorization.

Other experiments, such as deliberately violating API, database, or performance conditions, remain possible future validation exercises unless separately documented as completed.

## 13. Policy Maintenance

Thresholds and mandatory checks should be reviewed when:

- Application behaviour changes.
- Test coverage changes.
- Performance baselines change.
- Upstream revisions are updated.
- Deployment architecture changes.
- New engineering risks are identified.

Any change to quality acceptance criteria should be documented and justified.

## 14. Definition of Success

The quality gate is considered effective when it demonstrates both outcomes:

- A valid change passes mandatory validation and receives deployment authorization.
- An invalid change fails the relevant checks and is prevented from receiving deployment authorization.

A pipeline that only demonstrates successful execution is insufficient evidence of effective quality governance.
