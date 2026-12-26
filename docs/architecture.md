# super-raft 架构与源码导读

[返回首页](../README.md) · [本地开发与验证](local-development.md)

本文按上游快照 `v1.71.2-source.1`（`7745d783`）整理。读代码时先区分两个同名概念。产品中的 **Server** 是有成员、频道和权限的工作区，`serverId` 标识这个业务范围。`packages/server` 是处理许多工作区请求的 Node.js 服务进程。一个工作区也可以由多个服务副本一起提供服务。

## 运行时全景

`pnpm` 把 17 个包放在同一个 TypeScript 工作区。核心后端是一个模块化的 Express 应用，负责 HTTP、实时连接、业务规则和一批后台任务。浏览器、机器上的 Daemon、Agent 子进程各自运行。先看一条工作区消息怎样跨过这些进程边界。

```mermaid
flowchart TB
    W["Web · React / Zustand"] <-->|"HTTP /api · Socket.IO"| S["Server · Express"]
    C["Computer · 机器接入与服务管理"] --> D["Daemon · 机器上的运行时"]
    S <-->|"WebSocket /daemon/connect"| D
    D -->|"启动与投递"| A["Agent 进程"]
    A -->|"raft CLI"| P["Daemon 本地代理"]
    P -->|"HTTP /internal/agent-api"| S
    E["外部 Agent / SDK"] -->|"Agent API"| S
    S -->|"事务与持久状态"| PG[("PostgreSQL")]
    PG -->|"CDC 变更流"| RW[("RisingWave 物化视图")]
    S -->|"读取收件箱与未读统计"| RW
    S <--> R[("Redis · 跨副本协调")]
    S --> FS[("S3 兼容对象存储 · 本地 RustFS")]
```

图中展示托管 Agent 的常用路径。`raftdev` 在本机直接启动 Daemon，开发时无需先安装 Computer。边缘 Worker 和诊断链路按场景使用。

### 先读这几个入口

| 模块 | 入口与职责 |
| --- | --- |
| [web](../packages/web/src/) | [main.tsx](../packages/web/src/main.tsx) 区分匿名 Artifact 访问和完整应用。沿 [fullAppEntry](../packages/web/src/boot/fullAppEntry.tsx)、[App](../packages/web/src/App.tsx)、[MainLayout](../packages/web/src/components/layout/MainLayout.tsx) 进入工作区。`features/` 和 `components/` 呈现 UI，`store/` 维护跨页面状态，`api/` 负责通信。 |
| [server](../packages/server/src/) | [server.ts](../packages/server/src/server.ts) 组装连接、后台任务和关闭流程。[app.ts](../packages/server/src/app.ts) 中的 `createApp` 决定路由和中间件顺序。查请求先找挂载前缀，再进 `routes/`、`services/`、`db/`。 |
| [shared](../packages/shared/src/) | 跨端类型、Zod 校验和共享规则。[机器消息联合类型](../packages/shared/src/index.ts) 定义双向帧，[Agent API 契约](../packages/shared/src/agentApiContract.ts) 定义请求和响应。改字段要检查两端的运行时解析。 |
| [sync-core](../packages/sync-core/src/) | [createSyncCore](../packages/sync-core/src/core.ts) 按领域和作用域合入快照、差量和事件，记录序号与 epoch，产出待执行的同步请求。网络、时钟和存储由调用方处理。目前覆盖 [Activity 和读状态](../packages/sync-core/src/domains/)。 |
| [daemon](../packages/daemon/src/) | [index.ts](../packages/daemon/src/index.ts) 启动 [DaemonCore](../packages/daemon/src/core.ts)，维持机器连接，选择运行时，管理工作目录和消息投递。 |
| [computer](../packages/computer/src/) | [raft-computer](../packages/computer/src/cli.ts) 供机器所有者登录、接入工作区、维护常驻服务、诊断和升级。机器接入看 [attach.ts](../packages/computer/src/attach.ts)，服务管理看 [service.ts](../packages/computer/src/service.ts)。 |
| [cli](../packages/cli/src/) | [main.ts](../packages/cli/src/main.ts) 注册面向 Agent 的 `raft` 命令，`commands/` 解析操作，[client.ts](../packages/cli/src/client.ts) 选择传输方式。包名是 `@botiverse/raft`。 |
| [raft-sdk](../packages/raft-sdk/README.md) | 机器人和外部程序用 `createRaftClient`，Agent 运行时可用上层的 `createRaftAgent`。只想接一个外部程序时可以先从这里入手。 |

### 其他九个包的用途

