# QA-05: Failure Simulation and Analysis

## 1. Objective

Verify that the Central QA Quality Pipeline prevents deployment authorization when a mandatory validation job fails.

The experiment evaluates:

- Independent execution of validation jobs.
- Failure propagation to the central quality gate.
- Conditional execution of deployment authorization.
- Recovery after removing the controlled failure.

## 2. Simulation Method

A temporary controlled failure step was introduced into the UI Smoke Tests - Chromium job.

The step deliberately exited with code `1` after the UI smoke tests.

This created a known failure condition without modifying the underlying UI test cases or the upstream QA-02 repository.

## 3. Expected Behaviour

The expected pipeline behaviour was:

1. UI validation reports failure.
2. Independent API and performance validation jobs continue.
3. The central quality gate evaluates all mandatory job results.
4. The quality gate fails because UI validation did not succeed.
5. Deployment authorization is skipped.

## 4. Observed Results

| Job | Result |
|---|---|
| UI Smoke Tests - Chromium | Failed |
| API Tests | Passed |
| Performance Tests | Passed |
| Central Quality Gate | Failed |
| Deployment Authorization | Skipped |

The observed results matched the expected behaviour.

## 5. Analysis

### Independent job execution

The API and performance validation jobs completed successfully despite the deliberate UI job failure.

This demonstrates that the validation jobs are independently orchestrated rather than being stopped immediately by a failure in another job.

### Central quality gate enforcement

The central quality gate evaluated the results of all mandatory validation jobs.

Because the UI validation job did not succeed, the quality gate returned a failure.

This prevents partial success from being interpreted as overall pipeline success.

### Deployment authorization

The deployment-authorization job depends on the central quality gate.

Because the gate failed, the authorization job was skipped.

No production deployment was attempted.

## 6. Recovery

The temporary failure step was removed from the workflow.

A subsequent pipeline execution completed successfully, with all mandatory validation jobs, the central quality gate, and deployment authorization succeeding.

This confirmed that the failure was limited to the controlled experiment.

## 7. Engineering Significance

The experiment demonstrates three important quality-engineering properties:

- **Failure isolation:** An individual validation failure does not prevent independent jobs from completing.
- **Failure propagation:** The central gate correctly evaluates mandatory job outcomes.
- **Delivery control:** Deployment authorization cannot proceed after a failed quality gate.

## 8. Limitations

This experiment deliberately introduced a failure into the UI job.

It does not independently prove the behaviour of every possible failure scenario.

Additional controlled experiments could evaluate:

- API test failure.
- TypeScript validation failure.
- PostgreSQL startup failure.
- API readiness failure.
- k6 threshold violation.
- Missing required artifact evidence.

These are potential additional experiments, not results claimed by this report.

## 9. Conclusion

The controlled failure simulation demonstrated that the Central QA Quality Pipeline correctly handles a failed mandatory validation job.

Independent validation continued, the central quality gate failed, and deployment authorization was skipped.

The experiment provides evidence that the pipeline enforces its intended quality-control boundary.

The test was intentional and did not represent a defect in the underlying UI test suite.
