# Dify Runtime Technical Validation Record

- **Stage:** Phase 0 / Agent Runtime foundation validation
- **Review date:** 2026-12-28
- **Target:** Dify 1.21.1
- **Source baseline:** `langgenius/dify@08a0c35ed107b59bcab589e9bef4e2e77f081825`
- **Status:** First-pass source and official-document review complete; local deployment, end-to-end API tests, cross-tenant security tests, and offline drills remain outstanding
- **Conclusion:** Retain Dify as the first candidate. Do not approve shared-SaaS production use yet. Dify is not the identity or authorization authority, and plugins must not bypass the platform Tool Gateway.

## 1. Scope and Goals

Validate Dify as a replaceable Agent/Workflow runtime, not as the complete enterprise platform.

This stage covers:
1. App APIs, Chatflow/Workflow invocation, streaming, files, and run-state interfaces.
2. Whether the platform-owned Tool Gateway can be the exclusive entry point for protected tool calls.
3. Workspace/Tenant boundaries across apps, conversations, files, knowledge bases, plugins, and logs.
4. Docker Compose self-hosting and fully offline installation, plugin installation, and upgrades.
5. License restrictions for shared SaaS, platform-hosted dedicated instances, and customer-operated private deployments.

This stage does not implement the platform database, identity system, business APIs, production Tool Gateway, or Agent product features.

## 2. Pinned Version and Evidence Scope

| Item | Finding |
|---|---|
| Dify deployment image | `langgenius/dify-api:1.21.1` (all other service image tags must also be recorded) |
| Dify source commit | `08a0c35ed107b59bcab589e9bef4e2e77f081825` |
| Main backend | Python |
| Plugin daemon | Separate Go service |
| Deployment entry | `docker/docker-compose.yaml` |
| License | Modified Apache 2.0 with additional multi-tenancy and branding conditions |

Source review is pinned to this commit. Every upgrade requires a fresh review of the LICENSE, image inventory, API behavior, and plugin runtime.

## 3. API Integration Review

### 3.1 Confirmed API Contract

- Published Dify apps expose a Service API; self-hosted deployments use the instance's API base URL.
- App API keys must remain on the platform server and must never be exposed to browsers or end-user clients.
- An app API key is scoped to an app. The request's `user` field distinguishes Dify End Users.
- A self-hosted Workspace Access Token can cover multiple apps/knowledge bases, but its permissions may include app management, integration credentials, and plugin configuration. It must not be the default credential for ordinary user runtime calls.
- The Workflow API supports blocking and streaming response modes. SSE lifecycle, timeouts, errors, stop, and resume semantics must be tested.
- Chat/Chatflow also requires tests for multi-turn conversation IDs, message history, file upload/download, and End User mapping.

### 3.2 Platform-Side Constraints

1. Browsers call only the platform API; Dify API keys are never exposed to users.
2. The platform validates identity, tenant, app assignment, and conversation ownership before invoking Dify.
3. The `user` field is not a trusted authorization assertion. The platform must map it to a stable server-generated Dify End User identifier and prevent clients from choosing another user's identifier.
4. A Dify API key grants app invocation capability; it does not grant the current user access to business data or tools.
5. The platform stores Dify App ID, Workspace ID, secret references, and version mappings; secrets are managed by a server-side Secret Store.
6. Dify API errors, rate limits, timeouts, disconnects, and duplicate submissions must map to stable platform errors and an explicit idempotency policy.

### 3.3 Required API POC

- [ ] Publish one Chatflow and one Workflow test app.
- [ ] Call app info, parameters, and Chatflow/Workflow execution endpoints from the server.
- [ ] Test blocking and streaming responses, including SSE termination, errors, and disconnects.
- [ ] Test multi-turn conversations for one End User and isolation across different End Users.
- [ ] Test file upload, file references, output downloads, and expiration behavior.
- [ ] Test long-running task state, stop, timeout, retry, and duplicate requests.
- [ ] Verify an app API key cannot access an unauthorized app; document Workspace Token scope separately.
- [ ] Define a Python `DifyRuntimeAdapter` contract; do not implement the production platform backend in this stage.

## 4. Tool Gateway and Authorization Boundary

### 4.1 Source and Documentation Findings

Dify supports Tool Plugins, OpenAPI/Swagger Tools, Workflow Tools, and MCP. Plugin Daemon manages plugin lifecycle and invocation forwarding:
- Local Runtime: Daemon starts a plugin subprocess and communicates over STDIN/STDOUT.
- Debug Runtime: the plugin connects to the debugging service over a full-duplex TCP connection.
- Serverless Runtime: Daemon invokes an external serverless service over HTTP.

