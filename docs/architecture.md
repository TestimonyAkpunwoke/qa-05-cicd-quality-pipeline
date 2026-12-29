# QA-05: CI/CD Quality Pipeline Architecture

## 1. Purpose

This project implements a central CI/CD quality pipeline that integrates three
independent QA automation projects:

- Project 2: Playwright UI automation.
- Project 3: API automation and TypeScript validation.
- Project 4: Performance testing using Grafana k6.

The objective is to make software quality checks part of a controlled delivery
process, enforce quality gates, preserve test evidence, and prevent changes
from progressing when mandatory quality conditions fail.

## 2. Architectural approach

The architecture uses two levels of CI orchestration.

### Level 1: Independent project pipelines

Each project retains its existing GitHub Actions workflow.

These workflows validate changes made directly to their respective repositories.

### Level 2: Central quality pipeline

Project 5 acts as the central orchestrator.

It checks out the three project repositories and executes their existing
validation commands in independent jobs.

The central pipeline does not replace or duplicate the individual project
workflows.

## 3. High-level architecture

```mermaid
flowchart TD
    A[Project 5 push / pull request / manual trigger]
    B[GitHub Actions orchestrator]

    C[Project 2 - UI tests]
    D[Project 3 - API tests]
    E[Project 4 - Performance smoke]

    F[Central quality gate]
    G[Block delivery]
    H[Allow deployment]
    I[Post-deployment verification]

    A --> B
    B --> C
    B --> D
    B --> E
    C --> F
    D --> F
    E --> F
    F -->|Failure| G
    F -->|Success| H
    H --> I