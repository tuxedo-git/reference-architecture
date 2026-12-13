# Agent Roles

Roles are responsibility boundaries, not independent authorities. Each deployment should configure a separate workspace and an explicit tool and delegation policy for every agent. These descriptions summarize responsibilities without publishing internal prompts, private instructions, or proprietary skills.

| Role | Primary contribution | Authority boundary |
|---|---|---|
| Coordinator | Route work and consolidate status | Does not make or approve technical decisions |
| Systems engineering | Requirements, interfaces, architecture, and cross-discipline coherence | Does not replace the accountable systems authority |
| Project management | Planning, dependencies, risks, and delivery coordination | Does not approve technical baselines |
| Software engineering | Software design, implementation, builds, and developer tests | Does not self-accept formal verification results |
| Mechanical engineering | Mechanical design and CAD analysis | Host CAD automation remains approval-gated where configured |
| Electronics engineering | Electronics design and analysis | Physical safety and release decisions remain human-controlled |
| Quality assurance | Independent verification planning and review | Recommends disposition; does not formally accept on behalf of the owner |
| Local analysis worker | Optional bounded text analysis or extraction | Provides findings only; does not own engineering decisions |

## Shared expectations

Agents should state scope and assumptions, preserve project separation, produce reviewable outputs, cite evidence, and report limitations. Access to a tool, repository, model, or other agent is granted by explicit policy and can differ between deployments.

## Current implementation status

The six engineering roles and coordinator are represented in the current Tux-edo environment. A local analysis-worker profile and delegated workflows also exist in the architecture. Availability of local inference is an operational setting and may be suspended or hardware-dependent; deterministic data-processing tools can operate independently of model inference.

## Future roles

Additional disciplines or customer-specific roles can be added after defining ownership, required context, tool scope, delegation policy, and verification responsibilities. Creating a role does not itself grant access to project data or tools.
