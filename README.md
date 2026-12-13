# Tux-edo Reference Architecture

**Release target:** v0.1.0

**Document status:** Public architecture baseline

**Implementation status:** A working engineering environment informs this reference. This repository describes its architecture and operating concepts; it is not a turnkey product distribution.

Tux-edo is a human-directed, multi-agent engineering environment. It combines role-scoped AI assistance with project workspaces, engineering tools, verification practices, and explicit approval boundaries. It is intended to support engineering teams and to provide a basis for implementation, integration, and support services.

The reference separates capabilities observed in the current implementation from proposed extensions. A capability marked implemented has been configured or exercised in the described environment. It does not imply certification, production suitability, hardware validation, or availability in every installation. Future capabilities require design, implementation, and acceptance in the target customer environment.

## Start here

- [Architecture overview](architecture/overview.md)
- [Infrastructure model](architecture/infrastructure.md)
- [Security and trust boundaries](architecture/security.md)
- [Agent communication](architecture/communication.md)
- [Conceptual implementation guide](implementation/deployment-guide.md)
- [Prerequisites](implementation/prerequisites.md)
- [Engineering process](methodology/engineering-process.md)
- [Verification and validation](methodology/verification-validation.md)
- [Configuration management](methodology/configuration-management.md)
- [Role descriptions](agents/README.md)
- [Roadmap](ROADMAP.md)
- [Representative case study](case-studies/willy/README.md)

## Intended audience and service opportunity

This reference is for engineering leaders, systems integrators, platform operators, and organizations evaluating AI-assisted engineering workflows. A delivery engagement can adapt the role model, connect approved tools and repositories, establish isolation and approval policies, and train operators. Ongoing support can cover upgrades, integration health, model and tool lifecycle, evidence quality, and incident handling. Scope, service levels, supported versions, and acceptance criteria must be agreed for each deployment.

## Design principles

1. Human authority remains responsible for requirements, technical decisions, release acceptance, and external commitments.
2. Agents receive only the tools, project context, and delegation destinations required by their roles.
3. Project work is isolated from other projects and from shared agent instructions.
4. Verification evidence states what was actually exercised and what was not.
5. Local or customer-controlled processing is preferred where data handling requires it; model routing is an explicit deployment decision.
6. Integrations are added incrementally and reviewed against the target environment.

## Scope and limitations

This is a reference architecture, not a product security certification or a complete installation manual. Deployment guides are conceptual. They intentionally omit complete runtime configuration, secrets, private prompts, proprietary skills, machine-specific paths, and environment-specific network details. The release target does not imply that all roadmap items are implemented.
