# 开源底座技术评估：Dify、Coze Studio 与 FastGPT

- **评估日期：** 2026-12-28
- **状态：** 初步源码与官方文档评估；尚未完成本地部署、代码级安全审计和压力测试
- **结论：** Dify 为第一候选，但仅建议作为可替换的 Agent/Workflow Runtime；企业身份、租户、授权、审计和工具执行控制由本项目掌握。

## 1. 执行摘要

建议优先验证 **Dify + Java 21/Spring Boot Control Plane + 自有 Web 工作台 + Policy Engine/Tool Gateway** 的组合。

这项建议有两个前提：

1. Dify 必须能够被限制为受控的 Agent/Workflow 执行引擎，不能成为最终身份、数据授权或工具授权的权威来源。
2. 必须先向 Dify 权利方取得书面许可解释，确认目标商业模式（共享 SaaS、每客户独立部署、平台代管多个独立实例、企业内网私有化）分别适用的授权条件。

用户已有 Dify 使用经验，能降低学习、集成和维护成本；但这不是安全或许可证合规的替代证据。

## 2. 本项目的评估标准

| 维度 | 权重 | 必须验证的内容 |
|---|---:|---|
| Agent 与 Workflow 能力 | 15% | 多轮对话、工具调用、流程编排、异步任务、API |
| 插件与工具运行时 | 15% | 插件注册、版本、SDK、运行时隔离、依赖管理 |
| 安全与授权扩展点 | 20% | 每次工具调用前授权、检索前授权、资源级权限、审计、拒绝策略 |
| 多租户与隔离 | 15% | 租户边界、数据/缓存/文件/向量隔离、跨租户测试 |
| 私有化与离线部署 | 10% | 离线安装、镜像/依赖导入、升级、网络出口控制 |
| 商业许可与版本边界 | 15% | SaaS、二次开发、再分发、品牌限制、企业版能力 |
| 现有技术与经验匹配 | 10% | 现有经验复用、开发语言、维护成本 |

评分仅用于确定 POC 优先级，不代表完成了完整审计。安全、多租户和许可维度不能用总分抵消。

## 3. 候选平台对比

| 维度 | Dify | Coze Studio | FastGPT |
|---|---|---|---|
| 产品能力 | Agent、Workflow、RAG、模型与插件生态较完整 | Agent、Workflow、插件、知识库、数据库、API/SDK | Agent、Workflow、知识库、MCP 与插件 |
| 后端技术 | Python 为主，另有 Go 插件守护服务 | Go；React/TypeScript 前端，微服务/DDD | TypeScript/Node.js 生态 |
| 插件机制 | 独立 Plugin Daemon；插件可通过本地子进程、调试连接或 Serverless 运行 | 插件作为资源类型；需继续验证运行隔离与开发接口 | 独立 fastgpt-plugin 服务、SDK、CLI、包分发和运行时 |
| 业务授权 | 不能假设 Workspace/RBAC 等于本项目所需的细粒度授权 | 需重点验证用户、资源和 API 的授权边界 | 社区版与商业版功能边界明显；商业版提供更多企业治理能力 |
| 多租户 | 当前开源许可对多租户环境有明确限制；技术隔离也需独立验证 | README 声明 Apache-2.0；多租户隔离尚需源码验证 | 开源许可对类似 FastGPT 的多租户 SaaS 有额外限制；企业能力部分在商业版 |
| 私有化 | Docker Compose，自托管路径成熟；完全离线仍需验证依赖和插件包 | Docker Compose；公开文档提示公网部署需评估多项安全风险 | Docker 部署成熟；离线交付与升级流程需 POC |
| 与本项目匹配 | **最高：已有使用经验，适合优先验证** | 中：能力完整，但需要学习 Go 服务体系 | 中：插件工程化较清晰，但商业版边界需核实 |

## 4. Dify 深入评估

### 4.1 优势

- 已具备本项目需要复用的 Agent、Workflow、RAG、模型管理和应用 API 能力。
- 插件体系已独立演进。官方插件仓库说明，从 Dify v1.0.0 起模型和工具迁移至插件体系。
- Plugin Daemon 提供插件生命周期管理，并描述了三类运行方式：本地运行、调试运行和 Serverless。
- 本地运行模式由 Daemon 启动插件子进程，通过标准输入/输出通信；这提供进程边界，但**不能等同于容器级或虚拟机级安全沙箱**。
- 官方支持 Docker Compose 自托管，适合作为私有部署 POC 的起点。
- 你已经有 Dify 生产使用经验，可以减少从零学习另一套平台的成本。

