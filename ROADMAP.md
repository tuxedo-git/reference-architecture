# Roadmap

This roadmap distinguishes capabilities already observed in the reference environment from potential product and service extensions. It is not a delivery commitment. Priorities should be set with customers, operators, and engineering owners.

## Implemented baseline

- OpenClaw-based multi-agent engineering roles with isolated role workspaces and explicit delegation policy.
- Docker-backed engineering sessions and project-specific Git worktrees.
- Local model serving configured in the environment, subject to operational availability and capacity.
- Selected repository and documentation integrations.
- ESP-IDF 6.0 tooling for Software and QA, including an exercised stdio MCP build path and host-side `pytest-embedded` checks.
- Approval-gated Capella/Python4Capella and FreeCAD host bridges.
- Deterministic, read-oriented log querying with source hashes and original line references.
- Human-supervised engineering workflow and role-specific QA practices.

## Future capabilities

### Productization and support

- Supported compatibility matrix, upgrade policy, and release lifecycle.
- Repeatable customer-specific deployment profiles and acceptance packs.
- Operational dashboards, health checks, backup recovery exercises, and support service levels.
- Organization identity, audit retention, and policy integration validated for each target.

### Engineering workflow

- Hardware-in-the-loop and lab orchestration with explicit safety review.
- Broader validated EDA, simulation, and systems lifecycle integrations.
- More complete reusable requirement and evidence traceability.
- Expanded test coverage for tool failures, policy drift, and recovery.

### Model operations

- Deployment profiles for different privacy, latency, and capacity requirements.
- Measured model selection and resource planning, with documented data routes.
- Optional accelerated inference where suitable hardware and operational controls exist.

## Entry criteria

A roadmap item becomes an implemented capability only after ownership, scope, security review, compatibility, acceptance criteria, and representative test evidence are defined. Customer-specific work should be labeled as such until it is generalized and supported.
