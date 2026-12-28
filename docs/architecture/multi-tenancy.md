# Multi-Tenancy and Deployment
> 中文版本：[简体中文](./multi-tenancy.zh-CN.md)

## 1. One codebase, two deployment modes
The platform must support shared SaaS with multiple customer tenants and independent enterprise deployments, including private cloud and isolated intranet.

Do not fork the product into separate SaaS and private-edition codebases. Deployment mode changes isolation and operations, not core business semantics.

## 2. SaaS tenant isolation
Tenant context must be derived from authenticated server-side identity, not trusted from arbitrary client-supplied headers or request fields.

Enforce tenant scoping across users/groups/roles; applications and versions; model/provider configuration and credentials; plugin installations and tool grants; conversations, tasks and memory; knowledge bases, documents and vector records; files and artifacts; audit events; quotas and operational metadata.

Use defense in depth: application-level authorization, database constraints/row-level controls where appropriate, object storage namespaces and tenant-aware cache keys. Never rely solely on UI filtering.

## 3. Independent deployment
Each customer deployment should own its configuration and secrets, identity integration, model endpoints and credentials, plugin/tool installations, applications and policies, knowledge/memory/conversation stores, audit records and generated artifacts.

A fully isolated deployment must be able to operate the core workflow without public network access.

## 4. Offline lifecycle
Plan for offline installation bundles and image import; dependency and plugin package import; signature verification for release and plugin artifacts; offline license/entitlement verification; controlled network egress; versioned configuration migration; upgrade and rollback procedures; SBOM and vulnerability review.

## 5. Runtime topology evolution
Initial deployment may use Docker Compose with clear logical modules and trust boundaries. Later, separate control-plane services from customer runtime planes or deploy runtime per tenant/customer when scale, isolation or data residency requires it.

## 6. Isolation verification
Acceptance tests must attempt cross-tenant access to conversation/task IDs, file/object identifiers, knowledge/vector search, memory keys, plugin/tool configuration, model credentials/provider settings, audit records and generated artifacts.

All such attempts must be denied without leaking protected resource existence.