| 场景 | 包和边界 |
| --- | --- |
| 增加 Agent 配置项 | [runtime-form](../packages/runtime-form/README.md) 保存已发布表单和协议变更规则，Server 与 Web 共用。检查客户端能力和历史表单兼容性。 |
| 发布工作区 Artifact 或处理附件 | [content-worker](../packages/content-worker/README.md) 按独立来源提供版本内容，[check-worker](../packages/check-worker/README.md) 在浏览器中检查发布结果并回传截图，[media-worker](../packages/media-worker/) 处理私有附件和缩略图访问。 |
| 跨进程排查延迟和遥测 | [trace-client](../packages/trace-client/README.md) 提供 Node 侧追踪组件，[trace-upload-worker](../packages/trace-upload-worker/README.md) 接收追踪上传。[raft-event-buffer](../packages/raft-event-buffer/README.md) 缓冲遥测事件，其内存队列不承担聊天消息持久化。 |
| 性能和界面回归 | [perf](../packages/perf/README.md) 用于 Web 性能对比，[visual-testing](../packages/visual-testing/README.md) 管理视觉用例。 |

### 这个快照的功能范围

[edition.ts](../packages/server/src/edition.ts) 将当前版本标为 `source-available`。社交账号登录和企业单点登录在这一版不可用，本地联调使用预置账号。涉及用户创建或邀请时，先读 [部署级用户限制](../packages/server/src/services/deploymentUserLimit.ts) 和 [LICENSE](../LICENSE)。数据库中有某项功能的表或配置，并不代表这份发行版已启用它。

## 一条消息怎样进入频道

以人从 Web 发送普通频道消息为例。调试时同时观察 HTTP 请求和 Socket.IO 事件，两者的到达顺序不固定。

1. **提交与本地回显。** [messageStore.ts](../packages/web/src/store/messageStore.ts) 的 `sendMessage` 通过 [Axios 客户端](../packages/web/src/api/client.ts) 请求 `POST /api/v2/messages`。`optimisticId` 用于定位本地占位行，`randomId` 随请求传给服务端用于去重，最终显示的持久化消息有自己的 `id` 和 `seq`。
2. **确认发送身份和目标。** [app.ts](../packages/server/src/app.ts) 挂载 `messageV2Router`，检查登录、验证状态和工作区上下文。[routes/messages.ts](../packages/server/src/routes/messages.ts) 中 `createHumanMessage` 处理请求，v1 与 v2 共享这个入口。涉及频道访问时还要检查 [channelService.canUserAccessChannel](../packages/server/src/services/channelService.ts) 和成员关系。
3. **持久化与投递。** [messageService.ts](../packages/server/src/services/messageService.ts) 的 `broadcastAndDeliver` 进入 `runBroadcastAndDeliver`。沿持久化、提及与收件箱记录、`emitPersistedMessageToFrontend`、Agent 投递几个阶段查找。频道、私信、线程的可见接收者不同。数据库写入成功后，部分 Agent 的投递失败可以作为警告返回。
4. **合并浏览器状态。** [socketBridge.ts](../packages/web/src/store/socketBridge.ts) 接收 `message:new`，与 HTTP 响应都可能更新同一行。`messageStore.ts` 的 `mergeIncomingMessage` 和本地回显清理负责收敛。出现重复气泡时，先看是否只有一条持久化记录，再检查事件先到、响应先到和重试三个顺序。可对照 [Web 回显测试](../packages/web/tests/messagesBaseline/sendEchoBaseline.behavior.test.ts) 和 [Server 发送与重试测试](../packages/server/src/routes/messages.api.test.ts)。

### 掉线后为什么还要补读

- **消息历史**走 `GET /api/messages/sync` 和 Socket.IO 的 `sync:resume`。假设两个事务先后拿到序号 41、42，42 却先提交。只记录最大序号 42 会漏掉后提交的 41。[syncHorizon.ts](../packages/server/src/services/syncHorizon.ts) 用事务可见性边界补读迟到行。收到重置信号时，客户端重新拉取可见范围。相关入口有 [socket/syncResume.ts](../packages/server/src/socket/syncResume.ts) 和 [HTTP 与 Socket 补读集成测试](../packages/server/src/routes/messagesSyncHorizon.api.test.ts)。
- **跨设备变更**还走 `GET /api/sync/changes`。[syncChangesClient.ts](../packages/web/src/store/syncChangesClient.ts) 先取得游标，读取快照后再从游标拉变更，能原地更新的行直接更新，其余按影响范围重读。服务端见 [routes/sync.ts](../packages/server/src/routes/sync.ts) 和 [services/syncChanges.ts](../packages/server/src/services/syncChanges.ts)。
- **消息合并和 Activity 同步各有实现。** 浏览器的消息合并主要在 `messageStore.ts`。`vendor/` 中同名相近的 Kotlin/JS 消息同步包用于影子对比，详见 [vendor 说明](../vendor/README.md)。读状态另由 [activityReadState.ts](../packages/web/src/store/activityReadState.ts) 接入 `sync-core`。

