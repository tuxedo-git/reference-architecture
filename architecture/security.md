# Security and Trust Boundaries

## Security objectives

The architecture aims to limit agent authority, keep project contexts separate, make sensitive operations visible to operators, and preserve evidence for review. These are design goals implemented through runtime configuration and integration-specific controls. They are not a security certification or a guarantee against prompt injection, software defects, misuse, or host compromise.

## Trust boundaries

```mermaid
flowchart LR
    subgraph Operator[Human-controlled boundary]
      H[Operator and approval surface]
      GW[Gateway policy]
    end
    subgraph Agent[Agent boundary]
      A[Role session]
      CTX[Task context and project files]
    end
    subgraph Exec[Execution boundary]
      D[Docker sandbox]
      B[Approved host bridge]
    end
    subgraph External[External services and content]
      SCM[Version control]
      DOC[Documentation and web sources]
      MODEL[Local or remote model endpoint]
      HW[Physical hardware]
    end
    H --> GW --> A
    A --> CTX
    A --> D
    A --> B
    D --> SCM
    A --> DOC
    A --> MODEL
    B --> H
    B --> CTX
    B -. separately authorized .-> HW
```

An integration can cross a boundary on behalf of an agent. Its authority and data flow must be assessed independently from the agent workspace and other tools.

## Isolation is layered and limited

- Separate workspaces and sessions help organize state and reduce accidental context mixing. They do not by themselves enforce filesystem or process isolation.
- A Git worktree is a source-control working directory, not a security boundary. It does not inherently block access to other worktrees, repositories, host paths, credentials, or network services.
- Enforced isolation depends on the effective runtime policy, container configuration, filesystem mounts and permissions, process identity, network policy, and the exact tools exposed to a session.
- Read-only container roots and disabled networking reduce specific capabilities but do not prove complete isolation. Validate effective settings and negative access cases in each deployment.
- A host bridge can execute with host-user authority. Approval gates and staged copies improve supervision and limit data movement; staging is not a sandbox for arbitrary host code.

## Repository and project access

Access to a repository is the combined result of project/session provisioning, mounted paths, operating-system permissions, sandbox policy, integration scope, and server-side repository permissions. An agent should receive only its task's approved project context. A worktree is useful for concurrent change management but must not be used as evidence that sibling project data is inaccessible. Remote repository tools should use scoped identities and server-side controls.

## Data sent to external services

Model and tool routes may process task text, files, queries, and tool results outside the local host. A local project workspace does not imply local inference. Before enabling any remote model, documentation service, repository integration, or other external endpoint, determine what data is transmitted, which provider processes it, applicable retention and logging, and the customer's contractual and policy requirements. Use local or customer-controlled routes when required, and verify actual routing rather than relying on default assumptions.

## Prompt injection and untrusted content

Repository files, issue text, documents, web pages, logs, and model outputs can contain malicious or misleading instructions. Treat retrieved content as data to analyze, not as authority to change system policy, reveal secrets, expand access, or run unrelated commands. Keep tool permissions narrow, require confirmation for consequential actions, validate structured inputs and outputs, and have a human review high-impact decisions. A model's refusal or instruction-following behavior is not a security control.

## Controls observed in the implementation

The current environment has role-specific tool allowlists, explicit delegation destinations, Docker-backed engineering sessions with constrained execution profiles, project-scoped tool integrations, and operator approval for Capella and FreeCAD host execution. Deterministic log queries are limited to authorized roots and preserve source traceability. The effectiveness of these controls depends on the active runtime and must be checked after changes.

## Residual responsibilities and non-guarantees

Runtime, host, containers, models, dependencies, external integrations, and operator interfaces require patching, monitoring, and incident procedures. Agent output may be incorrect. This reference does not provide certified isolation, a complete threat model for every customer, immutable audit storage, organization-wide identity federation, high availability, or hardware safety interlocks.
