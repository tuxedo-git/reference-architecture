# Implementation Prerequisites

A delivery team should establish these inputs before integrating Tux-edo. Exact versions and sizing should be selected and verified against the target OpenClaw release and customer environment.

## Platform and operations

- Supported Linux host or an approved equivalent for the Gateway and engineering workloads.
- OpenClaw runtime, service lifecycle ownership, persistent storage, backup, monitoring, and upgrade plan.
- Container runtime and a reviewed method for building and maintaining per-role execution images.
- Capacity estimates for concurrent agent sessions, local inference if used, engineering builds, and artifact retention.
- Operator access for approvals and recovery.

## Engineering context

- Git repositories and a clear policy for worktrees, branch ownership, review, and publication.
- Project-specific requirements, toolchains, dependency sources, and acceptance criteria.
- For embedded work, target MCU, supported ESP-IDF release, compiler/toolchain, and a decision on whether tests are host-only, simulated, or hardware-based.
- For CAD and systems modeling, supported application versions, representative projects, and safe staging/backup procedures.

## Models and data

- Approved model provider or local inference service, including data classification, retention, capacity, cost, and availability expectations.
- Authentication and secret-management approach that keeps credentials outside versioned files and agent prompts.
- Data retention rules for workspaces, sessions, tool outputs, and test evidence.

## Integration governance

- Named owner for each MCP server, plugin, bridge, and external service.
- Per-role tool requirements and a least-privilege allowlist.
- Human approval requirements for host execution, external writes, hardware access, publication, and other consequential actions.
- A test plan that exercises the integration from a real, role-appropriate session.

## Implemented reference coverage

The source environment has exercised OpenClaw agents, Docker-based engineering sessions, Git worktrees, local model serving, selected MCP integrations, an ESP-IDF 6.0 Software/QA environment, and host bridges for Capella and FreeCAD. Hardware-in-the-loop operation, a native ESP-IDF Gateway bridge, and every customer identity or audit integration are not established by this coverage.
