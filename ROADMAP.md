# Roadmap

This roadmap distinguishes capabilities observed in the implementation from potential product and service extensions. It is not a delivery commitment. Priorities and acceptance criteria should be agreed with customers, operators, and engineering owners.

## Implemented baseline

- OpenClaw-based multi-agent engineering roles with explicit delegation and tool policies.
- Docker-backed engineering sessions, project contexts, and Git worktree workflows.
- Local model backends configured in the runtime; model-service availability and capacity remain operational concerns.
- Selected repository and documentation integrations.
- ESP-IDF 6.0 tooling for Software and QA, including an exercised stdio MCP build path and host-side `pytest-embedded` checks.
- Approval-gated Capella/Python4Capella and FreeCAD host bridges.
- Deterministic, read-oriented log querying with source hashes and original line references.
- Human-supervised engineering workflow and role-specific QA practices.

## Future capabilities

### Retrieval-Augmented Generation (RAG)

Design and validate retrieval over approved engineering documents with source attribution, access-aware indexing, lifecycle management, and leakage testing. RAG is not part of the verified baseline.

### Accelerated inference

Evaluate GPU-backed local inference for latency, throughput, model quality, energy, cost, and operational support. Hardware selection, scheduling, model serving, and recovery need separate validation. GPU acceleration is not currently claimed as implemented.

### EDA and electronics automation

Assess schematic and PCB workflows, simulation, library provenance, design-rule checks, and evidence integration. Tool selection and license constraints are customer-specific. A validated EDA integration is future work.

### Advanced MBSE

Extend systems-modeling workflows toward model synchronization, requirements traceability, impact analysis, model validation, and controlled exchange with engineering lifecycle systems. The current Capella bridge is a bounded integration, not an advanced MBSE platform.

### Engineering performance metrics

Define measures for flow time, review latency, rework, evidence completeness, tool reliability, and engineering outcomes. Metrics should respect project confidentiality, distinguish activity from value, and avoid incentivizing unsafe or low-quality automation. No production metrics service is part of the baseline.

### Engineering governance

Develop customer-tailored decision rights, role and access reviews, AI usage policies, model and tool approval, change control, audit and retention practices, risk management, and human acceptance gates. Governance must align with the customer's processes and applicable obligations; it is not supplied as a certified compliance package.

### Productization and support

- Supported compatibility matrix, upgrade lifecycle, and release acceptance packs.
- Repeatable customer-specific implementation profiles and recovery exercises.
- Operational health monitoring and agreed support service levels.
- Organization identity and audit integrations validated per target.
- Expanded tool-failure, policy-drift, and recovery coverage.
- Hardware-in-the-loop and lab orchestration subject to separate safety review.

## Entry criteria

A roadmap item becomes an implemented capability only after scope, owner, data and security review, compatibility, acceptance criteria, representative evidence, and support ownership are defined. Customer-specific work should remain labeled as such until it is generalized and supported.
