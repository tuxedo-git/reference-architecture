<p align="center">
  <img src="assets/branding/banner.png" alt="Tux-edo Reference Architecture" width="100%">
</p>

# Tux-edo

## Agentic Systems Engineering Framework and Reference Architecture

**Reference release:** v0.1.0
**Document status:** Public architecture baseline

Tux-edo is an **Agentic Systems Engineering Framework** for organizing AI-assisted engineering work around specialist roles, project context, approved engineering tools, verification evidence, and human governance. This repository is its public **Reference Architecture**: a design basis for organizations planning implementation, integration, and long-term support services.

It describes a working implementation as well as patterns that can be adapted to a customer's engineering lifecycle. The architecture is modular: a reusable engineering organization can work across multiple projects while each project retains its own repositories, documentation, permissions, and engineering evidence.

## General architecture

```mermaid
flowchart TB
    Human[Human engineering authority]
    Gateway[Agent Gateway and policy]
    Coord[Coordinator]
    Roles[Specialist engineering roles]
    Worker[Optional local analysis worker]
    Models[Configured model routes\nlocal or remote by deployment]
    Tools[Approved engineering integrations]
    Org[Reusable engineering organization\nroles, shared methods, templates]
    Projects[Project contexts\nrequirements, repositories, documentation]
    Evidence[Build, analysis and verification evidence]

    Human --> Gateway
    Gateway --> Coord
    Coord --> Roles
    Roles <--> Worker
    Gateway --> Models
    Roles --> Tools
    Org -. guides .-> Roles
    Projects --> Roles
    Tools --> Projects
    Projects --> Evidence
    Evidence --> Roles
    Roles --> Human
```

The diagram shows logical responsibilities rather than a prescribed network or deployment topology. Access is mediated by the effective runtime and integration policies.

## Core capabilities

- **Role-based engineering assistance:** systems engineering, project management, software, mechanical, electronics, QA, and coordination responsibilities.
- **Multi-project organization:** reusable role guidance and methods are separated from project-specific repositories, requirements, records, and artifacts.
- **Controlled collaboration:** explicit delegation destinations, bounded handoffs, and human ownership of technical decisions and acceptance.
- **Engineering tool integration:** selected repository, documentation, embedded development, systems modeling, CAD, and deterministic log-query capabilities.
- **Model routing:** local model backends are configured in the current environment. Remote model routes are a deployment choice and must be reviewed for data handling and availability.
- **Verification support:** isolated builds and host tests, evidence capture, and independent QA review with stated test scope.

Capabilities and role access vary by deployment. See the [tool integration matrix](architecture/tool-integrations.md) for the implementation snapshot and authorization scope.

## Professional services

Services can be scoped around an organization's projects, risk profile, and operational environment:

- **Architecture and readiness assessment:** map engineering workflows, data boundaries, roles, toolchains, and acceptance criteria.
- **Implementation and enablement:** configure the runtime, role model, project context patterns, isolation controls, and operator practices.
- **Integration services:** connect approved repositories, model endpoints, and engineering tools; validate role-specific access and failure behavior.
- **Verification and governance:** establish evidence practices, review gates, access reviews, and change control appropriate to the customer.
- **Training and adoption:** prepare operators and engineering teams to delegate bounded tasks and review results.
- **Ongoing support:** plan upgrades, maintain integrations and execution images, review operational health, and assist with incidents under an agreed service scope.

Service levels, supported versions, deliverables, and responsibilities require agreement for each engagement.

## Documentation map

- [Architecture overview](architecture/overview.md)
- [Project organization and management](architecture/project-management.md)
- [Tool integrations and authorization matrix](architecture/tool-integrations.md)
- [Infrastructure model](architecture/infrastructure.md)
- [Security and trust boundaries](architecture/security.md)
- [Agent communication](architecture/communication.md)
- [Conceptual implementation guide](implementation/deployment-guide.md)
- [Prerequisites](implementation/prerequisites.md)
- [Engineering process](methodology/engineering-process.md)
- [Verification and validation](methodology/verification-validation.md)
- [Configuration management](methodology/configuration-management.md)
- [Agent roles](agents/README.md)
- [Roadmap](ROADMAP.md)
- [Embedded engineering case study](case-studies/willy/README.md)

## Limitations

This reference is not a turnkey product distribution, complete deployment automation, security certification, or guarantee of performance in a customer environment. Implementation guidance is conceptual and omits full runtime configuration, credentials, private prompts, proprietary skills, machine-specific paths, and sensitive infrastructure details.

The implementation snapshot has selected, role-scoped integrations. Its ESP-IDF and pytest-embedded checks were host-side; they do not establish hardware-in-the-loop behavior. Capella and FreeCAD bridges execute host-side automation only with operator approval. Local model availability depends on the serving process and host capacity. No current remote model route is asserted by this reference. Roadmap items require separate implementation and acceptance.

## License

The Tux-edo Reference Architecture documentation is licensed
under CC BY 4.0.

## Contact

For technical questions, feedback, collaboration opportunities,
implementation services, consulting and business inquiries,
please use [GitHub Discussions](https://github.com/tuxedo-git/reference-architecture/discussions).

Please do not share confidential or sensitive information
in public discussions.

See [LICENSE](LICENSE) and [LICENSING.md](LICENSING.md)
for details.
