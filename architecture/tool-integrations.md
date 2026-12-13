# Tool Integrations and Authorization Matrix

This matrix reflects the configured Tux-edo implementation snapshot. It describes role allowlists and observed integration status, not a universal product entitlement. Access must still be confirmed in a fresh session after runtime or integration changes.

| Integration | Authorized roles in the current configuration | Capability | Implementation status and boundary |
|---|---|---|---|
| Espressif documentation MCP | Systems, Software, Electronics, QA | Search and retrieve Espressif technical documentation | Enabled and exercised by each listed role. Results may refer to documentation versions other than the project's pinned SDK; engineers must check applicability. |
| ESP-IDF Tools MCP | Software, QA | Initialize the stdio MCP server, inspect project status, and build ESP-IDF projects | Exercised from the engineering sandbox, including a temporary `hello_world` build. It is not exposed as a native Gateway MCP tool. No device flashing or HIL was validated. |
| `pytest-embedded` | Software, QA | Run embedded-oriented pytest fixtures in host tests | Host-side tests were exercised in both roles without physical hardware. This does not establish firmware execution on a device. |
| Gitea engineering MCP | Systems, Project Management, Software, Mechanical, Electronics, QA | Scoped repository issue and pull-request workflows | MCP is enabled and migration use was validated. The effective tool list is role-specific; server-side repository permissions remain authoritative. |
| Capella / Python4Capella bridge | Systems | Open and process a selected systems model through staged project data | Implemented as a host bridge and exercised. Each Python execution requires operator approval. Staging is not a Python sandbox. |
| FreeCAD bridge | Mechanical | Create or modify CAD artifacts and export supported model files through a staged run | Implemented and exercised for a simple parametric model and STEP export. Each host Python execution requires operator approval. Staging is not a Python sandbox. |
| Deterministic log-query tool | Systems, Project Management, Software, Mechanical, Electronics, QA | Read-only file discovery, line ranges, deterministic searches and calculations with source traceability | Available through an explicit tool allowlist and constrained authorized roots. It does not require model inference for deterministic operations. |
| Local analysis worker | No direct engineering tool exposure | Optional delegated semantic text analysis using local inference | Worker profile is configured. Model-backed availability depends on the operator-managed local model service. Deterministic log queries remain independent of it. |

## Model routing note

Local model backends are present in the runtime configuration. Remote model routing is a deployment-level option that must be explicitly configured, authorized, and assessed for data processing and retention. This matrix does not claim a currently verified remote route or a particular data-residency outcome.

## Interpretation

“Exercised” means that the integration was invoked in the stated role or test environment. It does not imply complete feature coverage, availability in every session, customer acceptance, or physical-system validation. Approval-gated bridges are listed separately because they cross from the agent sandbox into host execution. A tool's presence in a proposal or documentation file is not evidence that it is enabled in the effective runtime.
