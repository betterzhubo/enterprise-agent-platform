# Open-Source Foundation Evaluation: Dify, Coze Studio, and FastGPT

- **Evaluation date:** 2026-12-28
- **Status:** Preliminary source and official-document review; local deployment, code-level security audit, and load testing remain outstanding.
- **Conclusion:** Dify is the first candidate, but should be treated as a replaceable Agent/Workflow runtime. This project must own enterprise identity, tenancy, authorization, audit, and tool-execution control.

## 1. Executive Summary

Prioritize a POC of **Dify + Python/FastAPI platform services + custom web workspace + Policy Engine/Tool Gateway**.

This recommendation has two prerequisites:

1. Dify must be constrained to a governed Agent/Workflow execution engine. It must not become the authority for identity, data authorization, or tool authorization.
2. Obtain written clarification from Dify's rights holder for each intended commercial model: shared SaaS, one dedicated deployment per customer, platform-hosted multiple isolated instances, and customer-operated private deployment.

The user's existing Dify experience reduces learning, integration, and maintenance costs. It is not evidence of security or license compliance.

## 2. Evaluation Criteria

| Dimension | Weight | Required evidence |
|---|---:|---|
| Agent and workflow capabilities | 15% | Multi-turn chat, tool calls, orchestration, async tasks, APIs |
| Plugin and tool runtime | 15% | Registry, versioning, SDK, runtime isolation, dependency management |
| Security and authorization extension points | 20% | Pre-tool and pre-retrieval authorization, resource permissions, audit, denial policies |
| Tenancy and isolation | 15% | Tenant boundaries; data/cache/file/vector isolation; cross-tenant tests |
| Private and offline deployment | 10% | Offline installation, image/dependency import, upgrades, egress control |
| Commercial licensing and edition boundaries | 15% | SaaS, modification, redistribution, branding, enterprise-only capabilities |
| Fit with existing skills and technology | 10% | Reuse of experience, language ecosystem, maintenance cost |

Scores are intended to prioritize POCs, not to represent a completed audit. Security, tenancy, and licensing cannot be offset by a high aggregate score.

## 3. Candidate Comparison

| Dimension | Dify | Coze Studio | FastGPT |
|---|---|---|---|
| Product capabilities | Mature Agent, Workflow, RAG, model and plugin ecosystem | Agent, Workflow, plugins, knowledge, databases, API/SDK | Agent, Workflow, knowledge, MCP and plugins |
| Backend technology | Primarily Python, plus a Go plugin daemon | Go backend; React/TypeScript frontend; microservices/DDD | TypeScript/Node.js ecosystem |
| Plugin mechanism | Separate Plugin Daemon; local subprocess, debug connection, or Serverless runtime | Plugins are resource types; runtime isolation and developer APIs need validation | Separate fastgpt-plugin service, SDK, CLI, packages, and runtime |
| Business authorization | Workspace/RBAC must not be assumed to satisfy this project's fine-grained authorization needs | User, resource, and API authorization boundaries require validation | Clear Community/Commercial edition boundary; more enterprise governance in Commercial |
| Multi-tenancy | Current open-source license explicitly restricts multi-tenant environments; technical isolation also needs verification | README declares Apache-2.0; tenancy isolation still needs source review | Additional license restrictions apply to multi-tenant SaaS similar to FastGPT; some enterprise capabilities are commercial |
| Private deployment | Docker Compose and self-hosting are established; fully offline operation remains to be tested | Docker Compose; public README warns of several risks in public-network deployments | Docker deployment is established; offline delivery and upgrade process need a POC |
| Fit for this project | **Highest initial fit: existing user experience; validate first** | Medium: broad capabilities, but requires learning the Go service architecture | Medium: clearer plugin engineering, but commercial edition boundaries need review |

## 4. Dify Assessment

### 4.1 Strengths

- Provides reusable Agent, Workflow, RAG, model management, and application API capabilities.
- Its plugin ecosystem has evolved into a separate project. The official plugin repository states that models and tools moved to the plugin ecosystem starting with Dify v1.0.0.
- Plugin Daemon manages plugin lifecycle and documents three runtime modes: local, debug, and Serverless.
- Local runtime starts a plugin subprocess and communicates over standard input/output. This creates a process boundary, but **is not equivalent to a container- or VM-grade security sandbox**.
- Official Docker Compose self-hosting provides a practical starting point for private-deployment POCs.
- The user's production experience with Dify reduces the cost of learning another platform.

