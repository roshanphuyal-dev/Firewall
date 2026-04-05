# Custom Firewall with Machine Learning

## 1. Project Overview

This project is a hybrid firewall system that combines deterministic rule-based filtering with ML-based anomaly detection. The target is a practical Linux-hosted system with a Python/FastAPI backend, React frontend, PostgreSQL storage, and scikit-learn models for offline-trained inference.

This is not a research playground, enterprise platform, or overengineered security suite. The priority is a working, inspectable, testable system that can be extended safely.

## 2. Development Principles

- Build the working version first. Optimize only after behavior is correct and measurable.
- Prefer simple solutions over complex ones.
- Avoid premature abstraction. Duplicate a small amount of code before introducing shared layers.
- Every module must be testable in isolation.
- Keep responsibilities narrow. One module, one job.
- Log everything important to debugging, security decisions, and system state changes.
- Fail safely. Any uncertain blocking action must default to observation or soft handling first.
- Make changes incrementally. Large rewrites increase risk and reduce traceability.
- Keep operational behavior explicit. Avoid hidden side effects.
- Document internal decisions when they affect debugging, security, or future extension.

## 3. Project Architecture

### Backend API

FastAPI service exposing internal endpoints for firewall events, rules, alerts, system status, model inference requests, and dashboard data.

### ML Module

Offline training and evaluation pipeline using scikit-learn. Produces serialized models and feature-processing artifacts for runtime inference.

### Rule Engine

Deterministic filtering layer for static rules, allowlists, blocklists, thresholds, and policy evaluation. This is the first line of decision-making.

### Capture Module

Collects traffic or system event data needed for rule evaluation and anomaly detection. Must isolate raw capture concerns from policy logic.

### Frontend Dashboard

React interface for viewing firewall status, alerts, logs, rule management, and ML anomaly results. UI should support inspection and control, not visual complexity.

### Database

PostgreSQL stores rules, events, alert history, model metadata, audit-friendly state, and internal operational records.

## 4. Folder Structure

### `backend/`

FastAPI application code, service logic, API schemas, validation, authentication, and database integration.

### `frontend/`

React dashboard, UI components, views, state management, API client code, and frontend tests.

### `ml/`

Training scripts, feature engineering, evaluation code, model serialization, and inference helpers. Keep training and runtime concerns separated.

### `docs/`

Internal notes, architecture decisions, API notes, sprint notes, and operational references. Not public documentation.

### `infra/`

Environment setup, deployment scripts, local orchestration, service configuration, and Linux-specific operational assets.

### `tests/`

Cross-module test suites including unit, integration, white-box, and black-box coverage. Keep test data and fixtures organized and reusable.

## 5. Development Workflow

### Start of a Feature

- Define the feature in one sentence.
- Define the minimum working behavior.
- Identify affected modules.
- List risks: security, blocking behavior, data integrity, and integration impact.
- Decide what can be deferred.

### Task Breakdown

- Break work into small vertical slices.
- Prefer implementation steps that produce a testable result quickly.
- Separate backend, frontend, ML, and infrastructure tasks unless a thin end-to-end slice is required.
- Do not start with abstractions. Start with concrete flow.

### Idea to Implementation to Test

1. Write the intended behavior and scope.
2. Implement the smallest useful version.
3. Add logging at critical paths.
4. Write or update tests.
5. Run local verification.
6. Review edge cases and failure modes.
7. Document anything operationally relevant.

## 6. Git Workflow Rules

### Branch Naming

- `feature/<short-description>`
- `fix/<short-description>`
- `refactor/<short-description>`
- `test/<short-description>`
- `docs/<short-description>`

Examples:

- `feature/rule-engine-mvp`
- `fix/api-input-validation`
- `test/ml-inference-cases`

### Commit Message Format

Use short imperative messages:

- `feat: add initial rule evaluation flow`
- `fix: handle invalid packet metadata`
- `test: add integration coverage for alerts`
- `docs: update internal api notes`

### When to Commit

- Commit when a change is coherent, isolated, and testable.
- Commit after completing a meaningful step, not after every file save.
- Commit before risky refactors.
- Commit after tests pass for the current scope.

### When Not to Commit

- Do not commit broken builds.
- Do not commit placeholder code without a clear reason.
- Do not commit secrets, local overrides, temporary debug hacks, or noisy generated files.
- Do not bundle unrelated changes into one commit.

## 7. Coding Standards

### Backend

- Follow PEP 8.
- Use type hints consistently.
- Prefer small functions with explicit inputs and outputs.
- Keep API handlers thin; move logic into services.
- Validate all request data.
- Avoid implicit global state.

### Frontend

- Use component-based structure.
- Separate presentation, state handling, and API interaction.
- Keep components focused and composable.
- Avoid business logic spread across multiple UI layers.
- Treat the dashboard as an operational tool, not a design showcase.

