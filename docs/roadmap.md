# Roadmap
> 中文版本：[简体中文](./roadmap.zh-CN.md)

This roadmap is a planning sequence, not a claim that listed capabilities already exist.

## Phase 0 — Foundation research and decisions
- [ ] Source-level review of Coze Studio, Dify, FastGPT and other relevant candidates.
- [ ] Verify licenses, commercial redistribution constraints and edition boundaries.
- [ ] Evaluate Agent runtime, model management, plugin execution, workflows and application publishing.
- [ ] Verify multi-tenant isolation and RBAC rather than assuming multi-user equals multi-tenant.
- [ ] Verify private/offline deployment and extension APIs.
- [ ] Select one primary foundation or document why a custom runtime is justified.
- [ ] Finalize ADRs and MVP boundaries.

## Phase 1 — MVP interaction and governance
- [ ] Unified assistant workspace and application list.
- [ ] Authentication and user/application assignment.
- [ ] Conversation and asynchronous task model.
- [ ] Application Manager and versioned application configuration.
- [ ] Strict business-scope policy.
- [ ] Policy Engine decision contract.
- [ ] Tool Gateway with server-side authorization.
- [ ] Model Gateway integration.
- [ ] Basic plugin adapter and one bounded business workflow.
- [ ] Audit events and safe refusal UX.
- [ ] SaaS tenant-isolation tests.

## Phase 2 — Business capability platform
- [ ] Plugin registry, manifest validation and lifecycle.
- [ ] MCP, HTTP and container adapters as justified.
- [ ] Workflow orchestration and approval steps.
- [ ] Knowledge retrieval and resource-level authorization.
- [ ] Memory layers with tenant/user/application/session isolation.
- [ ] Plugin version pinning, rollout and rollback.

## Phase 3 — Enterprise delivery
- [ ] Independent private deployment.
- [ ] Offline installation and image/dependency import.
- [ ] Signed plugin and release packages.
- [ ] Offline license verification.
- [ ] Network egress controls.
- [ ] Upgrade, migration and rollback tooling.
- [ ] Operational monitoring and customer support diagnostics.

## MVP validation scenario
Start with a bounded document workflow such as contract review. Validate file ingestion and parsing; business-scope classification and strict refusal; knowledge retrieval within user-authorized resources; plugin/tool execution with server-side authorization; report generation and artifact access controls; auditability and task progress UX.

## Exit criteria for Phase 0
Do not begin large-scale core implementation until the primary foundation, license constraints, extension points, tenant model and private deployment strategy have been reviewed and recorded.