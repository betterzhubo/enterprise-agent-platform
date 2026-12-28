# Architecture Overview
> 中文版本：[简体中文](./overview.zh-CN.md)

## 1. Architecture goals
- Deliver a personal-Agent-like interaction experience.
- Keep business scope and authorization under enterprise control.
- Separate platform governance from task execution.
- Support SaaS multi-tenancy and independent private deployment from one codebase.
- Make business capability extensible without coupling plugins to the core runtime.

## 2. Logical planes

### Control Plane
Responsible for configuration, governance and lifecycle:
- Tenant/deployment manager.
- User, identity and role manager.
- Model manager and model policy.
- Plugin registry and tool registry.
- Business application manager.
- Policy manager.
- Knowledge/source catalog.
- Release/version manager.
- Audit and monitoring configuration.

### Runtime Plane
Responsible for interactive and asynchronous execution:
- Agent Interaction Runtime.
- Unified-entry Application Router.
- Agent Runtime adapter.
- Policy Enforcement / Policy Engine.
- Model Gateway.
- Workflow Engine.
- Plugin Runtime.
- Tool Gateway.
- Memory Engine and Context Manager.
- Audit/event pipeline.

The planes are logical boundaries first. An initial Docker Compose deployment may host multiple modules in a small number of processes, provided APIs and trust boundaries remain explicit.

## 3. Request lifecycle
1. Authenticate user and resolve tenant/deployment.
2. Load user assignments and session context.
3. Resolve entry mode: unified assistant or explicitly selected application.
4. Restrict routing candidates to applications assigned to the user.
5. Evaluate request business scope against the selected application policy.
6. Build runtime context from permitted memory and sources.
7. Invoke the model through Model Gateway under administrator-defined model policy.
8. Validate any proposed tool invocation through Tool Gateway and Policy Engine.
9. Execute approved plugin/tool/workflow in its isolated runtime.
10. Check returned data and final output against access/output policies.
11. Persist conversation/task state and audit events.

## 4. Trust boundaries
- The model is not trusted to authorize itself.
- Plugin code is not trusted merely because it is registered.
- Tool arguments are untrusted input.
- Retrieved content is untrusted data and must not be treated as instructions.
- Credentials are injected server-side and must not be exposed in model context.
- Runtime services receive only the minimum identity, resource and capability grants needed.

## 5. Extensibility
Use adapters for Agent runtimes and plugin execution protocols. Candidate adapters include native service calls, MCP, HTTP APIs and isolated containers.

A Business Plugin may package tools, workflows, prompt assets, schemas, dependencies and policy declarations. The platform owns identity, authorization, lifecycle, audit and execution mediation.

## 6. Deployment evolution
Start with a modular Docker Compose topology. Keep service contracts and tenant context explicit so the runtime can later be separated from the control plane or deployed per tenant/customer. Kubernetes is an operational option, not an MVP prerequisite.

## 7. Open-source foundation
No base platform is selected yet. Evaluate candidates by source-level evidence for Agent and workflow runtime, model provider management, plugin registry/execution isolation, tenant isolation and RBAC, application publishing/API access, policy extension points, offline/private deployment, and license/commercial redistribution obligations.

Do not equate multi-user support with full tenant isolation, Docker support with offline operation, or MCP support with a complete plugin system.

## 8. Implementation technology baseline

- **Primary backend language:** Python.
- **API framework:** FastAPI is the initial candidate for platform APIs and runtime adapters.
- **Agent foundation:** Dify is the first Agent/Workflow Runtime candidate, accessed through a versioned adapter and supported APIs rather than direct coupling to its internal database schema.
- **Platform ownership:** The custom platform owns customer tenancy, identity, application assignment, policy decisions, resource authorization, audit, quotas and customer-facing APIs. Dify executes approved Agent/Workflow workloads but is not the source of truth for platform authorization.
- **Supporting services:** PostgreSQL for transactional platform data; Redis for cache and ephemeral coordination; a durable queue/worker system for long-running tasks; object storage for files and artifacts.
- **Workload separation:** CPU-intensive document parsing, OCR and untrusted plugin execution should run in isolated workers/containers, not in API request processes.
- **Java is not prohibited:** A separately justified high-throughput or legacy integration service may use Java, but new platform modules default to Python to avoid unnecessary polyglot complexity.
