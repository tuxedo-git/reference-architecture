# Project Organization and Management

## Reusable organization, distinct projects

Tux-edo separates a reusable engineering organization from the projects that organization supports. Shared material can define professional roles, collaboration methods, templates, and general operating principles. It should not contain project requirements, customer designs, private records, project memories, or credentials.

```mermaid
flowchart LR
    Org[Reusable engineering organization\nroles, methods, templates]
    Policy[Runtime access policy]
    ProjectA[Project A\nrequirements, repository, records]
    ProjectB[Project B\nrequirements, repository, records]
    SessionA[Authorized Project A session]
    SessionB[Authorized Project B session]
    Org --> SessionA
    Org --> SessionB
    Policy --> SessionA
    Policy --> SessionB
    ProjectA --> SessionA
    ProjectB --> SessionB
```

Reuse means applying the same organization and methods in separately authorized contexts. It does not mean sharing project data across sessions.

## Project context

A project context normally identifies the authorized repository or repositories, requirements and interface records, applicable standards, design models, dependency information, test assets, and expected evidence. Context should be task-scoped and include only the information needed to perform the work. Project selection and access provisioning are administrative decisions, not assumptions an agent should make from a directory name.

## Repository responsibilities

Each project owner identifies its authoritative repositories, branch and review practices, artifact ownership, and allowed external operations. Agents may work in managed project sessions and Git worktrees to organize changes. A Git worktree separates working files and branches for collaboration; it does not prevent access to sibling repositories, host files, shared credentials, or other data by itself. Those boundaries must come from runtime and operating-system controls, sandbox mounts, repository permissions, and scoped integrations.

Remote repository operations should use an approved integration with server-side permissions and an auditable identity. Tool allowlists alone do not replace repository-side authorization. Protected-branch merges, releases, and other consequential actions follow the project's human approval process.

## Documentation and records

Keep organization-level guidance generic and reusable. Keep project records with the project, including:

- requirements, interfaces, assumptions, and decision records;
- architecture and discipline-specific design documentation;
- plans, risks, changes, and review dispositions;
- verification procedures, results, raw evidence, and limitations;
- dependency and configuration baselines relevant to the project.

Use links or references between records where practical rather than copying sensitive project content into shared agent instructions. Apply project retention and access rules to logs, model inputs, and generated artifacts.

## Separation of access

For each role and tool, define which projects and operations are allowed. Provision context per session and verify the effective access in that session. A role's membership in the engineering organization does not grant blanket access to all repositories. Shared methods and templates can be broadly reusable while project data remains restricted to its authorized project team.

## Implemented patterns and future work

The current environment keeps reusable agent source material separate from project repositories and uses project-associated sessions and worktrees. Runtime policies and scoped tool integrations further control access. A customer-facing project registry, automated project onboarding, centralized traceability across projects, and portfolio-level reporting are future extensions unless separately implemented.
