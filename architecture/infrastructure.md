# Infrastructure Architecture

## Deployment concept

A Tux-edo installation combines an agent runtime, isolated execution environments, project version control, model endpoints, and approved engineering tools. These components may share a host in a small installation or be separated according to customer availability, data residency, and operational requirements.

```mermaid
flowchart LR
    U[Operator workstation]
    GW[Agent gateway]
    AG[Role-specific sessions]
    SB[Isolated engineering sandbox]
    MW[Model endpoint]
    SCM[Version control service]
    INT[Approved tool integrations]
    ART[Project worktree and evidence]

    U --> GW
    GW --> AG
    AG --> MW
    AG --> SB
    AG --> INT
    SB --> ART
    INT --> ART
    ART <--> SCM
```

This is a logical diagram. Network placement, authentication mechanisms, persistence, backups, and availability targets are deployment-specific and are intentionally not encoded here.

## Implemented baseline

- The Gateway is managed as a user service in the current Linux deployment.
- Agent executions use Docker sandboxes. Engineering sessions have been exercised with read-only container roots, no elevated mode, no devices, and constrained or disabled container networking, according to the task profile.
- Project work is provided through isolated Git worktrees rather than by assuming every agent workspace contains every repository.
- Model serving has been configured for local inference in the implementation. Model availability and resource capacity are host-dependent and are not guaranteed by this reference.
- Tool integrations include selected documentation and repository access, an ESP-IDF build/MCP environment for Software and QA, and approval-gated Capella and FreeCAD host bridges.

The exact image tags, mounts, network rules, paths, service parameters, and credentials are deployment configuration and are not published in this document.

## Conceptual deployment sequence

1. Define project data boundaries, roles, identity requirements, and human approval points.
2. Select an OpenClaw-supported runtime and a host or infrastructure platform that meets operational and data-handling needs.
3. Establish separate agent workspaces and session execution policies. Treat a workspace as context organization, not as a security sandbox.
4. Provide project repositories through controlled worktrees and scoped version control access.
5. Add one tool integration at a time. Verify its effective permissions from a fresh session for each intended role.
6. Select model endpoints based on privacy, capacity, cost, and availability requirements. Verify the actual route and fallback behavior.
7. Exercise representative workflows, capture evidence, document limitations, and establish upgrade and recovery procedures.

This sequence is a planning aid, not an automated or complete deployment procedure.

## Operations and support considerations

A service engagement should define ownership for Gateway upgrades, sandbox image maintenance, model lifecycle, credential rotation, integration testing, backup and recovery, resource monitoring, and incident response. Capacity planning should include concurrent sessions, model memory, build workloads, storage retention, and any hardware access explicitly approved for a workflow.