### 4.2 Critical Risks

**Risk A: License and shared-SaaS model**

The current Dify repository LICENSE is based on Apache 2.0 with additional conditions. It explicitly states that, without written authorization from Dify, the source code may not be used to operate a multi-tenant environment. It defines one Dify tenant as one workspace. Additional Logo/copyright restrictions apply when using Dify frontend components.

This materially affects the project: the roadmap includes both shared SaaS multi-tenancy and dedicated enterprise deployments. Do not assume that “one Workspace per customer” or “one Dify instance per customer” is automatically compliant without written clarification.

Ask Dify to confirm these deployment models in writing:
- One Dify instance hosting multiple enterprise customer Workspaces.
- One dedicated Dify instance per enterprise customer, centrally managed by this platform.
- This platform hosting multiple isolated Dify instances as a SaaS service.
- Customer-operated Dify, with this platform delivering only connectors or management services.
- Whether the Dify frontend may be modified/replaced, and the exact attribution requirements.

Until clarified, treat **shared SaaS + Dify Community Edition as a license blocker**, not an ordinary backlog item.

**Risk B: Plugin runtime isolation**

The Plugin Daemon's local mode uses subprocesses. A subprocess does not automatically provide sufficient filesystem, network, CPU, memory, or credential isolation. Do not treat “executed through the Daemon” as equivalent to a security sandbox.

This project should:
- Allow Dify to call only controlled tool adapters provided by this platform.
- Have those adapters call the Python Tool Gateway, where the Policy Engine makes the final authorization decision.
- Place high-risk, lower-trust, or resource-intensive plugins in separate containers or stronger isolation boundaries.
- Prevent plugins from holding global database credentials, host access, or unrestricted network egress.
- Review plugin packages, dependencies, signatures, versions, and network destinations.

**Risk C: A Dify Workspace is not this project's complete authorization model**

Workspace-level separation does not automatically satisfy the required layers of user, business application, department, data resource, tool action, and session authorization. Knowledge retrieval, file downloads, generated artifacts, and tool calls must be checked server-side against the current principal and resource scope.

Dify's internal user/Workspace/application permissions can serve as underlying mechanisms, but cannot replace this project's Policy Engine.

### 4.3 Recommended Integration Boundaries

- Custom frontend: unified workspace, conversation list, business application list, task status, and approval UX.
- Python Control Plane: tenants, users, identity, application publishing, model policies, plugin registration, policies, audit, and releases.
- Python Policy Engine: business scope, application access, resource permissions, tool authorization, approvals, and output controls.
- Python Tool Gateway: the only entry point for protected tool calls originating from Dify.
- Dify Runtime Adapter: encapsulates Dify APIs, app/workflow invocation, streaming responses, and runtime-state mapping.
- Dify: performs Agent/Workflow reasoning and orchestration, but does not own final authorization decisions.
- External retrieval service: for sensitive data, prefer an external retrieval adapter that filters by authorization before passing permitted chunks to the model.

**Prohibited integration pattern:** allowing Dify Agents to directly access business databases, arbitrary MCP servers, internal networks, or an unrestricted tool set.

## 5. Coze Studio Assessment

### Strengths
- Its official README describes a Go backend, React + TypeScript frontend, and microservice/DDD architecture.
- It covers Agents, Workflows, plugins, knowledge bases, databases, prompt resources, and API/Chat SDK.
- The README declares Apache 2.0. This appears less restrictive than candidates with additional SaaS conditions, but dependencies, assets, and commercial redistribution terms still need review.
- It is a useful comparison POC for application authoring and runtime extension capabilities.

### Risks and Open Questions
- The official README warns about public-network deployment risks, including account registration, Python execution environments in workflow code nodes, SSRF, and some horizontal API privilege-escalation issues. Do not expose it directly to the public internet without hardening.
- Public materials reviewed so far do not prove that it provides the tenant isolation, resource-level authorization, tool execution policy, and audit semantics required here.
- Further review is required for identity, authorization middleware, API authentication, plugin execution, code-node sandboxing, database access, and offline deployment.
- The user has no prior hands-on experience, so learning and secondary-development costs are higher than with Dify.

Conclusion: retain it as the second candidate. Switch only if Dify's licensing or architectural constraints cannot be resolved, or Coze demonstrates materially better security extension points.

## 6. FastGPT Assessment

