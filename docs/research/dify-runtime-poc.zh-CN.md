# Dify Runtime 技术验证记录

- **验证阶段：** Phase 0 / Agent Runtime 底座验证
- **核查日期：** 2026-12-28
- **核查对象：** Dify 1.21.1
- **源码基线：** `langgenius/dify@a2d31dac007502fa7ebdcf83dac31cfe4532b2ac`
- **当前状态：** 第一轮源码与官方文档核查完成；本地部署、API 端到端、跨租户攻击测试和离线演练尚未执行
- **结论：** Dify 保留为第一候选；暂不批准共享 SaaS 生产使用，不把 Dify 作为身份或授权权威，不允许插件绕过平台 Tool Gateway。

## 1. 本阶段目标与边界

验证 Dify 是否适合作为可替换的 Agent/Workflow Runtime，而不是把 Dify 当作完整企业平台。

本阶段只验证：
1. 应用 API、Chatflow/Workflow 调用、流式响应、文件和运行状态接口。
2. 自有 Tool Gateway 是否能成为所有受保护工具调用的唯一入口。
3. Workspace/Tenant 机制及应用、会话、文件、知识库、插件等资源的隔离边界。
4. Docker Compose 自托管及完全离线安装、插件安装和升级能力。
5. 开源许可对共享 SaaS、平台托管独立实例、客户私有化等模式的限制。

本阶段不开发平台数据库、身份体系、业务 API、正式 Tool Gateway 或 Agent 产品功能。

## 2. 固定版本与证据范围

| 项目 | 核查结果 |
|---|---|
| Dify 部署镜像 | `langgenius/dify-api:1.21.1`（同一 Compose 基线还需核对其他服务镜像标签） |
| Dify 源码提交 | `a2d31dac007502fa7ebdcf83dac31cfe4532b2ac` |
| 主后端 | Python |
| 插件守护进程 | 独立 Go 服务 |
| 部署入口 | `docker/docker-compose.yaml` |
| License | 修改版 Apache 2.0，含额外多租户和品牌条件 |

源码核查以固定 commit 为准。任何升级都必须重新核对 LICENSE、镜像清单、API 行为和插件运行时。

## 3. API 集成核查

### 3.1 已确认的接口契约

- Dify 应用发布后提供 Service API；自托管环境使用本实例 API Base URL。
- 应用 API Key 应只保存在平台服务端，不得下发浏览器或终端客户端。
- 应用 API Key 以应用为作用域；调用请求中的 `user` 用于区分 Dify End User。
- 自托管 Workspace Access Token 可用于多个应用/知识库，但其权限范围可能包含应用管理、集成凭证和插件配置等操作，不能作为普通用户运行请求的默认凭证。
- Workflow API 支持 blocking 和 streaming 两种响应模式；必须验证 SSE 生命周期、超时、错误、停止和恢复语义。
- Chat/Chatflow 还需验证多轮会话 ID、消息历史、文件上传/下载及用户标识映射。

### 3.2 平台侧约束

1. 浏览器只调用本平台 API；Dify API Key 永远不暴露给用户。
2. 平台先验证身份、租户、应用分配和会话归属，再调用 Dify。
3. `user` 字段不是可信授权声明。平台应将其映射为服务端生成的稳定 Dify End User 标识，禁止客户端任意指定其他用户标识。
4. Dify 的 API Key 只代表应用调用能力，不代表当前用户有权访问业务数据或执行工具。
5. 平台保存 Dify App ID、Workspace ID、密钥引用和版本映射；密钥由服务端 Secret Store 管理。
6. Dify API 错误、限流、超时、断连和重复提交必须映射为平台稳定错误码，并定义幂等策略。

### 3.3 必须执行的 API POC

- [ ] 发布一个 Chatflow 和一个 Workflow 测试应用。
- [ ] 通过服务端调用应用信息、参数、Chatflow/Workflow 执行接口。
- [ ] 验证 blocking 与 streaming 响应，包括 SSE 结束、异常和连接中断。
- [ ] 验证同一 End User 多轮会话及不同 End User 的会话隔离。
- [ ] 验证文件上传、文件引用、输出文件下载及过期行为。
- [ ] 验证长任务状态、停止、超时、重试和重复请求。
- [ ] 验证应用 API Key 不能访问未授权应用；Workspace Token 的实际权限范围单独记录。
- [ ] 形成 Python `DifyRuntimeAdapter` 的接口契约，但本阶段不实现正式平台后端。

## 4. Tool Gateway 与授权边界

### 4.1 源码/官方文档核查结果

