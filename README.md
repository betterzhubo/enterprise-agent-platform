# Enterprise Agent Platform

An enterprise-grade Agent platform with a personal-agent interaction experience and centrally governed business capabilities.

> **Project status:** Product and architecture planning. No production capabilities are claimed as implemented.

## Product direction

The platform combines the interaction patterns of personal AI tools (conversational workspace, session history, file input, task progress and results) with enterprise control over models, applications, plugins, tools, data access and business scope.

### Confirmed product decisions

- **User entry:** Unified AI assistant + business application list.
  - Users can start from a general assistant entry or open an explicitly assigned business application.
  - The unified entry is an orchestrator, not an unrestricted super-agent. It can route only to applications and capabilities authorized for the current user.
- **Business scope:** Strict restriction by default.
  - Requests outside the active application's declared business scope receive no substantive answer.
  - Requests that are in scope but exceed the user's data or action permissions are denied separately.
  - Ambiguous requests may be clarified before execution.
- **Deployment:** One codebase supports shared SaaS multi-tenancy and independent enterprise/private deployments.
- **Extensibility:** Core platform + business applications + business plugins + tools.
- **Governance:** Server-side policy enforcement is mandatory; prompts alone are not a security boundary.

## Core principles

1. Business users should not need to understand Agents, MCP, prompts, model providers or tool parameters.
2. Administrators govern model availability, application definitions, plugin/tool publication, policies and resource access.
3. Developers extend business capabilities through versioned plugins and tools rather than repeatedly changing the Agent core.
4. Every model-generated tool call is validated by the server before execution.
5. Tenant, user, application, session and resource boundaries are enforced independently.
6. Private deployments must be designed for offline installation and controlled upgrades.

## Architecture at a glance

- **Control Plane:** tenant, identity, model, plugin, tool, application, policy, release and audit management.
- **Runtime Plane:** interaction runtime, application router, Agent runtime, policy enforcement, model gateway, workflow engine, plugin runtime, tool gateway, memory/context and audit.
- **Policy Engine:** evaluates business scope, application access, tool execution, resource access and output constraints.

See:
- [Product requirements](docs/product/product-requirements.md)
- [User experience](docs/product/user-experience.md)
- [Business scope policy](docs/product/business-scope-policy.md)
- [Architecture overview](docs/architecture/overview.md)
- [Policy Engine](docs/architecture/policy-engine.md)
- [Multi-tenancy and deployment](docs/architecture/multi-tenancy.md)
- [Plugin system](docs/architecture/plugin-system.md)
- [ADR 0001: Product and architecture baseline](docs/adr/0001-product-and-architecture-baseline.md)
- [Roadmap](docs/roadmap.md)

## Initial technical direction (not yet final)

- Platform management services: Java 21 + Spring Boot.
- Agent runtime: evaluate and reuse a mature open-source runtime before considering custom implementation.
- Plugin implementations: Java or Python, isolated according to trust and resource requirements.
- Integration protocols: MCP, HTTP API and container adapters.
- Data: PostgreSQL, pgvector, Redis and object storage, subject to validation.
- Initial deployment: Docker Compose; Kubernetes may be added when operational needs justify it.

The open-source foundation has **not** been selected. Candidate projects must be reviewed at source and license level for tenant isolation, application publishing, policy enforcement, plugin runtime, SDK/extensibility and offline deployment.

## MVP focus

Validate the end-to-end path: unified interaction → authorized application routing → strict business-scope decision → model response/tool plan → server-side tool authorization → execution → output checks → audit.

The first business scenario should be a bounded document-processing workflow, such as contract review, to exercise file handling, retrieval, tools, scope restriction and report generation.

## License

No project license has been selected. The license decision is deferred until the dependency and commercial distribution model review is complete.