## 8. Testing Strategy

### Unit Testing

Test small units in isolation:

- rule evaluation
- validators
- feature transformers
- utility functions
- API service functions

### Integration Testing

Test subsystem interaction:

- API with database
- backend with ML inference layer
- rule engine with capture output
- frontend with backend contracts

### White-Box Testing

Test internal branches, failure paths, edge conditions, and decision logic with knowledge of the implementation. Use this especially for rule matching, anomaly scoring paths, and fallback behavior.

### Black-Box Testing

Test behavior from the outside without relying on implementation details. Use realistic inputs and verify observable outputs, status codes, alerts, and UI behavior.

## 9. Sprint Workflow

Sprint length: 2 weeks.

### Start of Sprint

- Define sprint goal.
- Select only work that fits actual capacity.
- Write a short feature list with acceptance criteria.
- Identify dependencies and risks early.
- Reserve time for testing and integration.

### During Sprint

- Work in small completed slices.
- Keep unfinished work visible.
- Re-check scope before expanding features.
- Test continuously, not only at the end.
- Update notes when architecture or behavior changes.

### End of Sprint

- Verify completed work against acceptance criteria.
- Run tests and sanity checks.
- Clean up unfinished branches or notes.
- Record what remains and why.

### Retrospective

- What slowed development?
- What caused rework?
- Which assumptions were wrong?
- Which tooling, tests, or logs need improvement?
- What should be simplified next sprint?

## 10. Feature Development Checklist

Before marking a feature complete:

- Code works in the intended environment.
- Edge cases are reviewed and handled.
- Tests are written or updated.
- Logs exist for important events and failures.
- Internal API behavior is documented if affected.
- No obvious security regression is introduced.
- No unsafe blocking behavior is added.

## 11. ML Development Guidelines

- Train models offline only.
- Keep feature definitions consistent between training and inference.
- Version datasets, preprocessing assumptions, and saved models.
- Save models and associated metadata in a reproducible format.
- Do not mix training logic with inference logic.
- Validate model outputs before using them for any blocking decision.
- Prefer interpretable baseline models before more complex ones.
- Measure false positives and false negatives explicitly.

## 12. Security Guidelines

- Never expose secrets in code, commits, logs, or config files.
- Use environment variables for secrets and environment-specific values.
- Validate and sanitize all external inputs.
- Protect API endpoints with appropriate authentication and authorization.
- Apply least-privilege thinking to services and database access.
- Treat firewall actions as security-sensitive operations by default.
- Review any feature that can affect blocking behavior or system access.

## 13. Logging Guidelines

### Log This

- service startup and shutdown
- rule load/update events
- alert generation
- validation failures
- inference decisions and confidence-related context
- unexpected exceptions
- security-relevant API actions
- database connectivity or persistence failures

### Do Not Log This

- secrets
- credentials
- tokens
- full sensitive payloads unless explicitly sanitized
- unnecessary high-volume raw data that adds noise without diagnostic value

### Log Levels

- `DEBUG`: detailed development diagnostics
- `INFO`: expected lifecycle and operational events
- `WARNING`: suspicious or degraded behavior
- `ERROR`: failed operations that need attention
- `CRITICAL`: severe failures affecting safety, access, or core service availability

## 14. Blocking Rules Safety

- Do not block aggressively.
- Start with monitoring, alerting, or soft-response behavior before hard blocking.
- Always test rule changes and ML-triggered actions in a safe environment first.
- Avoid any action that could lock the system out from legitimate access.
- Keep a recovery path available before enabling stronger enforcement.
- Require confidence and repeatability before enabling automatic blocking from ML output.
- When uncertain, log and alert instead of blocking.

## 15. Common Mistakes to Avoid

- Overengineering before the first working version exists
- Skipping tests because the change looks small
- Mixing capture, rule logic, API logic, and ML responsibilities
- Ignoring logs until debugging becomes difficult
- Trusting ML output without validation
- Adding abstractions to solve hypothetical future problems
- Making firewall behavior harder to inspect
- Expanding sprint scope mid-cycle without reason

## 16. Definition of Done

A task is complete only if:

- Code works as intended.
- Relevant tests pass.
- Important logs exist.
- No major edge case is ignored.
- Internal behavior changes are documented where needed.
- The change does not introduce avoidable security or operational risk.

## 17. Weekly Focus Reminder

- Week 1-2: Foundation
  - establish project skeleton
  - set up backend/frontend/database
  - define data flow and logging baseline
- Week 3: Rule engine
  - implement core filtering behavior
  - add rule storage and evaluation tests
- Week 4-5: ML
  - prepare features
  - train baseline models offline
  - validate inference flow and false-positive behavior
- Week 6+: Integration
  - connect rule engine, ML, API, UI, and database
  - harden tests
  - refine operational safety
