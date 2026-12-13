# Agent Communication and Delegation

## Communication model

Agents exchange bounded task requests and results through the Gateway's session and delegation mechanisms. Each role has an explicit set of permissible destinations. A coordinator can help route work, but its presence does not grant authority to another agent or replace human approval.

```mermaid
sequenceDiagram
    actor Human
    participant Coord as Coordinator
    participant Sys as Systems role
    participant Spec as Specialist role
    participant Tool as Scoped tool
    Human->>Coord: Request and acceptance criteria
    Coord->>Sys: Bounded engineering task
    Sys->>Spec: Delegated task, context and limits
    Spec->>Tool: Authorized operation
    Tool-->>Spec: Result and evidence
    Spec-->>Sys: Findings, artifacts and limitations
    Sys-->>Coord: Reviewed handoff
    Coord-->>Human: Consolidated status
    Human->>Human: Decide, approve or request follow-up
```

The sequence is conceptual. The exact routing and tool visibility depend on deployment policy and the active session.

## Implemented policy characteristics

- Delegation destinations are explicitly allowlisted by role.
- Direct messages and task spawning are separate runtime capabilities and may have different policies.
- A narrow integration can allow specified roles to send a task to a local specialist without granting access to unrelated agents, session histories, or reverse communication.
- Results should identify the source, assumptions, requested operation, outcome, and unresolved items.
- Existing sessions may retain effective policy loaded at session creation. Validate permission changes using fresh sessions and the same delegation mechanism intended for operation.

## Handoff contents

A useful handoff includes the objective, authorized context, expected output, constraints, applicable repository or worktree, verification criteria, and deadline when relevant. The receiver should return concise findings with artifact locations and verification scope. Keep unrelated project history out of the delegated context.

## Human supervision

Humans retain ownership of requirements, architectural decisions, external commitments, project release, and acceptance. Approval-gated tools must remain connected to an operator surface capable of reviewing the request. Do not bypass an approval requirement by switching to a less supervised interface.

## Future work

Potential improvements include standardized machine-readable handoff envelopes, organization-specific audit integration, and measurable service-level objectives for delegation. They require separate implementation and customer acceptance.
