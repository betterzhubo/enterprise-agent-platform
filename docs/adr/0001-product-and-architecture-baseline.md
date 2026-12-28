# ADR 0001: Product and Architecture Baseline
> 中文版本：[简体中文](./0001-product-and-architecture-baseline.zh-CN.md)

- **Status:** Accepted as planning baseline
- **Date:** 2026-12-28

## Context
The project needs a user experience comparable to personal Agent tools while meeting enterprise requirements for business scope, data access, tool authorization, tenant isolation and private deployment.

A traditional administration-first Agent console would expose too much technical complexity to ordinary business users. A general-purpose unrestricted assistant would not meet enterprise governance requirements.

## Decisions
1. **Interaction model:** Unified assistant + business application list. The unified assistant is the default entry. Users may also open an explicitly assigned business application. The unified assistant routes only among applications and capabilities authorized for the current user.
2. **Business scope:** Strict restriction by default. Out-of-scope requests receive no substantive answer. Resource/action authorization is evaluated separately.
3. **Security enforcement:** Server-side Policy Engine and Tool Gateway are mandatory. Prompts and model-generated classifications are not security boundaries.
4. **Architecture:** Control Plane + Runtime Plane with explicit service contracts.
5. **Deployment:** One codebase supports shared SaaS multi-tenancy and independent enterprise deployments.
6. **Extensibility:** Core platform + Business Applications + versioned Business Plugins + Tools.
7. **Runtime strategy:** Evaluate and reuse an open-source Agent runtime before building a custom runtime.
8. **Primary backend language:** Python is the default language for platform services, Agent integration, plugin adapters and workflow services. FastAPI is the initial API framework candidate; PostgreSQL, Redis and a durable task queue are evaluated as supporting infrastructure.
9. **Agent foundation:** Dify is the first Runtime candidate and is integrated through a versioned adapter/API boundary. The platform—not Dify—owns customer tenancy, identity, application assignment, business policy, resource authorization, audit and commercial entitlements. Dify is not trusted as the platform authorization authority.
10. **Deployment and licensing:** Shared Dify Runtime and per-customer Dify Runtime topologies must be evaluated separately against the applicable Dify license. Obtain written clarification before commercial deployment; an external control plane does not by itself settle whether a shared Dify service is a multi-tenant environment.

## Consequences
Positive: familiar low-friction experience for business users; administrators retain control of business capabilities and data; plugins can evolve independently from the platform core; SaaS and private deployment share core semantics.

Costs and risks: unified routing must not become a policy bypass; scope classification requires evaluation and adversarial testing; policy checks must cover retrieval, tools, resources and outputs; multi-tenancy and offline deployment increase test/release complexity; open-source license and feature boundaries must be verified before selecting a base.

## Revisit when
- Source-level evaluation identifies a foundation that materially changes runtime boundaries.
- MVP testing shows users need a different default navigation model.
- Customer requirements demand a different isolation or deployment topology.