Dify 支持 Tool Plugin、OpenAPI/Swagger Tool、Workflow Tool 和 MCP 等工具接入方式。Plugin Daemon 负责插件生命周期与调用转发：
- Local Runtime：Daemon 启动插件子进程，通过 STDIN/STDOUT 通信。
- Debug Runtime：插件通过 TCP 双向连接调试服务。
- Serverless Runtime：Daemon 通过 HTTP 调用外部 Serverless 服务。

上述模式说明插件有不同运行方式，但不能证明插件具备充分的操作系统级隔离。Local Runtime 的子进程不是容器安全边界。

### 4.2 推荐的 POC 拓扑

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

### 4.3 必须满足的安全条件

- Dify Agent 不得直接访问业务数据库、任意 MCP Server、内网管理端口或宿主机。
- 每个受保护工具调用必须到达平台控制的 Tool Gateway，并在执行前重新检查身份、租户、应用、工具、动作、参数、资源范围、凭证、限流和审批。
- 工具调用上下文不能只信任模型输出、Dify 的 `user` 字段或可伪造的普通 HTTP Header。应由平台签发短时、绑定调用和目标资源的签名上下文，或由网关通过服务端关联记录恢复可信上下文。
- 对写操作实现幂等键、审计关联 ID、超时和补偿/结果查询策略。
- 授权服务不可用时，对敏感读取和所有副作用操作 fail-closed。
- 禁止把 Workspace Access Token 或 Plugin Daemon 内部密钥传给模型、插件或前端。

### 4.4 必须执行的 Tool Gateway POC

- [ ] 在 Dify 中配置一个仅指向测试 Tool Adapter 的工具。
- [ ] 验证工具调用请求能携带/关联平台生成的可信调用上下文。
- [ ] 模拟未授权用户、错误租户、错误应用、越权资源、参数篡改和过期上下文。
- [ ] 验证拒绝发生在业务动作之前，且不会泄露敏感资源是否存在。
- [ ] 验证网关故障时拒绝敏感操作。
- [ ] 验证模型无法通过工具参数注入任意 URL、内网地址、文件路径或额外工具目标。
- [ ] 验证审计记录能关联平台请求、Dify 执行、工具调用和最终结果。

## 5. Workspace 与多租户隔离

### 5.1 已确认的实现线索

- Dify 的 `Tenant` 对应 Workspace。
- `TenantAccountJoin` 关联 Account 与 Tenant，并记录 Workspace 内角色。
- Service API Token 解析会得到应用和 Workspace 作用域；应用加载路径可按 Workspace ID 与 App ID 定位应用。
- 知识库 Dataset 具有 `tenant_id`，查询实现中可见 Workspace 条件。
- 这些源码路径证明 Dify 有 Workspace 级数据归属机制，但不等于完成了对所有资源、缓存、日志、插件和后台任务的隔离审计。

### 5.2 需要验证的隔离矩阵

| 资源/入口 | 租户 A 是否可访问租户 B | 验证方法 |
|---|---|---|
| App / App API Key | 必须拒绝 | 使用 A 的 Key 请求 B 的 App |
| Conversation / Message | 必须拒绝 | 替换会话 ID、End User ID |
| Upload / Generated Files | 必须拒绝 | 替换文件 ID、下载引用 |
| Knowledge Dataset / Document / Segment | 必须拒绝 | 跨 Workspace 查询、检索和文件引用 |
| Plugin / Tool Credentials | 必须拒绝 | 检查安装列表、凭证和调用 |
| Workflow Run / Logs | 必须拒绝 | 跨租户查询运行记录和日志 |
| Cache / Vector Store | 必须隔离 | 检查键空间、集合、过滤条件和检索结果 |
| Async Worker / Scheduled Task | 必须隔离 | 检查任务载荷、重试和回调上下文 |

### 5.3 部署模型决策

在技术测试和书面许可解释完成前，不选定共享 Runtime 作为生产模式。

- **共享 Dify 实例承载多个客户 Workspace：** 技术上需通过上述矩阵；当前 LICENSE 对多租户环境有明确限制，未经书面授权不得作为可用方案。
- **每客户独立 Dify 实例：** 技术隔离更清晰，但由平台集中托管多个实例是否落入许可限制，仍须权利方书面确认。
- **客户自行部署 Dify：** 仍需核对平台连接器、管理服务、品牌和分发方式的许可条件。

外层自研租户管理不会自动豁免 Dify 的许可条件。

## 6. 私有化与完全离线部署

### 6.1 Compose 核查

Dify 提供 Docker Compose 自托管路径，服务由 API、Worker、Web、数据库、缓存、向量存储、Plugin Daemon 等组件组成。Plugin Daemon 有独立数据库配置、存储工作目录和内部认证密钥。

