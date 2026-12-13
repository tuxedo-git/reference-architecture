# Security and Trust Boundaries

## Security objectives

The architecture aims to limit agent authority, keep project contexts separate, make sensitive actions visible to an operator, and preserve evidence for review. These are design goals implemented through runtime configuration and integration-specific controls. They are not a claim of formal security certification or immunity from prompt injection, software defects, or host compromise.

## Trust boundaries

```mermaid
flowchart LR
    subgraph Operator[Human-controlled boundary]
      H[Operator and approval surface]
      GW[Gateway policy]
    end
    subgraph Agent[Agent boundary]
      A[Role session]
      CTX[Task context and worktree]
    end
    subgraph Exec[Execution boundary]
      D[Docker sandbox]
      B[Approved host bridge]
    end
    subgraph External[External services]
      SCM[Version control]
      DOC[Documentation provider]
      HW[Physical hardware]
    end
    H --> GW --> A
    A --> CTX
    A --> D
    A --> B
    D --> SCM
    A --> DOC
    B --> H
    B --> CTX
    B -. explicitly out of baseline .-> HW
```

An integration can cross a boundary on behalf of an agent. Its authority must be assessed independently from the agent's workspace and from other tools.

## Controls observed in the implementation

- Role-specific workspaces, state, skills, and tool allowlists.
- Explicit agent-to-agent destination policies rather than unrestricted communication.
- Docker-backed execution with read-only roots and no elevated mode in engineering profiles; network and device access are constrained by profile.
- Independent project worktrees used to contain edits and build artifacts.
- Host-side Capella and FreeCAD Python bridges stage project data and require human approval per invocation. Staging limits file transfer; it is not itself a Python sandbox.
- Read-oriented log-query capabilities are constrained to authorized roots, reject paths that escape those roots through symbolic links, and preserve source-line provenance.
- Human review for technical decisions, publication, acceptance, and actions requiring elevated authority.

Controls must be verified in the effective runtime and fresh sessions. A policy proposal or workspace instruction alone does not enforce a sandbox boundary.

## Data handling

Before connecting a model or tool, classify the data it can receive, identify where prompts, files, and results are processed and retained, and document any external service involved. Do not place secrets, private project data, or customer identifiers in public architecture material. Use approved secret storage and avoid embedding credentials in repositories, agent instructions, or example configuration.

## Residual risks and operational responsibilities

The runtime, containers, host, model, dependencies, integrations, and operator interfaces all require patching and monitoring. Agent output can be incorrect. A host bridge can carry greater authority than a sandboxed tool. Version-control permissions can permit consequential changes. Teams should use least privilege, code review, backups, resource limits, and incident response appropriate to their risk profile.

## Not implemented as a guarantee

The reference does not provide a formal threat assessment for every customer environment, certified isolation, organization-wide identity federation, immutable audit storage, high availability, or hardware safety interlocks. These require environment-specific design and validation.