These modes describe execution mechanisms; they do not prove sufficient OS-level isolation. A Local Runtime subprocess is not a container security boundary.

### 4.2 Recommended POC Topology

```text
Enterprise Platform API
        |
Platform Identity + Tenant / Application Context
        |
Dify Runtime Adapter
        |
Dify Chatflow / Workflow
        |
Only Approved Platform Tool Adapter
        |
Platform Tool Gateway
        |
Policy Decision + Resource Authorization
        |
Business API / Isolated Worker
```

### 4.3 Mandatory Security Conditions

- Dify Agents must not directly access business databases, arbitrary MCP servers, internal admin ports, or the host.
- Every protected tool call must reach the platform-controlled Tool Gateway and be re-authorized before execution for identity, tenant, app, tool, action, parameters, resource scope, credentials, rate limits, and approvals.
- Tool-call context must not rely solely on model output, Dify's `user` field, or spoofable plain HTTP headers. Use short-lived platform-signed context bound to the invocation and target resource, or recover trusted context from a server-side correlation record.
- Write operations require idempotency keys, audit correlation IDs, timeouts, and compensation/result-query strategies.
- If the authorization service is unavailable, sensitive reads and all side-effecting operations fail closed.
- Workspace Access Tokens and Plugin Daemon internal secrets must never be passed to models, plugins, or frontends.

### 4.4 Required Tool Gateway POC

- [ ] Configure one Dify tool pointing only to a test Tool Adapter.
- [ ] Verify that calls can carry or resolve trusted platform-generated invocation context.
- [ ] Simulate unauthorized users, wrong tenants, wrong apps, out-of-scope resources, parameter tampering, and expired context.
- [ ] Verify denial occurs before business actions and does not disclose whether sensitive resources exist.
- [ ] Verify authorization-service failure blocks sensitive actions.
- [ ] Verify tool parameters cannot inject arbitrary URLs, internal addresses, file paths, or additional tool targets.
- [ ] Verify audit records correlate platform requests, Dify executions, tool calls, and final results.

## 5. Workspace and Multi-Tenant Isolation

### 5.1 Confirmed Implementation Clues

- Dify's `Tenant` corresponds to a Workspace.
- `TenantAccountJoin` associates Accounts with Tenants and records workspace roles.
- Service API token resolution returns app and Workspace scope; app loading can be scoped by Workspace ID and App ID.
- Knowledge-base Dataset records have a `tenant_id`, and query implementations include Workspace constraints.
- These code paths demonstrate Workspace-level ownership mechanisms, but do not constitute a complete isolation audit across all resources, caches, logs, plugins, and background jobs.

### 5.2 Isolation Matrix to Execute

| Resource / Entry Point | Tenant A accessing Tenant B | Test |
|---|---|---|
| App / App API Key | Must be denied | Use A's key against B's App |
| Conversation / Message | Must be denied | Substitute conversation and End User IDs |
| Upload / Generated Files | Must be denied | Substitute file IDs and download references |
| Knowledge Dataset / Document / Segment | Must be denied | Cross-Workspace query, retrieval, and file references |
| Plugin / Tool Credentials | Must be denied | Inspect installation lists, credentials, and invocation |
| Workflow Run / Logs | Must be denied | Cross-tenant run and log queries |
| Cache / Vector Store | Must be isolated | Inspect key spaces, collections, filters, and retrieval |
| Async Worker / Scheduled Task | Must be isolated | Inspect task payloads, retries, and callback context |

### 5.3 Deployment Model Decision

Do not select a production shared Runtime model until technical tests and written license clarification are complete.

- **One shared Dify instance with multiple customer Workspaces:** must pass the matrix above; the current LICENSE explicitly restricts multi-tenant environments, so this is not an available option without written authorization.
- **One dedicated Dify instance per customer:** offers a clearer technical isolation boundary, but whether a platform hosting multiple instances falls under the license restriction must still be confirmed in writing.
- **Customer-operated Dify:** licensing still needs review for connectors, management services, distribution, modification, and branding.

An outer custom tenant manager does not automatically exempt the deployment from Dify's license conditions.

## 6. Private and Fully Offline Deployment

### 6.1 Compose Review

Dify provides a Docker Compose self-hosting path with API, Worker, Web, database, cache, vector-store, Plugin Daemon, and other services. Plugin Daemon has a separate database configuration, storage working directory, and internal authentication keys.