生产环境必须替换默认的 `PLUGIN_DAEMON_KEY`、`PLUGIN_DIFY_INNER_API_KEY` 等开发默认值，并确保调用方配置一致。调试端口不应暴露到不可信网络。

### 6.2 离线部署不能只验证镜像启动

完整离线验证至少包含：
1. 导出并校验所有必需镜像及其 digest。
2. 记录 CPU 架构、Docker Engine/Compose 版本和基础镜像。
3. 导入镜像后，在无公网环境启动全套服务。
4. 验证模型供应商、Embedding/Rerank、OCR/解析依赖的离线可用性。
5. 验证插件包及其 Python 依赖可以离线安装；不得假设 Marketplace 可在无网络环境使用。
6. 验证升级包、数据库迁移、插件版本、回滚和备份恢复。
7. 验证容器网络默认拒绝不必要的出站连接，并记录允许的目的地址。
8. 验证客户网络代理、内部镜像仓库和证书配置。

### 6.3 必须执行的离线 POC

- [ ] 固定 Compose 文件及全部镜像版本/digest。
- [ ] 构建离线镜像包和依赖包清单。
- [ ] 在断开公网的干净环境导入并启动。
- [ ] 完成一次模型调用、Workflow 执行、Tool Adapter 调用和文件处理。
- [ ] 安装一个自有插件/工具包并验证依赖安装不访问公网。
- [ ] 执行一次升级与回滚演练。
- [ ] 记录启动时间、资源占用、失败点和人工操作步骤。

## 7. 许可证结论

在核查的 Dify 源码基线中，LICENSE 声明：
- 允许商业使用，包括作为其他应用的后端服务。
- 未经 Dify 书面授权，不得使用 Dify 源码运营多租户环境。
- Dify 语境中的一个 Tenant 对应一个 Workspace。
- 使用 Dify 前端时，不得移除或修改控制台/应用中的 Logo 和版权信息；不使用其前端的场景不受该前端限制条款约束。

因此：
- **共享 SaaS + Dify 开源版：当前为许可阻断项。**
- **平台托管多个独立实例：需要书面确认，不能自行推断合规。**
- **客户独立私有化：仍需核对分发、修改、前端和服务交付方式。**
- 在书面答复前，不对外承诺共享 SaaS 的 Dify 运行模式。

这属于工程选型记录，不构成法律意见。

## 8. 阶段退出标准

以下条件全部满足后，才可以结束底座验证并进入平台数据库与身份体系设计：

- [ ] 固定 Dify 版本、commit、镜像 digest 和配置基线。
- [ ] API POC 全部通过，形成请求/响应、错误、流式和文件契约。
- [ ] Tool Gateway POC 证明所有受保护工具调用均经过平台授权。
- [ ] 跨租户隔离矩阵通过；所有未通过项有明确阻断和风险处置。
- [ ] 完全离线部署、插件安装、升级和回滚演练通过。
- [ ] Dify 权利方对目标商业部署模式给出书面许可解释。
- [ ] 形成最终 ADR：采用 Dify、限制采用 Dify，或更换底座。

**当前判定：未达到退出标准。** 本次完成的是源码/官方文档核查，不把尚未执行的本地测试标记为通过。

## 9. 官方与源码证据

- Dify 源码基线： https://github.com/langgenius/dify/tree/a2d31dac007502fa7ebdcf83dac31cfe4532b2ac
- Dify LICENSE（固定 commit）： https://github.com/langgenius/dify/blob/a2d31dac007502fa7ebdcf83dac31cfe4532b2ac/LICENSE
- Account / Tenant / TenantAccountJoin： https://github.com/langgenius/dify/blob/a2d31dac007502fa7ebdcf83dac31cfe4532b2ac/api/models/account.py
- Service API token admission： https://github.com/langgenius/dify/blob/a2d31dac007502fa7ebdcf83dac31cfe4532b2ac/api/controllers/service_api/wraps.py
- Dataset tenant ownership： https://github.com/langgenius/dify/blob/a2d31dac007502fa7ebdcf83dac31cfe4532b2ac/api/models/dataset.py
- Docker Compose： https://github.com/langgenius/dify/blob/a2d31dac007502fa7ebdcf83dac31cfe4532b2ac/docker/docker-compose.yaml
- Plugin Daemon： https://github.com/langgenius/dify-plugin-daemon
- API guide： https://docs.dify.ai/en/api-reference/guides/get-started
- Access Tokens： https://docs.dify.ai/en/self-host/use-dify/workspace/access-tokens
- Environment Variables： https://docs.dify.ai/en/self-host/deploy/configuration/environments
