# Enterprise Agent Platform

An enterprise-grade Agent platform with a personal-agent interaction experience and centrally governed business capabilities.

> **Project status:** Product and architecture planning. No production capabilities are claimed as implemented.

## Product direction

The platform combines personal AI interaction patterns (conversational workspace, session history, file input, task progress, and results) with enterprise governance over models, applications, plugins, tools, data access, and business scope.

### Confirmed product decisions

- **User entry: Unified Assistant + Business Application List.** Users can start from the unified assistant or open an administrator-assigned business application. The unified assistant routes only among applications and capabilities authorized for the current user; it is not an unrestricted super-agent.
- **Business scope: Strict restriction by default.** Out-of-scope requests receive no substantive answer. In-scope requests that exceed data or action permissions are denied separately. Ambiguous requests may be clarified first.
- **Deployment:** One codebase supports shared SaaS multi-tenancy and independent enterprise/private deployments.
- **Extensibility:** Core platform + business applications + business plugins + tools.
- **Governance:** Server-side policy enforcement is mandatory; prompts are not a security boundary.

## Core principles

1. Business users should not need to understand Agents, MCP, prompts, model providers, or tool parameters.
2. Administrators govern models, applications, plugin/tool publication, policies, and resource access.
3. Developers extend business capabilities through versioned plugins and tools.
4. Every model-generated tool call is validated server-side.
5. Tenant, user, application, session, and resource boundaries are enforced independently.
6. Private deployments must support offline installation and controlled upgrades.

## Architecture at a glance

- **Control Plane:** tenant, identity, model, plugin, tool, application, policy, release, and audit management.
- **Runtime Plane:** interaction runtime, application routing, Agent runtime, policy enforcement, model gateway, workflow engine, plugin runtime, tool gateway, memory/context, and audit.
- **Policy Engine:** evaluates business scope, application access, tool execution, resource access, and output constraints.

## Initial technical direction (not final)

- Platform management services: Java 21 + Spring Boot.
- Agent runtime: evaluate and reuse a mature open-source runtime first.
- Plugins: Java or Python according to trust and resource requirements, with isolation.
- Integration protocols: MCP, HTTP API, and container adapters.
- Data: PostgreSQL, pgvector, Redis, and object storage, subject to validation.
- Initial deployment: Docker Compose; consider Kubernetes only when operational needs justify it.

The open-source foundation has **not** been selected. Candidates must be reviewed at source and license level for tenant isolation, application publishing, policy enforcement, plugin runtime, extension APIs, and offline deployment.

## MVP focus

Validate the end-to-end path: unified interaction → authorized application routing → strict business-scope decision → model response/tool plan → server-side tool authorization → execution → output checks → audit.

The first business scenario should be a bounded document-processing workflow, such as contract review, to exercise file handling, retrieval, tools, scope restriction, and report generation.

## Documentation

Product, architecture, and research documents use paired Chinese and English files:
- Chinese: `*.zh-CN.md`
- English: `*.en.md`

| Topic | 中文 | English |
|---|---|---|
| Product requirements | [中文](docs/product/product-requirements.zh-CN.md) | [English](docs/product/product-requirements.md) |
| User experience | [中文](docs/product/user-experience.zh-CN.md) | [English](docs/product/user-experience.md) |
| Business scope policy | [中文](docs/product/business-scope-policy.zh-CN.md) | [English](docs/product/business-scope-policy.md) |
| Architecture overview | [中文](docs/architecture/overview.zh-CN.md) | [English](docs/architecture/overview.md) |
| Policy Engine | [中文](docs/architecture/policy-engine.zh-CN.md) | [English](docs/architecture/policy-engine.md) |
| Multi-tenancy and deployment | [中文](docs/architecture/multi-tenancy.zh-CN.md) | [English](docs/architecture/multi-tenancy.md) |
| ADR 0001 | [中文](docs/adr/0001-product-and-architecture-baseline.zh-CN.md) | [English](docs/adr/0001-product-and-architecture-baseline.md) |
| Roadmap | [中文](docs/roadmap.zh-CN.md) | [English](docs/roadmap.md) |
| Open-source foundation evaluation | [中文评估](docs/research/open-source-foundation-evaluation.zh-CN.md) | [Evaluation](docs/research/open-source-foundation-evaluation.en.md) |

The existing early planning documents will be progressively migrated to this convention. All new documents must be committed in both languages.

## License

No project license has been selected. The decision is deferred until dependency licensing and commercial distribution models have been reviewed.

## Implementation baseline

- **Primary backend language: Python**, with FastAPI as the initial API framework candidate.
- **Agent foundation: Dify**, integrated behind a versioned Runtime Adapter.
- **Platform-owned responsibilities:** customer tenancy, identity, application assignment, authorization/policy, resource access, audit, quotas and customer APIs.
- Dify is an execution foundation, not the platform's authorization authority. Shared versus per-customer Dify deployment must be checked against Dify's current license before commercial rollout.
- Java may be introduced for a separately justified service, but is not the default for new modules.


## Runtime Foundation Validation

- [Dify Runtime Technical Validation Record](./docs/research/dify-runtime-poc.en.md)
- [简体中文版本](./docs/research/dify-runtime-poc.zh-CN.md)
