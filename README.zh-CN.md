# 企业级智能体应用平台（Enterprise Agent Platform）

一个面向企业的通用智能体平台，提供接近个人 Agent 的交互体验，同时由企业统一治理业务能力、数据访问和操作权限。

> **项目状态：** 产品与架构规划阶段，尚未声称任何生产能力已经实现。

## 产品方向

平台将个人 AI 工具的交互模式（对话工作台、会话历史、文件输入、任务进度和结果）与企业级模型、应用、插件、工具、数据访问和业务范围治理结合起来。

### 已确认的产品决策

- **用户入口：统一助手 + 业务应用列表。** 用户可从统一助手开始，也可直接打开管理员分配的业务应用。统一助手只负责在当前用户有权访问的应用和能力范围内路由，不是无限制的超级 Agent。
- **业务范围：默认严格限制。** 超出当前应用业务范围的问题不提供实质性回答；业务相关但超出用户数据或操作权限的请求单独拒绝；意图不明确时可先澄清。
- **部署：** 同一套代码支持共享 SaaS 多租户和企业独立私有化部署。
- **扩展：** 核心平台 + 业务应用 + 业务插件 + 工具。
- **治理：** 必须由服务端执行策略；Prompt 不能作为安全边界。

## 核心原则

1. 业务用户不需要理解 Agent、MCP、Prompt、模型供应商或工具参数。
2. 管理员治理模型、应用、插件/工具发布、策略和资源访问。
3. 开发者通过有版本管理的插件和工具扩展业务能力。
4. 每次模型生成的工具调用都必须由服务端验证。
5. 租户、用户、应用、会话和资源边界分别执行隔离。
6. 私有化部署必须考虑离线安装和受控升级。

## 架构概览

- **Control Plane：** 租户、身份、模型、插件、工具、应用、策略、发布和审计管理。
- **Runtime Plane：** 交互运行时、应用路由、Agent Runtime、策略执行、模型网关、工作流、插件运行时、工具网关、记忆/上下文和审计。
- **Policy Engine：** 统一评估业务范围、应用访问、工具执行、资源访问和输出约束。

## 技术方向（尚未最终确定）

- 平台管理服务：Java 21 + Spring Boot。
- Agent Runtime：优先评估并复用成熟开源运行时。
- 插件实现：按信任等级和资源需求使用 Java 或 Python，并进行隔离。
- 接入协议：MCP、HTTP API、Container Adapter。
- 数据：PostgreSQL、pgvector、Redis 和对象存储，仍需验证。
- 初始部署：Docker Compose；有明确运维需求后再考虑 Kubernetes。

**开源底座尚未选定。** 必须从源码和许可证层面评估租户隔离、应用发布、策略执行、插件运行时、扩展 API 和离线部署。

## MVP 重点

验证端到端路径：统一交互 → 授权应用路由 → 严格业务范围判断 → 模型响应/工具计划 → 服务端工具授权 → 执行 → 输出检查 → 审计。

首个业务场景建议采用边界明确的文档处理流程，例如合同审查，以覆盖文件处理、检索、工具、范围限制和报告生成。

## 文档导航

产品、架构和研究文档采用中英文配对文件：
- 中文：`*.zh-CN.md`
- English: `*.en.md`

| 主题 | 中文 | English |
|---|---|---|
| 产品需求 | [中文](docs/product/product-requirements.zh-CN.md) | [English](docs/product/product-requirements.md) |
| 用户体验 | [中文](docs/product/user-experience.zh-CN.md) | [English](docs/product/user-experience.md) |
| 业务范围策略 | [中文](docs/product/business-scope-policy.zh-CN.md) | [English](docs/product/business-scope-policy.md) |
| 架构概览 | [中文](docs/architecture/overview.zh-CN.md) | [English](docs/architecture/overview.md) |
| 策略引擎 | [中文](docs/architecture/policy-engine.zh-CN.md) | [English](docs/architecture/policy-engine.md) |
| 多租户与部署 | [中文](docs/architecture/multi-tenancy.zh-CN.md) | [English](docs/architecture/multi-tenancy.md) |
| ADR 0001 | [中文](docs/adr/0001-product-and-architecture-baseline.zh-CN.md) | [English](docs/adr/0001-product-and-architecture-baseline.md) |
| 项目路线图 | [中文](docs/roadmap.zh-CN.md) | [English](docs/roadmap.md) |
| 开源底座评估 | [技术评估](docs/research/open-source-foundation-evaluation.zh-CN.md) | [Evaluation](docs/research/open-source-foundation-evaluation.en.md) |

现有早期规划文档将按此规范逐步补齐中文版本；新增文档必须同时提交中英文版本。

## 许可证

项目自身的开源许可证尚未确定。将在完成依赖许可证与商业分发模式审查后决定。

## 技术实施基线

- **后端主语言：Python**，FastAPI 作为初始 API 框架候选。
- **Agent 底座：Dify**，通过有版本管理的 Runtime Adapter 集成。
- **平台自主管理：** 客户租户、身份、应用分配、授权/策略、资源访问、审计、配额和客户 API。
- Dify 是任务执行底座，不是平台最终授权机构。商业上线前，必须依据 Dify 当前许可分别核实共享 Runtime 和每客户独立 Runtime 的部署方式。
- 只有某个独立服务存在明确理由时才考虑引入 Java；新模块默认不采用 Java。


## 底座技术验证

- [Dify Runtime 技术验证记录](./docs/research/dify-runtime-poc.zh-CN.md)
- [Dify Runtime Technical Validation Record](./docs/research/dify-runtime-poc.en.md)
