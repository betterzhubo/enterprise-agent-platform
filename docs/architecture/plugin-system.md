# Business Plugin and Tool Architecture

## 1. Concepts
- **Tool:** a narrowly scoped atomic capability, such as PDF extraction, OCR, retrieval, document comparison or report generation.
- **Business Plugin:** a versioned package of related business capabilities. It may contain tools, workflows, prompt assets, configuration schemas, dependencies and permission declarations.
- **Business Application:** the user-facing composition of model policy, plugins, tools, workflows, knowledge sources, business scope and user permissions.

MCP is one supported tool integration protocol, not the plugin system itself.

## 2. Runtime adapters
- Native service adapter for trusted lightweight capabilities.
- MCP adapter for protocol-compatible tool servers.
- HTTP API adapter for external/internal services.
- Container adapter for isolated, heavyweight or lower-trust workloads.

Adapter selection must consider trust, resource needs, network access and customer deployment mode.

## 3. Manifest requirements
A plugin manifest should declare stable plugin ID, name, version and description; publisher identity; category and business capability; runtime adapter and entrypoint; tools/workflows; input/output JSON Schemas; configuration Schema; dependencies and compatible platform versions; required model capabilities; permissions and resource scopes; network destinations/egress requirements; supported deployment modes; artifact digest/signature and provenance metadata.

## 4. Registration and lifecycle
Proposed lifecycle:
DRAFT → VALIDATED → REVIEWED → PUBLISHED → ENABLED → DISABLED/DEPRECATED

Validation should cover manifest/schema correctness, dependency compatibility, signature, vulnerability policy, permission review and runtime health.

Versions must be immutable after publication. Applications should pin compatible plugin versions. Support staged rollout, rollback and deprecation.

## 5. Execution security
- Tool Gateway mediates every invocation.
- Validate caller, tenant, application, plugin state and tool grant.
- Validate arguments against schema and enforce size/time/resource limits.
- Inject credentials server-side with least privilege.
- Restrict network egress and file/resource access.
- Isolate untrusted or resource-intensive plugins.
- Capture structured audit events.
- Treat tool output as untrusted data before adding it to model context.

Never provide unrestricted host shell, SSH or host filesystem access to an Agent.

## 6. Business application composition
An application references explicit plugin/tool versions and grants. It must not inherit every capability registered on the platform. The administrator publishes only the approved composition and policy.

## 7. Compatibility
Define compatibility across platform API, manifest version, runtime adapter, tool schema and application release. Reject incompatible packages before activation.