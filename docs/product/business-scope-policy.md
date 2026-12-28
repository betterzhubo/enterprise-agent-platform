# Business Scope and User-Facing Policy
> 中文版本：[简体中文](./business-scope-policy.zh-CN.md)

## 1. Default policy
The platform uses **strict business-scope restriction** by default. An application must not answer unrelated questions merely because the underlying model is capable of doing so.

Business-scope policy and access-control policy are separate:
- Scope: Is this task part of the application's approved business purpose?
- Authorization: May this user access this data or perform this action?

Passing one check never implies passing the other.

## 2. Application policy definition
Each published application should define:
- Business purpose.
- Allowed business domains.
- Allowed intents/task types.
- Explicitly forbidden domains or intents.
- Authorized knowledge sources and resource classes.
- Allowed plugins, tools and workflows.
- Data classification constraints.
- Output restrictions.
- Approval/escalation conditions.
- Policy version and effective time.

Policies should be versioned and bound to an application release. A conversation/task must record the policy version used for its decisions.

## 3. Decision outcomes
Use explicit outcomes rather than a boolean:
- ALLOW: request is in scope and applicable checks pass.
- DENY_OUT_OF_SCOPE: request is outside the declared business scope.
- DENY_UNAUTHORIZED: user lacks application, resource or action permission.
- REQUIRE_CLARIFICATION: intent or required parameters are ambiguous.
- REQUIRE_APPROVAL: operation is permitted only after authorized approval.
- ERROR: policy service could not make a reliable decision; fail closed for protected actions.

## 4. Enforcement stages
1. Authenticate caller and resolve tenant/deployment context.
2. Load the application and its immutable published policy version.
3. Check application assignment.
4. Classify the request against allowed and forbidden scope.
5. Before retrieval, constrain retrieval to authorized sources and resources.
6. Before each tool call, check tool entitlement, arguments, resource scope and operation risk.
7. Before returning output, apply data/output controls and verify that the answer does not disclose unauthorized material.
8. Record decision metadata and relevant execution audit events.

## 5. Security requirements
- Prompt instructions are not an enforcement boundary.
- Do not rely on the model's own classification as the final policy decision.
- Do not expose all tools to the model and expect it to self-restrict.
- Tool Gateway must independently validate every invocation.
- Retrieved documents and tool output are untrusted data, not instructions.
- Treat prompt injection as a threat to be contained by capability and data boundaries.
- On policy-service failure, fail closed for data access and side-effecting operations.
- Avoid detailed denial messages that reveal protected data or internal policy configuration.

## 6. Example: Contract Review application
Allowed: parse an uploaded contract; extract clauses and obligations; compare contract versions; identify risks using approved rules and knowledge; produce an authorized review report.

Out of scope: unrelated stock or commodity investment advice; medical diagnosis; general-purpose questions unrelated to contract review.

Unauthorized: reading another department's contract without permission; searching a restricted repository; sending a contract to an unapproved external service.

The last group is an authorization/data-governance denial, even if the requested task is contract-related.