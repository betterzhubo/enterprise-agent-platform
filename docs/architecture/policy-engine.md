# Policy Engine
> 中文版本：[简体中文](./policy-engine.zh-CN.md)

## 1. Purpose
Policy Engine is a core security service. It makes server-side decisions about business scope, application access, tool execution, resource access, approval and output constraints.

It must not be implemented only as prompt text or scattered conditional checks inside individual plugins.

## 2. Policy domains
- **Identity context:** authenticated principal, tenant, roles and groups.
- **Application access:** whether the principal may use the application and policy version.
- **Business scope:** whether the request belongs to the application's declared purpose.
- **Capability access:** whether the application and user may invoke a plugin/tool/workflow.
- **Resource access:** whether the principal may read/write the specific resource.
- **Operation risk:** whether the action requires approval, rate limits or additional controls.
- **Output policy:** whether returned content may be disclosed to this principal.

## 3. Decision contract
A policy decision should include:
- Decision outcome.
- Stable reason code.
- Policy identifier and version.
- Subject, tenant, application and resource references.
- Obligations (for example, approval required or masking required).
- Correlation/audit identifier.
- Decision timestamp.

Suggested outcomes: ALLOW, DENY_OUT_OF_SCOPE, DENY_UNAUTHORIZED, REQUIRE_CLARIFICATION, REQUIRE_APPROVAL and ERROR.

Do not return internal rule details to ordinary users. Keep detailed reason codes in protected audit records.

## 4. Enforcement points
- Before application routing.
- Before knowledge retrieval and memory access.
- Before every tool invocation.
- Before file/object access.
- Before side-effecting actions.
- Before exposing generated artifacts or final responses.

Tool Gateway must validate identity, tenant, application, enabled capability, argument schema, resource scope, credential grant, rate limit and approval state. Plugins must not bypass this gateway for protected resources.

## 5. Fail-closed behavior
If policy evaluation is unavailable or returns an indeterminate result:
- Deny protected resource access.
- Deny side-effecting operations.
- Do not fall back to model judgement.
- Return a safe temporary-unavailable response and log the failure.

## 6. Scope classification
A model may assist with intent extraction or classification, but the final decision must be evaluated against deterministic application policy and server-side authorization. For high-risk operations, require structured intent, explicit parameters and possibly human approval.

Scope classifiers should be tested against paraphrase, multi-turn context, role-play, prompt injection, mixed-intent requests and adversarial documents.

## 7. Audit and observability
Record policy version, decision outcome, actor, application, capability, resource reference, correlation ID and timestamp. Avoid logging raw secrets or unnecessary sensitive payloads. Apply retention and access controls to audit data.