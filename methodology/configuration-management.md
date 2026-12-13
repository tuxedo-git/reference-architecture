# Configuration Management

Configuration management keeps agent definitions, tool integrations, project sources, execution environments, and evidence identifiable and reviewable. They are related but distinct configuration items and should not be collapsed into one undifferentiated runtime file.

## Configuration domains

| Domain | Examples | Management approach |
|---|---|---|
| Agent behavior | Role scope, skills, delegation policy | Version reviewed, non-secret source material; deploy through controlled changes |
| Runtime and access | Gateway settings, tool allowlists, approvals | Protect as operational configuration; validate effective policy after changes |
| Execution images | Base image, toolchains, dependencies | Version images, record component versions, test before promotion |
| Project artifacts | Source, models, requirements, test data | Use project repository and review workflow |
| Evidence | Logs, test results, verification records | Identify source revision and environment; apply retention and access rules |
| Credentials | Provider or repository access | Store in managed secret facilities, never in public source or prompts |

## Implemented practices

The implementation keeps agent source material in a dedicated repository, uses project Git worktrees, and maintains versioned engineering images and integration packages. OpenClaw runtime configuration and credentials are separate from public role documentation. Some bridge changes include local regression tests and upgrade checks.

## Change workflow

1. Identify the configuration item, owner, reason, and impact.
2. Review compatibility, security scope, and rollback approach.
3. Apply the smallest change in a controlled environment.
4. Validate the effective runtime and fresh sessions, not only source files.
5. Record results and promote only after human review.
6. Recheck integrations after runtime, image, model, or provider updates.

## Release and recovery

Maintain a supported compatibility matrix for OpenClaw, container images, toolchains, MCP servers, and model endpoints. Backups should be protected and restoration should be rehearsed. A rollback must restore only the affected configuration item when possible, preserving unrelated changes.
