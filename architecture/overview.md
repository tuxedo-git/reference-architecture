# Architecture Overview

## System purpose

Tux-edo organizes AI-assisted engineering around specialist roles, controlled project context, tool integrations, and human review. OpenClaw provides the agent runtime and session coordination. Engineering repositories and their own build and verification systems remain the source of project truth.

## Logical view

```mermaid
flowchart TB
    H[Human engineering authority]
    G[Agent gateway and session runtime]
    C[Coordinator]
    S[Systems engineering]
    P[Project management]
    W[Software engineering]
    M[Mechanical engineering]
    E[Electronics engineering]
    Q[Independent QA]
    T[Approved tool integrations]
    R[Project repository and worktree]
    X[Build, analysis and verification evidence]

    H --> G
    G --> C
    C --> S
    C --> P
    C --> W
    C --> M
    C --> E
    C --> Q
    S <--> W
    S <--> M
    S <--> E
    W --> T
    M --> T
    E --> T
    Q --> T
    T --> R
    R --> X
    X --> Q
    Q --> H
```

The diagram is a logical model. It does not prescribe a network topology or imply that every role has the same tool access. Delegation is explicitly scoped by deployment policy. QA can provide independent findings, while acceptance remains a human responsibility.

## Main building blocks

- **Gateway and runtime:** authenticates sessions, applies runtime policies, and routes agent work.
- **Role agents:** maintain separate workspaces, state, instructions, and tool allowlists for systems, project management, software, mechanical, electronics, and QA responsibilities.
- **Coordinator:** helps route work and assemble handoffs. It does not approve engineering decisions.
- **Project context:** is selected for a task and commonly exposed through a session-owned Git worktree.
- **Tool adapters:** connect agents to scoped engineering capabilities, such as repository operations, documentation lookup, embedded builds, or CAD/model automation.
- **Evidence:** records the request, environment, method, observed result, and limitations so reviewers can distinguish analysis from verification.
- **Human operator:** configures the environment, approves sensitive operations, and retains authority over decisions and release actions.

## Implemented baseline

The current implementation uses OpenClaw, role-specific agents, Docker-backed engineering sandboxes, project worktrees, controlled delegation, and selected engineering bridges. Software and QA have exercised an ESP-IDF 6.0 tool environment and host-side `pytest-embedded` checks. Systems and other authorized roles have used documentation and repository integrations. Capella and FreeCAD have dedicated project-scoped bridges that require operator approval for host-side Python execution.

These statements describe a particular implementation snapshot. Tool availability varies by role and session. A successful host test does not demonstrate hardware-in-the-loop operation or product acceptance.

## Future directions

Potential extensions include broader validated tool coverage, repeatable deployment profiles, customer-specific identity and audit integrations, hardware-in-the-loop workflows, and supported service packages. These are future work until implemented and accepted in a target environment.