### Strengths
- The main FastGPT repository provides Agent, Workflow, and knowledge capabilities.
- Its official plugin project has a separate service, CLI, SDK, plugin packages, and runtime design.
- The plugin project uses a layered architecture with domain, usecase, interface-adapter, and infrastructure modules. This is a useful reference for designing this project's own plugin system.
- Its package and independent-runtime engineering are worth studying.

### Risks and Open Questions
- The FastGPT open-source license permits certain commercial uses but adds restrictions for multi-tenant SaaS similar to FastGPT and for removing/modifying console branding and copyright notices.
- Official documentation places some multi-tenancy, SSO, fine-grained permissions, and platform audit capabilities in the Commercial Edition. Do not assume these are included in the Community Edition.
- The plugin service's local-pool process model still requires OS-level isolation verification. A separate plugin service alone does not prove security isolation.
- Verify Commercial Edition pricing, private delivery, offline licensing, and customer customization boundaries.

Conclusion: FastGPT is a useful plugin-system reference, but ranks below Dify and Coze as the overall foundation.

## 7. Recommended Architecture and Decision

### Current recommendation

**Build a Dify Runtime Adapter POC first; do not deeply fork Dify yet.**

Recommended topology:

```text
Enterprise Web Workspace
          |
Python API / Identity / Tenant Context
          |
Application Router + Policy Engine
          |
Dify Runtime Adapter
          |
Dify Agent / Workflow Runtime
          |
Controlled Tool Adapter
          |
Python Tool Gateway + Policy Engine
          |
Business APIs / Isolated Plugins / Data Services
```

### Non-negotiable architecture principles
1. The platform's own user, tenant, business application, and permission model is authoritative.
2. Dify must not hold global access to business data.
3. All sensitive retrieval, tool calls, file access, and side-effecting operations require server-side authorization.
4. Integrate Dify through APIs; avoid maintaining a long-lived private fork where possible.
5. Shared SaaS and dedicated customer deployments may use different Runtime topologies, but must share the same platform authorization semantics.
6. License review must precede commercial delivery and multi-tenant launch.

## 8. POC Checklist

### Dify must-pass tests
- [ ] Pin the version and commit; record Docker images and dependency inventories.
- [ ] Create/invoke Agents and Workflows through APIs; handle streaming, errors, and timeouts.
- [ ] Map platform identities to Dify Workspaces, apps, and conversations.
- [ ] Test whether conversations, files, knowledge bases, logs, and plugin configuration can cross tenant boundaries.
- [ ] Ensure all tool calls can be restricted to the platform's own Tool Adapter.
- [ ] Enforce user/resource filtering before retrieval.
- [ ] Verify filesystem, network, process, and credential boundaries of Plugin Daemon local runtime.
- [ ] Disable or isolate arbitrary code execution, unnecessary plugins, and outbound network access.
- [ ] Install and upgrade images, Python dependencies, and plugin packages in a fully offline environment.
- [ ] Test long-running tasks, cancellation, retries, idempotency, task state, and audit correlation.
- [ ] Obtain written clarification from Dify on commercial models and frontend restrictions.

### Coze / FastGPT comparison POC
Test only decision-critical differences: authorization extension points, plugin isolation, offline deployment, API/SDK stability, tenant isolation, and commercial licensing. Avoid spending disproportionate time merely learning each product.

## 9. Interim Decision

| Decision | Current position |
|---|---|
| First candidate | Dify |
| Main alternative | Coze Studio |
| Plugin-system reference | FastGPT Plugin |
| Fork immediately? | No |
| Use for shared SaaS directly? | Treat as unavailable until written license authorization/clarification is obtained |
| Use as the authorization authority? | No |
| Next step | Dify API, Tool Gateway, offline deployment, and license POC |

This is an engineering/product selection assessment, not legal advice. Commercial licensing boundaries must be confirmed through written communication with the rights holder and appropriate legal review.

## 10. Official Sources

- Dify repository and self-hosting: https://github.com/langgenius/dify
- Dify LICENSE: https://github.com/langgenius/dify/blob/main/LICENSE
- Dify official plugins: https://github.com/langgenius/dify-official-plugins
- Dify Plugin Daemon: https://github.com/langgenius/dify-plugin-daemon
- Coze Studio: https://github.com/coze-dev/coze-studio
- FastGPT: https://github.com/labring/FastGPT
- FastGPT Plugin: https://github.com/labring/fastgpt-plugin
- FastGPT Community License: https://doc.fastgpt.io/guide/version/opensource/license.en
- FastGPT Community/Commercial comparison: https://doc.fastgpt.io/guide/version/opensource/intro