### 4.2 关键风险

**风险 A：许可证与共享 SaaS 模式**

当前 Dify 仓库 LICENSE 是基于 Apache 2.0 的附加条件许可。其文本明确写明：未经 Dify 书面授权，不得使用 Dify 源码运营多租户环境；并将 Dify 中的一个 tenant 定义为一个 workspace。使用 Dify 前端组件时，另有 Logo/版权信息限制。

这对本项目影响重大：项目规划同时包含共享 SaaS 多租户和客户独立私有化。不能在未取得书面许可解释前，假设“每个客户一个 Workspace”或“每个客户一个 Dify 实例”必然满足许可要求。

建议向 Dify 书面确认以下模式：
- 一个 Dify 实例承载多个企业客户 Workspace。
- 一个独立 Dify 实例对应一个企业客户，由本平台统一管理。
- 本平台以 SaaS 方式托管多个彼此隔离的 Dify 实例。
- 客户自行部署 Dify，本平台仅交付连接器或管理服务。
- 是否允许修改/替换 Dify 前端，以及保留版权标识的具体要求。

在取得明确答复前，将共享 SaaS + Dify 开源版视为**许可阻断项**，而不是普通待办事项。

**风险 B：插件运行隔离**

Plugin Daemon 的本地运行方式是子进程模型。子进程不自动提供充分的文件系统、网络、CPU、内存和凭证隔离。不能把“插件通过 Daemon 执行”当作安全沙箱。

本项目应：
- 只允许 Dify 调用本项目提供的受控工具适配器。
- 适配器再调用 Java Tool Gateway，由 Policy Engine 做最终授权。
- 高风险、低信任或资源密集型插件放到独立容器/隔离运行环境。
- 禁止插件直接持有数据库超级凭证、宿主机访问权或不受控网络出口。
- 对插件包、依赖、签名、版本和网络目的地进行审查。

**风险 C：Dify Workspace 不等于本项目的完整授权模型**

Workspace 级隔离不能自动满足用户、业务应用、部门、数据资源、工具动作和会话的多层授权。尤其是知识库检索、文件下载、生成物访问和工具调用，必须在服务端按当前用户及资源范围检查。

因此，Dify 内部的用户/Workspace/应用权限只能作为底层机制，不能取代本项目的 Policy Engine。

### 4.3 推荐集成边界

- 自有前端：统一工作台、会话列表、业务应用列表、任务状态和审批体验。
- Java Control Plane：租户、用户、身份、应用发布、模型策略、插件登记、策略、审计和版本。
- Java Policy Engine：业务范围、应用访问、资源权限、工具授权、审批和输出控制。
- Java Tool Gateway：Dify 所有受保护工具调用的唯一入口。
- Dify Runtime Adapter：封装 Dify API、应用/工作流调用、流式响应和运行状态映射。
- Dify：承担 Agent/Workflow 推理编排，不拥有最终授权决策权。
- 外部知识检索服务：对敏感数据优先采用外部检索适配器，先授权过滤，再把允许的片段交给模型。

**禁止的集成方式：** 让 Dify Agent 直接访问业务数据库、任意 MCP Server、内部网络或拥有不受限制的工具集合。

## 5. Coze Studio 评估

### 优势
- 官方 README 描述其后端使用 Go，前端使用 React + TypeScript，采用微服务和 DDD 思路。
- 覆盖 Agent、Workflow、插件、知识库、数据库、Prompt 资源及 API/Chat SDK。
- README 声明 Apache 2.0，初步看比带有额外 SaaS 限制的候选更宽松；仍需逐个核对依赖、资源和商业分发条件。
- 作为 Dify 的对照 POC，值得验证其应用开发和运行时扩展能力。

### 风险与待验证项
- 官方 README 对公网部署提出安全警告，列举账号注册、Workflow Python 执行环境、SSRF 和部分 API 水平越权等风险。不能直接把它暴露到公网。
- 目前公开材料不足以证明它已经具备本项目所需的租户隔离、资源级授权、工具执行策略和审计语义。
- 需要进一步审查用户/身份、权限中间件、API 认证、插件执行环境、代码节点沙箱、数据库访问和离线部署。
- 你没有使用经验，学习和二次开发成本高于 Dify。

结论：保留为第二候选。只有当 Dify 的许可或架构限制无法解决，或 Coze 在安全扩展点上显著优于 Dify 时，才考虑切换。

## 6. FastGPT 评估

