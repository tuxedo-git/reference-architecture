# Engineering Process

Tux-edo applies a human-directed lifecycle in which agents can assist with analysis and artifact preparation while accountable people retain authority. The process is tailored to project criticality and applicable engineering standards.

```mermaid
flowchart LR
    Need[Need and constraints] --> Req[Requirements and interfaces]
    Req --> Design[Architecture and discipline design]
    Design --> Impl[Implementation in project worktree]
    Impl --> Verify[Verification and evidence]
    Verify --> Review[Independent review and disposition]
    Review -->|Rework| Impl
    Review -->|Human acceptance| Release[Controlled release]
```

## Working stages

1. **Frame:** agree the objective, source material, scope, constraints, and acceptance criteria.
2. **Allocate:** assign a role owner and bounded specialist tasks where useful.
3. **Develop:** work in a project-specific context, preserve existing changes, and keep generated artifacts traceable.
4. **Verify:** run checks appropriate to the claim and record exact scope and limitations.
5. **Review:** inspect changes and evidence independently. Resolve findings or document their disposition.
6. **Accept and release:** an authorized human approves formal acceptance, external publication, or controlled release.

## Working agreements

Agents should distinguish facts, assumptions, recommendations, and observed results. They should not treat a successful tool call as proof that a requirement is met. Work in isolated branches or worktrees, avoid mixing project contexts, and do not publish or make external commitments without specific authorization.

## Implemented evidence

The implementation uses role handoffs, project worktrees, host build and test workflows, and separate QA guidance. Some integrations return explicit completion markers and stage outputs before importing them. Evidence strength varies by workflow and must be described accurately.

## Future process extensions

Organization-specific lifecycle gates, requirement traceability systems, formal safety reviews, and regulated quality records can be integrated as separate engagements. Their presence must not be assumed from the agent role model alone.