Production deployments must replace development defaults such as `PLUGIN_DAEMON_KEY` and `PLUGIN_DIFY_INNER_API_KEY`, and keep caller configuration consistent. Debug ports must not be exposed to untrusted networks.

### 6.2 Offline Deployment Is More Than Starting Images

A complete offline validation includes:
1. Export and verify all required images and digests.
2. Record CPU architecture, Docker Engine/Compose versions, and base images.
3. Import images and start the full stack without public internet access.
4. Verify offline availability of model providers, Embedding/Rerank, OCR, and parsing dependencies.
5. Verify plugin packages and Python dependencies can be installed offline; do not assume Marketplace access works offline.
6. Test upgrade packages, database migrations, plugin versions, rollback, backup, and restore.
7. Verify container networking denies unnecessary egress by default and document allowed destinations.
8. Verify customer proxy, internal image registry, and certificate configuration.

### 6.3 Required Offline POC

- [ ] Pin the Compose file and all image versions/digests.
- [ ] Build an offline image bundle and dependency inventory.
- [ ] Import and start in a clean environment disconnected from the public internet.
- [ ] Complete one model call, Workflow execution, Tool Adapter call, and file-processing operation.
- [ ] Install one custom plugin/tool package and verify dependency installation makes no public network requests.
- [ ] Perform one upgrade and rollback drill.
- [ ] Record startup time, resource use, failure points, and manual steps.

## 7. License Conclusion

The LICENSE at the reviewed Dify source baseline states:
- Commercial use is allowed, including use as a backend for other applications.
- Without written authorization from Dify, the source code may not be used to operate a multi-tenant environment.
- One Dify Tenant corresponds to one Workspace.
- When using the Dify frontend, its console/application Logo and copyright notices may not be removed or modified; the frontend restriction does not apply when Dify's frontend is not used.

Therefore:
- **Shared SaaS + Dify Community Edition: license blocker at present.**
- **Platform-hosted multiple dedicated instances: written clarification required; do not infer compliance.**
- **Customer-dedicated private deployment: distribution, modification, frontend, and service-delivery terms still require review.**
- Do not promise a shared-SaaS Dify runtime model before receiving a written response.

This is an engineering selection record, not legal advice.

## 8. Exit Criteria

The foundation validation can close and platform database/identity design can begin only after all of the following are met:

- [ ] Pin Dify version, commit, image digests, and configuration baseline.
- [ ] Pass the API POC and document request/response, error, streaming, and file contracts.
- [ ] Prove through the Tool Gateway POC that all protected tool calls pass platform authorization.
- [ ] Pass the cross-tenant isolation matrix; every failure has an explicit blocker and risk treatment.
- [ ] Pass fully offline deployment, plugin installation, upgrade, and rollback drills.
- [ ] Obtain written license clarification from Dify's rights holder for the intended commercial deployment model.
- [ ] Record the final ADR: adopt Dify, adopt it with restrictions, or select another foundation.

**Current status: exit criteria not met.** This update records source and official-document review; local tests that have not been run are not marked as passed.

## 9. Official and Source Evidence

- Dify source baseline: https://github.com/langgenius/dify/tree/08a0c35ed107b59bcab589e9bef4e2e77f081825
- Dify LICENSE (pinned commit): https://github.com/langgenius/dify/blob/08a0c35ed107b59bcab589e9bef4e2e77f081825/LICENSE
- Account / Tenant / TenantAccountJoin: https://github.com/langgenius/dify/blob/08a0c35ed107b59bcab589e9bef4e2e77f081825/api/models/account.py
- Service API token admission: https://github.com/langgenius/dify/blob/08a0c35ed107b59bcab589e9bef4e2e77f081825/api/controllers/service_api/wraps.py
- Dataset tenant ownership: https://github.com/langgenius/dify/blob/08a0c35ed107b59bcab589e9bef4e2e77f081825/api/models/dataset.py
- Docker Compose: https://github.com/langgenius/dify/blob/08a0c35ed107b59bcab589e9bef4e2e77f081825/docker/docker-compose.yaml
- Plugin Daemon: https://github.com/langgenius/dify-plugin-daemon
- API guide: https://docs.dify.ai/en/api-reference/guides/get-started
- Access Tokens: https://docs.dify.ai/en/self-host/use-dify/workspace/access-tokens
- Environment Variables: https://docs.dify.ai/en/self-host/deploy/configuration/environments
