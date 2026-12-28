# Product Requirements
> 中文版本：[简体中文](./product-requirements.zh-CN.md)

**Status:** Confirmed product direction; implementation requirements are baseline proposals.

## 1. Product vision
Provide enterprise users with a personal-Agent-like workspace while allowing each enterprise to govern exactly which business capabilities, data and actions are available. This is a governed work interface, not an unrestricted general-purpose chatbot.

## 2. User roles

### Business user
- Use the unified assistant and assigned business applications.
- Create and revisit conversations; submit text and files; follow task progress and inspect results.
- Use personal preferences and permitted memory.
- Cannot configure model providers, API keys, prompts, plugins, tools or system policies.

### Enterprise administrator
- Manage users, groups, roles and application assignments.
- Configure approved model providers and model policies.
- Register, review, enable and publish plugins and tools.
- Compose and publish business applications.
- Define business scope, data sources, resource permissions and approval policies.
- Inspect audit records, usage and operational health.

### Platform/plugin developer
- Implement business plugins, tools and workflow adapters.
- Publish versioned manifests and configuration schemas.
- Declare dependencies, permissions, network requirements and supported deployment modes.
- Maintain compatibility and security requirements.

## 3. User-facing requirements
- Unified AI assistant entry plus an application list.
- Natural multi-turn conversation with streaming responses.
- Conversation history and explicit new-conversation action.
- File upload and task-oriented processing.
- Visible task states: queued, running, awaiting approval, succeeded, failed or cancelled.
- Clear distinction between an answer, a background task and an action requiring approval.
- Application-specific context and policy remain in force throughout a conversation.
- Users see business capabilities, not internal Agent/MCP/model configuration.

## 4. Application requirements
A Business Application is the publishable unit exposed to users. It declares:
- Business purpose and scope.
- Allowed domains and intents.
- Forbidden domains and task categories.
- Model policy.
- Enabled plugins, tools and workflows.
- Knowledge bases and data sources.
- User/group assignments.
- Resource scope and output constraints.
- Approval and escalation rules.
- Version and lifecycle state.

A user may have access to several applications. The same application may expose different records or actions to different users based on resource-level authorization.

## 5. Strict scope behavior
Strict restriction is the default:
- Out-of-scope requests receive no substantive answer.
- In-scope requests that exceed data/action permissions are denied as authorization failures, not mislabeled as out-of-scope.
- Ambiguous requests may be clarified before retrieval or execution.
- The unified assistant may route only to applications assigned to the user.
- Routing must not broaden the user's authorization.
- A model's confidence or self-declared intent is not an authorization decision.

## 6. Non-functional requirements
- Tenant and deployment isolation.
- Auditable policy decisions and tool executions.
- Least-privilege credentials and resource access.
- Plugin/runtime isolation and resource limits.
- Resilience for long-running tasks.
- Offline installation and controlled upgrade path for isolated deployments.
- Configurable retention and deletion policies for conversations and memory.
- Observability without leaking prompts, secrets or sensitive business data.

## 7. MVP acceptance criteria
1. An authenticated user sees only assigned applications.
2. The unified assistant routes only to authorized applications.
3. Out-of-scope requests are refused without substantive domain answers.
4. Resource access is checked independently of business-scope classification.
5. Every tool call is validated server-side before execution.
6. Model/provider settings are not exposed to ordinary users.
7. SaaS tenant data/configuration boundaries are tested.
8. A private deployment can run its core workflow without public network access.
9. Plugin version changes do not require changes to the platform's core interaction flow.
10. Key decisions, denials and tool executions are auditable.