# QA-05: Quality Gate Policy

## 1. Purpose

This policy defines the minimum quality conditions that must be
satisfied before a change can progress through the delivery pipeline.

The quality gate provides an explicit pass/fail decision based on
automated validation results.

A successful pipeline must demonstrate that mandatory quality
conditions were satisfied, not merely that workflow steps executed.

## 2. Quality gate principles

The pipeline follows these principles:

- Mandatory quality checks must pass.
- Failed mandatory checks must block delivery.
- Independent checks should execute even when another check fails.
- Test evidence should be retained for successful and failed runs.
- Warnings must be distinguished from blocking failures.
- Deployment must depend on a successful quality gate.
- Quality thresholds must be explicit and measurable.

## 3. Mandatory quality checks

| Check | Requirement | Failure consequence |
|---|---|---|
| Dependency installation | npm ci succeeds | Block |
| TypeScript validation | No type errors | Block |
| UI automation | All mandatory smoke tests pass | Block |
| API automation | All mandatory API tests pass | Block |
| PostgreSQL readiness | Database accepts connections | Block |
| API readiness | Application health check succeeds | Block |
| Performance smoke | Defined k6 thresholds pass | Block |
| Quality gate | All mandatory jobs pass | Block |
| Deployment verification | Application health check succeeds | Fail deployment verification |

## 4. UI automation criteria

Project: QA-02

The central pipeline will execute the Chromium smoke suite.

Pass conditions:

- Playwright execution completes successfully.
- No mandatory smoke test fails.
- The test process exits successfully.

The existing cross-browser workflow remains responsible for
Chromium, Firefox and WebKit validation.

## 5. API automation criteria

Project: QA-03

The central pipeline will execute:

- TypeScript type checking.
- API automation tests.

Pass conditions:

- TypeScript validation succeeds.
- All mandatory API tests pass.
- The test process exits successfully.

## 6. Database and application readiness criteria

Project: QA-04

The performance validation environment requires:

- PostgreSQL service starts successfully.
- Database schema initialization succeeds.
- Database seed operation succeeds.
- Application starts successfully.
- Database health endpoint responds successfully.

Failure of any required setup or readiness step blocks the
performance validation job.

## 7. Performance quality thresholds

Project: QA-04

The central pipeline will use the existing k6 smoke test and
its configured thresholds.

Initial performance acceptance criteria:

| Metric | Requirement |
|---|---|
| HTTP request failure rate | Below 1% |
| p95 response duration | Below 500 ms |
| Mandatory k6 checks | 100% pass |

These are initial engineering acceptance thresholds for this
controlled test environment, not production service-level
objectives.

The existing k6 script is the executable source of truth.
The thresholds must be verified against its actual configuration
before the central workflow is implemented.

## 8. Quality gate decision

The central quality gate depends on all mandatory validation jobs.

The decision is binary:

PASS:
- Every mandatory validation job succeeds.
- The pipeline may proceed to an authorized deployment stage.

FAIL:
- At least one mandatory validation job fails.
- Deployment is blocked.
- Failure evidence is retained where possible.

A skipped or cancelled mandatory job must never be interpreted
as a successful quality check.

## 9. Blocking failures and non-blocking warnings

### Blocking failures

Examples:

- Failed UI smoke test.
- Failed API test.
- TypeScript compilation error.
- Database startup or readiness failure.
- Application startup failure.
- Performance threshold violation.
- Failed mandatory quality gate.

### Non-blocking warnings

Examples:

- Optional diagnostic information unavailable.
- Non-critical report formatting issue.
- Informational performance observation outside the
  explicitly defined acceptance criteria.

A warning must never silently override a mandatory failure.

## 10. Artifact and evidence requirements

The pipeline should preserve:

- UI Playwright reports.
- UI screenshots and traces when available.
- API Playwright reports.
- Performance smoke summaries.
- Relevant application logs when setup or readiness fails.

Artifact upload should run even after a mandatory test failure,
where possible.

Artifact upload failure must be reported distinctly from
the underlying test result.

## 11. Deployment authorization

Deployment is permitted only when:

1. All mandatory quality jobs pass.
2. The central quality gate passes.
3. The workflow is running in an authorized deployment context.

A failed quality gate must prevent deployment.

Post-deployment verification is mandatory whenever deployment
is executed.

## 12. Failure demonstration requirements

The project must demonstrate that quality gates work under
failure conditions.

Planned controlled experiments:

| Experiment | Expected outcome |
|---|---|
| Introduce a failing UI assertion | UI job fails; deployment blocked |
| Introduce a failing API assertion | API job fails; deployment blocked |
| Violate a k6 threshold | Performance job fails; deployment blocked |
| Simulate database unavailability | Performance setup fails; deployment blocked |
| Simulate failed deployment health check | Deployment verification fails |

These experiments must use controlled test changes and must
not compromise the completed project repositories.

## 13. Policy maintenance

Thresholds and mandatory checks should be reviewed when:

- Application behaviour changes.
- Test coverage changes.
- Performance baselines change.
- Deployment architecture changes.
- New risks are identified.

Any change to quality acceptance criteria should be documented
and justified.

## 14. Definition of success

The quality gate is considered effective when it demonstrates
both outcomes:

- A valid change passes all mandatory checks and is permitted
  to progress.
- An invalid change fails the relevant checks and is prevented
  from progressing.

A pipeline that only demonstrates successful execution is
not sufficient evidence of effective quality governance.
