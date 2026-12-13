# Architecture Overview

## System purpose

Tux-edo is an Agentic Systems Engineering Framework that organizes AI-assisted engineering around reusable roles, separated project contexts, approved tools, evidence, and human review. OpenClaw provides the agent runtime and session coordination. Engineering repositories and their native build, modeling, and verification systems remain the sources of project artifacts and truth.

## Logical architecture

```mermaid
flowchart TB
    H[Human engineering authority]
    G[Gateway, identity and policy]
    C[Coordinator]
    A[Systems, PM, Software, Mechanical, Electronics, QA]
    LW[Optional local analysis worker]
    LM[Local model backends]
    RM[Remote model endpoint\nonly when configured and approved]
    TI[Role-scoped tool integrations]
    ORG[Reusable organization context\nroles, methods, templates]
    P1[Project A context\nrequirements, repository, documentation]
    P2[Project B context\nrequirements, repository, documentation]
    EV[Project-specific evidence]

    H --> G --> C --> A
    A <--> LW
    G --> LM
    G -. optional route .-> RM
    A --> TI
    ORG -. guidance .-> A
    P1 --> A
    P2 --> A
    TI --> P1
    TI --> P2
    P1 --> EV
    P2 --> EV
    EV --> A
    A --> H
```

The figure is logical. It does not imply that all agents can access every project, model, tool, or other agent.

## Components

- **Gateway and runtime:** establishes agent sessions and applies identity, tool, delegation, and execution policies.
- **Reusable engineering organization:** role definitions, shared process guidance, and neutral templates that can be reused across projects.
- **Project context:** project-specific requirements, design records, repositories, documentation, test data, and evidence. It is selected and provisioned for an authorized task.
- **Specialist roles and coordinator:** divide bounded work, produce reviewable artifacts, and hand off results. Human authorities retain technical and release decisions.
- **Optional local analysis worker:** supports bounded semantic extraction or text tasks. Deterministic searches and calculations remain preferable when they answer the question. Worker availability depends on local inference operations.
- **Model routes:** local Ollama and llama.cpp backends are present in the current runtime configuration. Remote model endpoints can be considered per deployment, but no active remote route is claimed as part of the verified Tux-edo baseline. Every route has its own data and retention implications.
- **Engineering integrations:** include selected MCP servers and project-scoped host bridges for documentation, repositories, embedded builds, systems modeling, CAD, and log queries. See the [authorization and status matrix](tool-integrations.md).
- **Evidence:** associates observed results with the project and activity that produced them, preserving a distinction between integration checks, project verification, and physical validation.

## Multi-project separation

Shared engineering organization material is not project data. A project session receives only the context and resources approved for that task. Repositories, requirements, models, logs, and evidence remain project-specific. Project worktrees help organize concurrent changes, but they are not security boundaries. Isolation is provided by effective runtime, filesystem, container, repository, and integration controls.

## Implemented baseline

The current implementation includes role-specific OpenClaw agents, Docker-backed engineering sessions, controlled delegation, project worktree workflows, local model backends, and selected tool integrations. Software and QA have exercised ESP-IDF Tools MCP over stdio and host-side `pytest-embedded`. Documentation and Gitea integrations have been validated for configured roles. Systems has an approval-gated Capella/Python4Capella bridge; Mechanical has an approval-gated FreeCAD bridge. A deterministic, read-oriented log-query capability is available to configured engineering roles.

These facts describe the configured implementation snapshot. Tool visibility and model availability must be checked in the effective session. Host integration tests do not demonstrate physical-system behavior or project acceptance.

## Future extensions

RAG, GPU-accelerated inference, broader EDA and advanced MBSE workflows, engineering performance metrics, and expanded governance are roadmap items rather than baseline capabilities. See [ROADMAP.md](../ROADMAP.md).