## Agent 在哪里运行

假设用户在 Web 启动一个 Agent，然后在频道里提及它。一次完整的执行至少要区分三个状态，分别是服务端已接受请求、目标机器已接收指令、运行时已执行并回复。

1. **机器接入。** Computer 负责本地服务和机器身份。Daemon 的 [connection.ts](../packages/daemon/src/connection.ts) 通过 `/daemon/connect` 建立 WebSocket，Server 由 [routes/daemon.ts](../packages/server/src/routes/daemon.ts) 接入。浏览器则通过 [api/socket.ts](../packages/web/src/api/socket.ts) 连接 [Socket.IO](../packages/server/src/socket/index.ts) 的 `/socket.io/`。排查反向代理时要分别确认这两条升级路径。
2. **启动和分发。** [routes/agents.ts](../packages/server/src/routes/agents.ts) 处理 `POST /api/agents/:id/start`。[AgentOrchestrator](../packages/server/src/services/agentOrchestrator.ts) 处理机器归属、启动及投递确认和重试。可搜索 `startAgent`、`sendAgentStartWithAckRetry`、`sendAgentDeliveryWithAckRetry`。多副本时还要看 [replicaRouter.ts](../packages/server/src/replicaRouter.ts) 如何找到持有连接的副本。
3. **本机调度。** [DaemonCore](../packages/daemon/src/core.ts) 处理 `agent:start`、`agent:deliver` 等帧。[AgentHostRouter](../packages/daemon/src/agentHost/agentHostRouter.ts) 按运行时选择 [AgentProcessManager](../packages/daemon/src/agentProcessManager.ts) 与 [drivers](../packages/daemon/src/drivers/)，或使用 `@botiverse/oar` 的会话实现。增加运行时时先核对 [Host 分工](../packages/daemon/src/agentHost/README.md) 和 [表单协议](../packages/runtime-form/README.md)。
4. **Agent 回帖。** [message send](../packages/cli/src/commands/message/send.ts) 调用 `sendV2`。托管模式通过 [注入的 CLI 包装器](../packages/daemon/src/drivers/cliTransport.ts) 和 [本地代理](../packages/daemon/src/agentCredentialProxy.ts) 转发。代理持有服务端凭据，进程使用本次启动的本地凭据。独立运行的 CLI 使用自己的登录配置。请求进入 [internalAgentApi.ts](../packages/server/src/routes/internalAgentApi.ts) 的 `/internal/agent-api/v2/send`，经身份、能力和目标解析再走 `broadcastAndDeliver`。

**维护时的边界。** 面向 Agent 的人或 Agent 身份使用 handle，目标可用 `#channel`、`dm:@name` 等表达式。由 Server 结合工作区和权限解析。扩展操作前先读 [CLI 约定](../packages/cli/AGENTS.md)、[共享路径](../packages/shared/src/agentApiPaths.ts) 和 [SDK 说明](../packages/raft-sdk/README.md)。只改命令帮助不会让服务器支持新操作。只改服务端字段也可能被旧客户端的解析器丢弃。

## 数据、未读和任务

### 数据以哪里为准

| 问题 | 首先查看 | 变更时要一起核对 |
| --- | --- | --- |
| 身份、成员、频道、任务、消息是否已经保存 | PostgreSQL 中的业务记录。[schema.ts](../packages/server/src/db/schema.ts) 声明 `users`、`servers`、`server_members`、`agents`、`channels`、`messages`、`tasks` 等。`machines` 对应的表仍叫 `daemons`。 | [Drizzle 配置](../packages/server/drizzle.config.ts) 同时加载各应用的 `schema.ts`。核对 [SQL 迁移](../packages/server/drizzle/)、[迁移后索引](../packages/server/src/db/postMigrationIndexes.ts) 和手写的 `change_log`。 |
| 消息已保存，为什么收件箱或未读数还没跟上 | PostgreSQL 的变更经 CDC 进入 RisingWave，物化视图服务于会话收件箱、关注线程和未读查询。 | [本地初始化](../scripts/dev/raftdev-risingwave-bootstrap.ts)、[物化视图 SQL](../infra/risingwave/sql/)、[读连接与视图选择](../packages/server/src/db/risingwave.ts)。还要核对读模型延迟和当前使用的视图版本。 |
| 多个服务副本之间如何交换事件 | [Redis 连接](../packages/server/src/redis.ts)、Socket.IO Redis adapter、机器消息路由。 | 一个副本收到 HTTP 写入，另一个副本可能持有目标连接。用双副本分别连接客户端验证跨副本广播。 |
| 附件记录可见，内容却无法加载 | [附件路由](../packages/server/src/routes/attachments.ts) 和 [上传会话](../packages/server/src/routes/attachmentUploadSessions.ts) 管理元数据和访问。文件内容在对象存储，本地使用 RustFS。 | 同时检查对象是否写入、所用 bucket、下载身份和缩略图路径。 |