### 优势
- FastGPT 主仓库提供 Agent、Workflow 和知识库能力。
- 官方插件项目有独立服务、CLI、SDK、插件包和运行时设计。
- 插件项目采用分层架构，包含 domain、usecase、interface-adapter、infrastructure 等模块；对构建本项目自己的插件系统有参考价值。
- 插件包和独立运行时的工程化值得借鉴。

### 风险与待验证项
- FastGPT 开源许可允许部分商业使用，但对类似 FastGPT 的多租户 SaaS 及修改控制台 Logo/版权信息设置了额外限制。
- 官方文档显示，多租户、SSO、细粒度权限和平台审计等能力有一部分属于商业版，不应假设社区版免费提供。
- 插件服务的 local-pool 进程运行模式仍需核实其操作系统级隔离能力，不能仅凭“独立插件服务”认定安全。
- 本项目需要核对商业版费用、私有化交付、离线授权和客户定制边界。

结论：FastGPT 的插件系统适合作为架构参考；作为整体底座的优先级低于 Dify 和 Coze。

## 7. 推荐架构与决策

### 当前推荐

**优先做 Dify Runtime Adapter POC，不立即深度 Fork Dify。**

建议的目标拓扑：

```text
Enterprise Web Workspace
          |
Java API / Identity / Tenant Context
          |
Application Router + Policy Engine
          |
Dify Runtime Adapter
          |
Dify Agent / Workflow Runtime
          |
Controlled Tool Adapter
          |
Java Tool Gateway + Policy Engine
          |
Business APIs / Isolated Plugins / Data Services
```

### 需要坚持的架构原则
1. 平台自己的用户、租户、业务应用和权限模型是权威来源。
2. Dify 不直接持有业务数据的全局访问权限。
3. 所有敏感检索、工具调用、文件访问和副作用操作都必须经过服务端授权。
4. Dify 通过 API 接入；优先避免维护长期私有分支。
5. 每客户独立部署与共享 SaaS 的 Runtime 拓扑可以不同，但必须复用同一套平台授权语义。
6. 许可证审查必须先于商业交付和多租户上线。

## 8. POC 验证清单

### Dify 必测
- [ ] 固定版本和 commit，记录 Docker 镜像与依赖清单。
- [ ] 通过 API 创建/调用 Agent、Workflow，并处理流式响应、错误和超时。
- [ ] 用户身份如何映射到 Dify Workspace、应用和会话。
- [ ] 两个租户间会话、文件、知识库、日志、插件配置是否可相互访问。
- [ ] 能否让所有工具调用只能到达自有 Tool Adapter。
- [ ] 能否在检索前执行用户级/资源级过滤。
- [ ] Plugin Daemon 本地运行模式的文件、网络、进程和凭证权限边界。
- [ ] 禁用或隔离任意代码执行、非必要插件和出站网络。
- [ ] 完全离线环境的镜像、Python 依赖、插件包安装和升级。
- [ ] 长任务、取消、重试、幂等、任务状态和审计关联。
- [ ] 向 Dify 取得商业模式及前端使用限制的书面答复。

### Coze / FastGPT 对照 POC
只验证决定选型的差异项：授权扩展点、插件隔离、离线部署、API/SDK 稳定性、租户隔离和商业许可。避免为“体验产品”投入与决策价值不匹配的时间。

## 9. 阶段性结论

| 决策项 | 当前结论 |
|---|---|
| 第一候选 | Dify |
| 主要对照 | Coze Studio |
| 插件系统参考 | FastGPT Plugin |
| 是否立即 Fork | 否 |
| 是否可直接用于共享 SaaS | 未取得书面许可前，不可按可用处理 |
| 是否可直接承担授权中心 | 否 |
| 建议下一步 | Dify API/Tool Gateway/离线部署/许可 POC |

本评估是工程与产品选型意见，不构成法律意见。商业许可边界应以权利方书面答复及专业法律审查为准。

## 10. 官方来源

- Dify 主仓库与自托管说明：https://github.com/langgenius/dify
- Dify LICENSE：https://github.com/langgenius/dify/blob/main/LICENSE
- Dify 官方插件仓库：https://github.com/langgenius/dify-official-plugins
- Dify Plugin Daemon：https://github.com/langgenius/dify-plugin-daemon
- Coze Studio：https://github.com/coze-dev/coze-studio
- FastGPT：https://github.com/labring/FastGPT
- FastGPT Plugin：https://github.com/labring/fastgpt-plugin
- FastGPT 社区版许可说明：https://doc.fastgpt.io/guide/version/opensource/license.en
- FastGPT 社区版/商业版差异：https://doc.fastgpt.io/guide/version/opensource/intro
