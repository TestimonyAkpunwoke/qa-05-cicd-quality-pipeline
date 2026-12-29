# QA-05: CI/CD Pipeline Execution Strategy

## 1. Purpose

This document defines how the central quality pipeline is triggered,
how its jobs execute, how test evidence is collected, and how failures
affect delivery decisions.

The pipeline coordinates QA-02, QA-03 and QA-04.

## 2. Pipeline triggers

The initial pipeline supports three triggers:

| Trigger | Purpose |
|---|---|
| Pull request to main | Validate proposed changes |
| Push to main | Validate committed changes |
| Manual dispatch | Allow controlled execution when needed |

The pipeline will initially run against the latest main branch of each
integrated QA repository.

## 3. Pipeline execution stages

### Stage A: Initialization

- Start the GitHub Actions workflow.
- Check out the Project 5 repository.
- Prepare the execution environment.
- Retrieve the three integrated QA repositories.

### Stage B: Parallel quality validation

The following jobs execute independently and can run in parallel.

**UI validation — QA-02**

- Install Node.js dependencies using npm ci.
- Install the Chromium browser.
- Execute the existing UI smoke test command.
- Preserve Playwright reports and failure evidence.

**API validation — QA-03**

- Install Node.js dependencies using npm ci.
- Execute TypeScript type checking.
- Execute the existing API automation suite.
- Preserve Playwright reports and failure evidence.

**Performance validation — QA-04**

- Provision PostgreSQL.
- Install Node.js dependencies.
- Validate TypeScript and build the API.
- Initialize and seed the database.
- Start the API and verify database connectivity.
- Execute the k6 performance smoke test.
- Preserve the performance summary.

### Stage C: Central quality gate

The quality gate depends on all mandatory validation jobs.

It evaluates whether:

- UI validation passed.
- API validation passed.
- Performance validation passed.

If any mandatory job fails, the central quality gate fails.

A failed quality gate must prevent deployment.

### Stage D: Deployment and verification

Deployment is a later pipeline stage.

It will only proceed after successful mandatory quality validation.

Post-deployment verification will include:

- Application health check.
- Basic deployment smoke test.
- Verification that the deployed application is responding correctly.

The deployment target will be selected during the deployment implementation stage.

## 4. Execution strategy

### Parallel execution

UI, API and performance validation are independent jobs.

They should execute concurrently to reduce total pipeline duration.

The central quality gate waits for all mandatory jobs to finish.

### Failure handling

The pipeline must not hide mandatory test failures.

A failed test, failed build, unavailable database or failed performance
threshold must produce a failed job.

Failure evidence should still be uploaded whenever possible.

The pipeline should continue collecting results from independent jobs
even if one job fails.

### Timeouts

Jobs should have explicit timeout limits to prevent indefinitely
running workflows.

Timeouts will be selected according to the expected duration of each job.

## 5. Performance execution policy

The normal pull-request pipeline runs a short k6 performance smoke test.

Longer performance profiles remain separate:

- Baseline testing.
- Load testing.
- Stress testing.
- Spike testing.
- Endurance testing.

These longer tests will be available through manual or scheduled execution.

This prevents lengthy performance tests from slowing down routine
pull-request feedback.

## 6. Test evidence and artifacts

The pipeline should retain relevant execution evidence.

| Project | Evidence |
|---|---|
| QA-02 | Playwright HTML report, screenshots and traces when available |
| QA-03 | Playwright API report and test results |
| QA-04 | k6 performance summary and relevant logs |

Artifacts should be uploaded even when tests fail, where possible.

Artifact retention should be explicitly configured.

## 7. Permissions and security

- Use least-privilege GitHub Actions permissions.
- Do not store credentials in source code.
- Use GitHub Secrets for sensitive values.
- Use GitHub Environments for deployment controls where appropriate.
- Avoid exposing secrets in workflow logs.

## 8. Upstream repository changes

Each integrated QA project retains its own independent CI workflow.

A change to an upstream repository does not automatically trigger
the Project 5 workflow.

The initial central pipeline will run when Project 5 itself is
triggered, using the latest main-branch versions of the integrated
repositories.

A future enhancement may introduce cross-repository triggers or
scheduled integration runs.

## 9. Concurrency and reproducibility

The pipeline should avoid unnecessary overlapping executions for
the same change.

Project versions, Node.js versions, browser versions and test
dependencies should be controlled where practical.

The initial implementation uses main-branch checkouts. A later
improvement can pin upstream repositories to specific commit SHAs
for reproducible integration runs.

## 10. Success criteria

The pipeline is successful when:

- All mandatory validation jobs complete successfully.
- The central quality gate passes.
- Test evidence is available.
- Deployment is permitted only after the quality gate passes.
- Post-deployment verification succeeds when deployment is enabled.

A green workflow without meaningful quality enforcement does not
satisfy this project's objectives.