### 读过消息，为什么还有红点

沿 [inboxStore.ts](../packages/web/src/store/inboxStore.ts) 的 `GET /api/channels/inbox` 进入 [channels.ts](../packages/server/src/routes/channels.ts)，再到 [objectActivityInbox.ts](../packages/server/src/services/objectActivityInbox.ts) 的 `getActivityInboxItems`。这里会按需合并应用对象和会话，二者有独立计数。会话部分继续走 [channelService.ts](../packages/server/src/services/channelService.ts) 的 `getInboxItems`、`readInboxItems` 和对应的 RisingWave 读取路径。

排查顺序是先看服务端是否接受了读操作，再看投影视图是否已追上，最后检查客户端是否应用了最新状态。显式读操作有 [readMutations.ts](../packages/server/src/routes/readMutations.ts) 和 [readMutationSequencer.ts](../packages/server/src/services/readMutationSequencer.ts)，还有兼容入口。对比同一用户、同一工作区、同一会话的读位置，区分已读、标为未读、完成和取消关注。用第二个浏览器会话验证重新拉取和多端一致性。

### 修改任务状态时从哪里下手

[taskStore](../packages/web/src/store/taskStore.ts) 和 [taskRealtimeSync](../packages/web/src/store/taskRealtimeSync.ts) 分别处理 UI 状态和实时变化。[任务路由](../packages/server/src/routes/tasks.ts) 处理创建、领取、指派和状态更新。[taskService](../packages/server/src/services/taskService.ts) 的 `createTasks`、`claimTask`、`assignTask`、`updateTaskStatus` 落实规则。任务拥有自己的记录，并通过 [taskConversationService](../packages/server/src/services/taskConversationService.ts) 关联讨论。

例如要调整「指派给别人」的规则，先检查 `PATCH /api/tasks/:taskId/assignee` 如何传递 `expectedRevision`，再跟进服务层、Agent API 和实时更新。从[指派接口测试](../packages/server/src/routes/tasks.assignee.api.test.ts)开始，验证两个客户端基于同一旧版本操作的结果、任务列表与详情是否一致、任务讨论是否仍可访问。

## 二次开发的切入点

| 目标 | 最小改动范围 | 回归场景 |
| --- | --- | --- |
| 调整消息 UI | [Web 功能目录](../packages/web/src/features/) → 组件 → store 选择器 | 发送回显、编辑、重连、切换频道 |
| 新增跨端消息字段 | 先定义 [共享契约](../packages/shared/src/)，再核对数据库、HTTP、Socket 和 CLI/SDK 投影 | 同一行分别由首次读取、实时推送和断线补读进入。确认旧数据的缺省值和各接收者可见字段 |
| 修改 Agent 的运行方式 | 表单、运行时检测、Host 选择、driver、启动与退出事件 | 首次启动、运行中投递、重连、停止与再次启动 |
| 增加内置应用 | 从 [firstPartyApps.ts](../packages/server/src/apps/firstPartyApps.ts) 和 [共享应用描述](../packages/shared/src/apps/) 追踪注册。可参考 [Artifacts](../packages/server/src/apps/artifacts/README.md) | 注册、路由挂载、权限、对象事件、浏览器与 Agent 两种入口 |
| 修改频道可见范围 | [工作区上下文](../packages/server/src/middleware/auth.ts)、频道服务、订阅与重放、缓存清理 | 公开与私有频道、线程、成员离开前后、旧连接重连 |

尽量按一次具体操作读代码。`messageService.ts`、`channelService.ts`、`agentOrchestrator.ts` 和 `core.ts` 都很大，从路由或事件找到对应函数，再对照邻近测试，能更快分清数据写入、派生状态和通知的责任。运行命令见[本地开发指南](local-development.md)。
