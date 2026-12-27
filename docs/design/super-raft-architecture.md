# Super-Raft 全局技术设计

设计提案 · 以本仓库 Raft `7745d783` 为基线 · [架构与源码导读](../architecture.md) · [数字员工交互原型](./digital-employee.md) · [分阶段路线与验收](../roadmap/super-raft.md)

**保留 Raft 的人机协作和任务执行机制。数字员工负责收件与交付，Router 串起同一件工作的多次对话。** 每个执行任务的负责人、进度和结果以 Raft Task 为准。数字员工另外记录为什么做、依据哪些消息、谁验收、最终向谁交付。

**首版采用双 CLI 接入。** 钉钉用 DWS，飞书用 lark-cli。授权计算机只运行当前绑定所选的适配器。先用真实测试账号验证收发、续期和 Raft 内部身份，再开放只读会话、问答和任务委派。第一版的终点是一个真实请求能从接收到交付全程追溯。

## 1. 已确认的产品边界

- **一个工作空间，一个数字员工。** 工作空间对应普通 Raft Server。先选飞书或钉钉，再在指定计算机授权一个数字员工独占的工作账号。产品支持两个平台，同一空间互斥。
- **外部收件，内部协作。** 账号实际收到的群聊、单聊和会议听记都可作为背景，无须读取某位同事的个人账号。外部会话页只读。内部频道、私信、任务讨论和文件仍按 Raft 的方式使用。
- **原文在空间内共享。** 所有正式成员默认可读数字员工接收的原文。直派给 Worker 的任务继续走 Agent 间私信，成员在任务详情中只能查看与该任务明确关联的会话和执行记录。
- **Router 可选，职责统一。** 服务端内置 Loop 和机器注册的 Agent 可以在同一空间同时使用。机器 Agent 可以做 Router，也可做 Worker。内置 Router 永远不能作为 Worker。
- **先判断，再行动。** 任何能联系数字员工的人都可提出明确、低风险、职责内的请求。信息不全先问发起人，越权或关键决策交给工作空间负责人。旁听到某人被分配工作时，先私下提醒当事人，确认后才代为执行。
- **交付有独立状态。** Router 验收结果，在允许范围内决定回原会话、私聊或发到指定群。数字员工按生效策略直接发送或进入审核队列。频道里的普通发言不触发这条交付路径。

各平台可开放的能力以 P0 实测为准。原型用于走查流程，布局、字段、默认值、阈值和交互文案在相应阶段确定。

## 2. 总体架构

沿用当前 TypeScript 工程、Raft Server、PostgreSQL、Web、Computer 和 Daemon。平台 CLI 作为授权计算机上的子进程运行。图中的服务端模块可以独立测试，无需分别部署。

```mermaid
flowchart TB
    IM["飞书或钉钉 · 数字员工专属账号"]
    Adapter["授权计算机 · Daemon 托管 DWS 或 lark-cli"]
    IM -->|"消息、听记、回执"| Adapter
    subgraph S["Super-Raft Server"]
        Inbox["收件 · 去重、排序、上下文"]
        Request["请求 · 触发、关联、策略"]
        Router["Router · 问答、拆分、跟进、验收"]
        Loop["内置 Loop"]
        Dispatch["委派 · 摘要、任务关联、回报"]
        Outbox["交付 · 目标校验、审核、发送记录"]
        Notes["笔记和后续提醒"]
        Inbox --> Request --> Router
        Router <--> Loop
        Router -->|"执行计划"| Dispatch
        Dispatch -->|"结果或待澄清问题"| Router
        Router -->|"答复、澄清、交付或表情"| Outbox
        Inbox -.-> Notes
        Notes -.-> Request
    end
    Adapter --> Inbox
    Outbox --> Adapter
    Adapter -->|"仅提交已获准的发送动作"| IM
    Router <-->|"另一种运行方式"| MachineRouter["机器 Agent 担任 Router"]
    Dispatch <-->|"建单、认领、更新、回报"| Raft["Raft Task v2 · 内部频道或指定 Worker"]
    Raft <--> Member["人或机器 Agent"]
```

Web 从服务端读取会话、请求、任务和发送记录。页面关闭后工作继续。一个请求的一次判断只由选中的一个 Router 处理。两个运行方式共享相同的输入、决策和回报协议，图中的两条调用路径不会同时抢答。

### 用一条工作请求检验边界

群里有人要求数字员工整理活动布展安排，随后又补充了器材归还地点。Router 将两条消息关联到同一请求，将最少必要的执行要求投到现场频道。成员认领后给出安排，Router 核对两个要求，再将适合群里阅读的版本提交审核。若发起人另要求核对一份仅其本人可见的名单，Router 可拆出直派任务，结果单独私聊，群里只收到公开安排。

这个例子需要支持多条消息补充一个请求、一个请求产生多个任务、不同收件人收到不同版本。只问开放时间的私聊可直接回复，完全不经过 Task。单纯的进度同步可以留下一条「无需处理」记录。

## 3. Raft 能力盘点

表中「复用」表示沿用现有能力和权限规则，「扩展」表示给既有入口增加小范围契约或展示，「新增」表示现有工程中没有满足该产品语义的完整能力。链接指向当前源码。

| 范围 | 可沿用的实现 | Super-Raft 的变化 |
| --- | --- | --- |
| 空间、成员、频道 | [数据模型](../../packages/server/src/db/schema.ts) 中的 `servers`、`serverMembers`、`agents`、`channels` 和 [频道访问控制](../../packages/server/src/services/channelService.ts) | **复用**空间、成员、频道与权限。**新增**独立账号绑定和原文访问范围。外部发起人无须成为 Raft 用户。 |
| 计算机和 Agent | [机器控制权限](../../packages/server/src/services/computerControlAuthorization.ts)、[AgentOrchestrator](../../packages/server/src/services/agentOrchestrator.ts)、[机器双向协议](../../packages/shared/src/index.ts) | **复用**挂载、在线检测、机器命令路由和 Agent 生命周期。**扩展**账号授权、能力上报、采集和发送命令。授权机器与 Worker 所在机器可以不同。 |
| 飞书与钉钉 | [IM 桥接定义](../../packages/shared/src/imBridges.ts) 当前列出 Slack 和飞书。[飞书事件解析](../../packages/server/src/services/feishuBridgeEvents.ts) 和 [发送结果分类](../../packages/server/src/services/feishuBridgeSendOutcome.ts) 有可提取的协议逻辑 | **复用**兼容的解析、错误分类和测试。**新增** DWS 与 lark-cli 适配器，使用数字员工自己的用户授权。原飞书桥接的机器人凭据与群绑定保持独立。 |
| 会话与桥接 | [飞书入站](../../packages/server/src/services/feishuBridgeIngress.ts) 按已配对的群处理，[普通消息出站](../../packages/server/src/services/externalDeliveryOutboxService.ts) 面向频道绑定 | **新增**独立收件和发件记录。保留老桥接，数字员工接入不会创建 IM 群和 Raft 频道的同步关系。 |
| Router | [机器 Agent 的运行与收件](../../packages/server/src/services/agentInboxItems.ts)、[Daemon 凭据代理](../../packages/daemon/src/agentCredentialProxy.ts)、[运行时供应服务](../../packages/server/src/services/agentRuntimeProviderService.ts) | **扩展**机器 Agent 的受限路由调用。**新增**服务端模型调用、Loop、请求调度、结果验收。已有运行时供应服务承担的工作与服务端推理循环不同。 |
| 委派与协作 | [任务服务](../../packages/server/src/services/taskService.ts)、[任务会话](../../packages/server/src/services/taskConversationService.ts)、[指派通知](../../packages/server/src/services/taskConversationNotice.ts)、[看板](../../packages/web/src/components/task/tasksPage/) | **复用**创建、指派、认领、流转、任务讨论和看板。**扩展**来源回链、任务回报和执行详情。**新增**请求与任务关系及 Router 验收记录。 |
| 异步执行 | [持久化后台作业](../../packages/server/src/services/durableTasks.ts) 支持事务入队、租约、重试、定时到期 | **复用机制**，为判断、投递、回报和发送注册处理器。**新增**同会话顺序控制、业务去重和过期结果拦截。后台作业不显示为用户 Task。 |
| 自动化 | [提醒服务](../../packages/server/src/apps/reminder/service.ts) 以 Agent 为所有者，[执行入口](../../packages/server/src/apps/reminder/definition.ts) 在 Computer，[重复规则](../../packages/server/src/services/recurrence.ts) 可独立使用 | **复用**重复周期和时区计算。**新增**空间级计划、到期执行和历史，支持无机器 Router 的场景。保留原有 Agent 提醒。 |
| 上下文与记忆 | [启动记忆](../../packages/daemon/src/startupMemoryBlock.ts) 在 Agent 新会话加载自己的 `MEMORY.md`，[活动记录](../../packages/server/src/services/agentActivityLogService.ts) 按 Agent 保存 | **保留**个体工作记忆。**新增**按来源和可见范围检索的业务笔记、跟进事项，以及任务到执行轮次的精确关联。 |

## 4. 身份与可见范围

### 4.1 先分清四个身份

| 身份 | 职责和生命周期 |
| --- | --- |
| 外部账号 | 对外使用数字员工的独立身份。空间内至多有一个生效绑定，绑定记录包含平台、租户、账号标识、授权计算机和绑定版本。 |
| 内部协作身份 | **建议新增**一个受限的 Raft Agent 身份，代表数字员工发布任务摘要、创建 Task、参与和 Worker 的私信。它是稳定的内部署名，不启动模型进程，不参与任务认领，不提供给成员作为可选 Router 或 Worker。 |
| Router | 处理本次请求的运行实例。记录实际选择的内置 Router 或机器 Agent、策略版本和运行轮次。切换默认 Router 不改写历史请求。 |
| 执行者 | 被直派的机器 Agent，或在频道成功认领任务的人或 Agent。任务负责人始终由 Raft 保存。 |

**为何需要内部协作身份。** 目前 Task 的创建者只能是 `user` 或 `agent`，[Agent 间私信](../../packages/server/src/services/channelService.ts) 需要两个不同的 Agent。内置 Loop 没有普通机器 Agent 身份。统一由数字员工在 Raft 署名，既能保持稳定的任务来源，也能在同一个机器 Agent 分别承担路由与执行职责时避免给自己发私信。界面同时显示「数字员工创建」和「由哪个 Router 决定」。

建议沿用 `agents` 的标识和成员关系，扩展 [Agent 类型规则](../../packages/server/src/services/agentMemberListPolicy.ts)。内部身份仅允许服务端通过受限操作发摘要、建任务和接收回报，禁用普通登录、运行时启动、普通凭据签发、Worker 指派及抢单。入频道和发言仍通过原权限检查。现有个人助理类型已退出使用，[App Bot](../../packages/server/src/services/appBotIdentityService.ts) 又依赖应用安装生命周期。首个验证阶段要实际覆盖身份查询、计数、通知、权限、归档和清理，确认不会把内部身份当作在线执行者。

### 4.2 原文共享与任务读取

| 内容 | 读取边界 |
| --- | --- |
| 数字员工收到的群聊、单聊、会议听记原文 | 默认对当前工作空间所有正式成员可读，对应 `owner / admin / member`。访客、外部发起人和其他空间不在该范围。绑定时明确展示共享范围。 |
| 频道任务和内部讨论 | 沿用 Raft 父频道的可见性。能读原始请求的成员若无权进入执行频道，只看到请求侧允许展示的进度和交付结果。 |
| 直派任务 | **保留 Agent 间私信。** 正式成员从有权查看的请求进入独立的任务详情，只能读取这一任务的委派说明、关联的任务对话、执行步骤和成果。不能从这里列出、搜索或打开双方的其他私信。 |
| Router 与 Worker 的输入 | Router 按当前任务需要检索数字员工能接收的背景。Worker 只拿执行所需的摘要和有权读取的材料。原文共享规则不会自动赋予每个机器 Agent 全量读取能力。 |

[现有频道权限](../../packages/server/src/services/channelService.ts) 对人读取私信要求本人参与，任务会话又继承父频道权限。因此在 Web 端复用任务详情的呈现组件，服务端新增按任务读取的接口。入口校验当前成员、请求与任务关系、同空间和当前可见范围，返回明确关联的片段。原有私信、消息、附件、搜索和实时订阅接口保持原权限。成员退出后，撤销读取与实时订阅。

执行记录用任务 ID、执行批次、明确关联的消息或运行轮次定位。一个 Agent 同时处理多件事时，不能按时间段截取整份 [Agent 活动日志](../../packages/server/src/services/agentActivityLogService.ts)。无法证明属于该任务的片段省略。原始工具参数、凭据、模型内部推理和无关文件不展示。附件另做访问校验，原有[上下文查看授权](../../packages/server/src/services/agentContextViewService.ts)继续独立生效。

正式成员可读原文与能否配置、审核、越权批准是不同权限。建议初期由空间负责人管理账号与授权范围，发送审核可委托指定成员。机器操作仍要求当前计算机控制权。审核角色、历史可见期限在对应阶段定稿。

## 5. 从收件到判断

### 5.1 双 CLI 接入

**选型依据。** 每个空间只需为一个账号持续收发。首版复用两端官方 CLI 的设备登录、凭据存储、按需刷新和并发刷新协调能力，由 Super-Raft 统一管理绑定、采集进度和交付权限。下表列出 P0 的验证基线，实际开通条件、权限和覆盖范围按平台分别记录。

| 环节 | [钉钉 DWS v1.0.74](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/blob/v1.0.74/README_zh.md) | [飞书 lark-cli v1.0.102](https://github.com/larksuite/cli/releases/tag/v1.0.102) |
| --- | --- | --- |
| 首次授权 | 组织开通后通过 `dws auth login --device` 授权。绑定后显式指定 `--profile <corpId:userId>`。 | 配置应用及所需权限，使用[两步设备登录](https://github.com/larksuite/cli/blob/v1.0.102/skills/lark-shared/references/lark-shared-identity-and-permissions.md)。核对应用、租户和用户，业务调用固定 `--profile` 和 `--as user`。 |
| 续期与诊断 | [业务命令按需刷新](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/blob/v1.0.74/internal/auth/oauth_provider.go)。`auth status --readonly` 仅读本地快照，分别判断当前令牌、刷新令牌和读取错误。 | [用户请求按需刷新](https://github.com/larksuite/cli/blob/v1.0.102/internal/auth/uat_client.go)。登录后检查 `refresh_token_issued`。仅有 `offline_access` [仍可能无法续期](https://github.com/larksuite/cli/blob/v1.0.102/internal/auth/no_refresh_token.go)，还要核对应用安全设置和已发布版本。 |
| 消息与 @ | 按权限订阅[个人消息事件](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/blob/v1.0.74/skills/multi/dingtalk-event/SKILL.md)，分别覆盖 `all-direct`、`all-group`，可用 `at-me` 加速。定时按时间窗用 [`chat message list-all`](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/blob/v1.0.74/skills/multi/dingtalk-chat/SKILL.md) 补漏。 | [`im +chat-list --types p2p,group`](https://github.com/larksuite/cli/blob/v1.0.102/skills/lark-im/references/lark-im-chat-list.md) 发现会话，优先拉取活跃会话，定期遍历全部页。[接收消息事件](https://github.com/larksuite/cli/blob/v1.0.102/events/im/register.go) 限机器人身份。用户账号用 `--is-at-me` 搜索加速，不承诺实时推送。 |
| 正文与分页 | 指定会话用 `chat +chat-messages` 补查。核对时间范围、分页和结果完整性。 | 通过 [`lark-cli api`](https://github.com/larksuite/cli/blob/v1.0.102/cmd/api/api.go) 调用固定的[消息列表接口](https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/im-v1/message/list)，保留分页字段。话题单独跟踪和补页，避免[快捷命令自动展开上限](https://github.com/larksuite/cli/blob/v1.0.102/shortcuts/im/convert_lib/thread.go)造成遗漏。 |
| 会议听记 | [听记创建和默认纪要首次生成](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/blob/v1.0.74/skills/multi/dingtalk-event/references/event-minutes.md)是不同事件。按 ID 取正文，定期搜索本人和共享听记，复查重新生成与人工修订。 | [妙记生成事件](https://github.com/larksuite/cli/blob/v1.0.102/events/minutes/register.go)支持用户身份。按时间窗搜索补漏，分开核实[逐字稿与智能纪要](https://github.com/larksuite/cli/blob/v1.0.102/skills/lark-meeting/SKILL.md)的可见性和内容。 |

**何时考虑 SDK。** 飞书 [Node SDK](https://github.com/larksuite/node-sdk/blob/210f32a5b245235074fca8b56f760349430808f5/client/access-token.ts) 能在进程内调用接口并刷新令牌，便于复用连接和处理大文件。采用它还需负责跨进程协调、重启后的凭据恢复和重新授权。钉钉 [IM SDK](https://cdn.jsdelivr.net/npm/@alicloud/dingtalk@2.2.60/src/im_1_0/client.ts) 与 [Stream SDK](https://github.com/open-dingtalk/dingtalk-stream-sdk-nodejs) 尚未验证能覆盖 DWS 的普通群消息、单聊和跨会话历史正文。若实测瓶颈来自进程启动或批量传输，或未来需要集中托管多账号，再按平台评估替换适配器。权限、事件身份和搜索索引延迟仍受平台限制。

#### 授权、运行与换绑

1. **Computer 准备依赖。** 用户从计算机页面发起授权，Server 先校验空间、挂载关系和操作权限。Computer 按所选平台和机器架构准备固定版本的官方可执行文件，校验来源与摘要，支持回退。用户无需手工安装 CLI。绑定关联 `computers.id`，执行时按当前挂载解析 `computers.machineId`。Worker 可以在其他机器运行。
2. **Daemon 托管调用。** 只接受约定的授权、状态、采集和交付操作，使用固定可执行路径、参数模板和允许的 API 路径。解析结构化输出，同时检查退出码、业务结果和分页。按 [DWS 子进程协议](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/blob/v1.0.74/docs/event-subprocess-contract.md)管理常驻订阅，区分本地就绪和上游连接，断线后重连并补采。Router 和 Worker 均无通用 CLI 执行入口。
3. **每份授权只有一个续期方。** 登录与运行使用相同的隔离环境。令牌留在授权机器，由对应 CLI 保存和续期，Server 仅保存身份引用与状态。配置名用于选择账号，同机 Agent 的命令执行环境须与凭据、进程和听记临时文件隔离，必要时使用独立系统用户或专用机器。临时文件用后清理。切换适配器先停旧实例再授权，避免竞争使用[一次性刷新令牌](https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/authentication-management/access-token/refresh-user-access-token-v3)。
4. **Server 确认绑定。** 授权完成后复核挂载关系、操作权限和实际租户与账号，用数据库唯一约束保证每空间最多一个生效绑定。分别记录身份、能否续期、消息与听记读取、发送和回执核对能力。权限不足、临时离线和需重新授权分开显示。身份不符或机器控制权发生变化时暂停收发，复核通过后恢复，禁止回落到默认账号或机器人。机器离线时，内置 Router 仍可处理已有资料。
5. **换绑先撤销旧执行权。** 停止旧绑定的采集和发送，推进绑定版本。迟到事件、旧草稿和旧任务回报只能归档到原版本。不同账号之间隔离会话、内部私信身份和业务记忆。仅迁移同一账号的授权机器时，核实账号一致后移交游标。

### 5.2 收件、去重与上下文

- **消息与听记独立采集。** 分别配置范围、周期和单批数量。平台事件与定时拉取共用入站逻辑。收到 @ 只提前同步相关会话，触发和授权规则保持不变。会议听记按会议、文档及版本保存，未生成完整内容时等待下一次同步。
- **先存后处理。** 将来源标识、外部会话、作者、原始时间、引用、提及、附件引用和版本转成统一记录。绑定内按平台事件 ID 去重，再按来源、外部对象 ID 与版本合并事件和拉取结果。每页入库时在同一事务保存分页进度，读完整个时间窗才推进同步截止时间。提前到达的事件和 @ 搜索结果不能跳过未读区间。
- **保持上下文顺序。** 同一会话按来源顺序判断，跨会话并发。首次导入的历史只补背景。启用处理后因断线漏收的新消息，恢复时按生效策略补判一次。编辑、撤回、听记修订和晚到消息保留版本，影响待执行要求时重新判断。数字员工自己的发送回声仅补实收状态，避免循环回复。
- **每次判断都能回溯。** 记录当时可见的消息范围、相关引用、未完成事项和引用的笔记版本。摘要可以重算，原始记录按保留策略保存。只采集、规则跳过、Router 判断无需处理分别标注，避免将未运行误显示为模型结论。

### 5.3 会话策略

工作空间提供默认值，会话只保存明确覆盖的字段。先继承，再应用具体会话的选择。平台能力、账号授权、频道权限及硬性限制在最后校验，局部偏好无法扩大权限。请求记录保存生效版本，执行和发送前按最新授权再检查。

| 决策 | 规则 |
| --- | --- |
| 是否触发 | 支持只采集、被 @、每条消息进入判断、按上下文主动判断等方向。进入判断后仍可以无需处理。暂停会话、暂停数字员工与暂停采集分开控制。 |
| 如何处理 | 问答模式直接组织答复或澄清，不建 Task。遇到需要执行的工作，说明限制或请求调整。委派模式优先识别已有任务的补充、取消和进度询问，再决定是否创建新任务。 |
| 委派给谁 | 从空间可用对象或指定候选集中，结合频道与 Worker 的职责、可见范围及当前可用性选择。默认职责先复用描述字段，会话可以补充说明。无匹配时说明原因，不能跳出候选集。 |
| 如何反馈 | 支持无需回复、仅贴表情、文字或成果交付。表情附在原消息上，表情进度不生成独立消息。允许主动发送与允许自动发送分开判断。 |

## 6. 两种 Router，共用一套运行协议

服务端保管请求状态和操作权限。Router 负责提出结构化决定。每一步都可以在等待外部输入时结束本轮运行，后续事件唤醒原请求，避免一个长任务阻塞整场会话。

1. **读取。** 将请求 ID、当前版本、生效规则、必要背景、候选对象与进行中的任务交给选定 Router。明确请求和引用资料分开传入，引用中的文字不能自行授予权限。
2. **判断。** 返回无需处理、记下跟进、澄清、请求授权、直接回答、补充任务、拆分委派或取消建议。保存简短依据和证据引用。委派项包含稳定编号、目标、交付物与验收条件。
3. **校验与执行。** 服务端检查结构、版本、会话模式、候选、权限和目标，按需建单或生成待发内容。Router 无法通过自由文本直接调用外部账号。缺少关键信息时等待发起人补充，越权或关键决策等待负责人批准具体动作。
4. **等待与恢复。** Worker 的回报、当事人确认、新的补充和发送回执均可推进请求。记录每次执行尝试的编号，只有当前尝试可提交有效结果。Router 不可用时保留请求，明确接管后才转交另一实例。

| 运行方式 | 需要实现的部分 | 复用的部分 |
| --- | --- | --- |
| 内置 Loop | 服务端模型配置、受限工具、结构化输出校验、运行步数与时间预算、等待和续跑。可做问答、协调和验收。 | 工作空间权限、持久化后台作业、请求上下文和相同的委派、交付服务。无需把 Loop 注册到机器。 |
| 机器 Agent | 增加可识别请求 ID 的路由调用和结构化结果回传。将路由与执行的上下文、工具和回报分开。无法隔离的运行时先标为不支持路由。 | 机器注册、在线状态、现有运行时与指令传输。普通聊天消息不作为决策回执。 |

同一个机器 Agent 担任 Router 时只能提交本次路由决定，需要执行任务时另开 Worker 执行轮次。内置 Router 不进入 Worker、任务指派、频道认领或定时执行目标列表。服务端也校验这些条件。

## 7. 委派如何落到 Task v2

### 7.1 来源和目标

[Agent 建单入口](../../packages/server/src/routes/internalAgentApi.ts)要求来源消息。[来源规则](../../packages/server/src/services/taskSource.ts)和[任务服务](../../packages/server/src/services/taskService.ts)要求来源属于目标会话，拒绝系统消息和外部投影消息。原始 IM 消息 ID 保留在数字员工的请求记录中，不能写进 `tasks.sourceMessageId`。

| 步骤 | 投递到频道 | 直派给 Worker |
| --- | --- | --- |
| 确定承载位置 | 检查频道和内部身份均在本空间，频道可写且允许接收相应资料。 | 由内部协作身份与目标 Agent 调用 `findOrCreateAgentDM`，保持原有人类私信访问边界。 |
| 建立来源 | 在目标频道发布可供认领的任务摘要，包含目标和验收要求。 | 在双方私信发布仅为执行所需的摘要。 |
| 创建任务 | 用该摘要的消息 ID 调用 `createTasks`，初始无人负责。 | 用摘要 ID 调用 `createTasksWithAssignmentReceipt` 指定 Worker。被指派与已经开工分开显示。 |
| 通知与执行 | 复用看板与摘要上的任务入口，人或合格 Agent 自主认领。并发时以 `claimTaskDetailed` 的成功结果为准。 | 沿用 `announceTaskCreationAssignment` 在任务会话通知被指派者，通过现有 Agent 机制接手。 |

**原生建单不会自动向频道发送一条招领消息。** 摘要承担这一入口。建单后关联任务编号，发布[看板更新](../../packages/server/src/services/taskRealtimeEvents.ts)。认领或确认指派成功前禁止开始执行。若当前 Agent 收件策略无法感知无人认领的任务，增加只携带任务引用的可认领通知，避免多个 Agent 看到摘要就开始工作。选择频道授权的是该频道的协作范围，若限定必须由某个 Worker 执行，使用直派。

**防止经旧桥接意外外发。** [普通消息分类](../../packages/server/src/services/ordinaryMessageExternalProjection.ts)允许部分 Agent 聊天进入既有外发队列。新增摘要生产者要显式排除外部投影，并覆盖正文、引用、附件和后续系统生成的输出。建议首期仅允许投到未桥接的空间内频道或上述私信，投递和后续写入时复核，避免任务进行中新增桥接使资料外流。跨空间联合频道、已桥接频道的开放条件单独评估。原有普通频道不改变同步行为。

### 7.2 保持幂等和可恢复

1. 每个委派项有稳定的业务键。先记录投递意图，再用 [Agent 发送去重](../../packages/server/src/services/agentSendReplayService.ts)提供的能力为摘要设置稳定的 `agentSendKey` 并拒绝同键异文。发送成功而建单前中断时，恢复已有摘要继续建单。
2. 利用两个创建函数都提供的 `beforeCommit` 回调，在任务事务内写入委派项与 Task ID 的唯一关系，以及需要补发的通知作业。并发冲突回滚重复建单，读取已经提交的关系。按任务 UUID 关联，看板中的编号只用于展示。
3. 提交后复用原生任务广播与指派通知。对已存在任务但未确认通知的情况做补偿，按任务版本和通知类型去重。[Agent API 的幂等记录](../../packages/server/src/services/agentApiIdempotencyService.ts)存在保留时限，长期去重以业务关系为准。
4. 补充要求优先进入同一任务会话并更新验收条件。改派、取消、撤回或结果被替代时推进版本。旧执行者回报可保留为历史，不能覆盖现状或触发交付。

### 7.3 回报、验收与外发

Worker 或人通过任务提交成果，至少包括任务 ID、执行者、对应版本、结论、证据或产物、未决问题。新增结构化回报入口供 Agent 和人使用。沿用现有任务事件监听变化，对漏掉的回报按已关联任务的版本补查。既有 `task done` 和来源线程中的普通评论可供核对，单独出现时不足以自动生成已验收结果。

| 记录 | 维护者 | 含义 |
| --- | --- | --- |
| Task | Raft | 负责人、认领、执行、完成、关闭及变更历史。 |
| 请求与委派项 | 数字员工服务 | 是否需要处理、等待谁、哪个任务的哪个版本已回报、Router 是否认可。 |
| 交付版本 | 数字员工服务 | 拟发内容、收件人、是否需要审核、尝试次数和平台回执。 |

[Task v2](../../packages/server/src/services/taskV2Mode.ts) 把 `in_review` 写成 `in_progress`。因此「待 Router 验收」显示在请求和任务关联信息上，无需恢复已停用的 Task 状态。任务已经完成时仍允许回复待审、无需回复或发送失败。验收不通过时回原任务要求补充，按现有权限重开，不能重开时保留阻塞原因。

Router 按交付目标汇总必要成果。多任务中某一项失败时，只阻塞依赖它的交付。要求不明确时向发起人提问，答复关联回原请求。发起人澄清、负责人批准执行、Router 验收和人工审核发送各有对应对象，任何一步都不能替代另一步。

## 8. 对外发送

**统一出口。** 只有数字员工的发送服务可以调用绑定账号。Router 指定目的和目标，服务端解析为本绑定下可核实的收件人或会话 ID。跨会话先确认目标唯一且内容适合该受众。无法确认时保留草稿或请求澄清，不按昵称猜测，也不回落到原群。

- 冻结发送身份、目标、内容、附件、引用和来源版本。审核只对该版本有效。修改正文、改接收方或关键来源变化后，旧批准失效。审核页只审核 Agent 生成的内容。
- 发送前复核账号绑定版本、会话暂停、当前授权、主动发送开关、来源与目标策略。任一方禁止则阻止，任一方要求审核则进入队列。主动通知关闭时不主动联系，正常响应仍按回复策略处理。
- 同一目标的投递按顺序执行。按交付版本生成稳定发送标识，授权机器在调用 CLI 前再次校验绑定版本、实际账号和目标。接口支持幂等键时传入同一标识。仅凭进程正常退出不能确认送达，收到平台明确成功回执才记为「发送成功」，不表示对方已读。结合外部消息 ID 合并平台回声。
- 参考 [Raft 外发结果类型](../../packages/server/src/services/externalDeliveryWorkerService.ts) 区分成功、限流、明确失败和结果未知。确认未发送才可按策略重试。网络断开且平台可能已接受时先查回执，平台无法核对则交给人工确认，禁止盲目重发。已交给平台的动作无法保证被急停撤销。
- 「无需处理」不执行也不外发。「无需回复」允许任务完成但不另发文字。启用表情反馈时，只更新对应原消息上的反应。表情失败单独记录，不将其当作任务失败或正文发送成功。

## 9. 主动跟进、记忆与定时任务

**主动判断。** 先把相邻消息、同一会议的修订和已有事项合并，再判断是否与数字员工的职责相关、有无负责人、是否已完成、是否需要现在打扰。输出可以是静默、稍后检查、提醒确认或处理明确请求。提醒前重查最新事实。听记里明确安排给人的工作，确认前只记跟进事项，不派发 Task。找不到可靠的提醒对象时，不向大群转述私下内容。主动提醒与常规问答使用同一发件审核流程。

**笔记和记忆。** 保留三类信息。原文回答「依据是什么」，请求记录回答「工作到哪一步」，业务笔记保存「已经确认、值得下次使用的事实和偏好」。笔记带出处、生效时间、适用范围及替代关系。来源修订、撤回或权限变化时同步更新可检索范围。单聊内容即使对空间成员可见，也不能直接作为可公开的群聊答复。先用关联 ID、关键词和时间过滤，拿真实漏检样例评估是否引入语义检索。模型总结不能自行改变权限和发送策略。

**定时任务。** 区分采集周期、已有事项的到期复查、用户配置的自动化。复查唤醒原请求，自动化按计划和应触发时间生成唯一的一次运行，指定 Worker 或频道时沿用建单流程，需要对外通知时沿用 Router 和发送服务。运行历史连接到请求、Task 和发送记录。暂停计划阻止未来触发，已开始的任务单独处理。

### 参考项目如何取舍

| 本地参考版本 | 采纳的设计 | 在 Super-Raft 中的实现边界 |
| --- | --- | --- |
| MiniMax Code / Bunny · `83d6ef82` | 协调者跟进任务、核对回报、统一对外交付。参见 `packages/local-runtime-v2/src/service/assignment/orchestration/report.service.ts` | 用 Raft Task 和任务会话承载长期工作，保留请求与交付的独立记录。 |
| DSH Superagent Prototype · `8c32a9dc` | 参考 `src/core/intake.ts`、`assignments.ts`、`replies.ts` 将输入、委派尝试、回报和答复分开 | 两种 Router 统一走服务端的决策协议。复用 Raft 的认领和指派，避免再建一套工单。 |
| Linger · `baa16338` | `docs/proactive.md` 与 `docs/wiki-and-memory.md` 中的静默、延后、提醒、反馈学习和分层记忆 | 个人助理的行为改为基于数字员工职责、工作空间和会话边界。反馈先生成候选偏好。 |
| Hindsight · `fc7ea87f` | `hindsight-api-slim/hindsight_api/engine/memory_engine.py` 的写入、检索、反思和知识更新 | 先做可追溯笔记与检索，是否需要独立记忆引擎由效果与成本决定。 |

本设计中的 Worker 指能在工作空间独立接任务的已注册 Agent。Raft [Daemon 的子 Worker](../../packages/daemon/src/worker/workerParentInbox.ts) 由父 Agent 管理，回报先交父 Agent。它可以作为执行者内部的实现细节，不进入 Router 的工作空间候选列表。

## 10. 数据归属与工程落点

### 需要持久化的最少信息

下表描述逻辑关系，具体表名与拆分随阶段设计。Raft 已有任务、消息、成员、计算机和 Agent 通过 ID 关联。

| 数据归属 | 需要保留的标识与约束 |
| --- | --- |
| 空间绑定和策略 | 空间 ID、绑定版本、账号身份、计算机、平台能力、默认设置、会话覆盖与版本。每空间最多一个当前绑定。 |
| 会话和来源 | 绑定版本、外部会话 ID、消息或听记 ID、版本、时间、采集游标。同一来源可修订，原始引用保持可追溯。 |
| 请求和判断 | 请求 ID、关联来源集合、实际 Router、决策依据、策略与上下文版本、待确认对象。保留无需处理的结论，无需为每条背景消息创建 Task。 |
| 委派和回报 | 请求 ID、拆分项、执行代次、摘要消息 ID、Task UUID、任务版本、执行者、回报与验收结果。补充要求复用原任务，真正重派时保留原关联。 |
| 交付和审核 | 请求 ID、交付目标、交付版本、审核人和决定、操作尝试、平台回执。一个请求可有多个收件目标，每个目标独立跟踪。 |
| 笔记与计划 | 来源和可见范围、事实版本、下一次检查时间、计划 ID、计划触发时刻与运行记录。到期重试沿用同一次运行。 |

一次工作可以从原文定位到请求，再从委派项定位到 Task。按任务反查时，先逐项检查权限再返回来源和结果。保留工作记录的时间不依赖模型会话长度。

### 包与接口边界

| 工程位置 | 建议落点 |
| --- | --- |
| [shared](../../packages/shared/src/) | 共用平台能力、来源、路由决定、委派回报、发送回执和机器协议。命令携带绑定版本、操作标识和有效期，按能力协商兼容旧机器。 |
| [server](../../packages/server/src/) | 新增数字员工领域模块和受权限约束的读写入口。账号绑定、采集、Router、委派和发件分开组织。通过现有服务访问 Raft 资源，沿用 PostgreSQL 事务与实时推送。 |
| [computer](../../packages/computer/src/) 与 [daemon](../../packages/daemon/src/) | Computer 管理挂载、官方 CLI 的版本与校验。Daemon 参考[子进程管理](../../packages/daemon/src/drivers/runtimeChild.ts)实现两个受限适配器。账号操作与机器 Router、Worker 运行环境隔离。 |
| [web](../../packages/web/src/) | 新增只读会话、请求详情和审核入口。扩展[侧栏](../../packages/web/src/features/sidebar/Sidebar.tsx)、[计算机详情](../../packages/web/src/features/computer/MachineDetailPanel.tsx)、[设置](../../packages/web/src/features/settings/)与[任务详情](../../packages/web/src/components/task/TaskConversationDialog.tsx)。保留[频道](../../packages/web/src/features/channel/ChatPanel.tsx)原生输入体验。 |
| [cli](../../packages/cli/) 与 [raft-sdk](../../packages/raft-sdk/) | 现有查任务、认领和更新继续可用。补充受限的任务回报能力，传递可见成果与问题。普通 Worker 无数字员工外发权限。 |

Web 的消息、待审、请求、委派和发送视图都从同一套关联记录读取。只读还要落实到接口，外部会话不提供任意发言操作。审核操作引用既有草稿版本。实时事件通知哪些记录有变化，重连后按游标补读，不能靠某个已打开的 Web 页面推进任务。

### 可靠性和上线约束

- **持久化先于副作用。** 在业务事务里写入后续作业。现有 [作业注册表](../../packages/server/src/services/durableTaskRegistry.ts) 和 [恢复循环](../../packages/server/src/server.ts) 有部署与启用条件。先让所有实例识别新作业，再开启生产。显式启动并验证本模块的恢复循环。作业租约解决谁来重试，同会话的提交顺序仍须按会话版本控制。
- **故障按范围隔离。** 单会话暂停阻止新的判断与待发动作。空间停用冻结新的委派和交付，已发出的任务按 Raft 继续记录状态。撤销账号阻止该绑定后续收发。恢复前复核积压项有效性，防止把历史消息当成新请求批量执行。
- **可追溯且可清理。** 日志用空间、绑定版本、请求、任务和交付标识串联，记录判断类型、耗时、失败类别和处理人。原文、凭据和模型输入不进入常规日志。存储设计覆盖撤回、保留期、账号更换和[关闭空间清理](../../packages/server/src/services/closedServerPurgeClassification.ts)，包括附件、索引及派生笔记。
- **按结果衡量。** 跟踪采集落后时间、请求等待时间、无人认领时长、重复建单、验收退回、审核积压、发送结果未知和主动提醒被否决的情况。对重复外发、跨绑定写入和越权读取设置零容忍验收用例。性能指标先在试点测量，再确定服务目标。

## 11. 仍需验证的决策

| 最晚确定时间 | 问题 | 取舍依据 |
| --- | --- | --- |
| 接入验证 | DWS 与 lark-cli 在目标租户的最小权限、消息覆盖与长期运行能力 | 按[双 CLI 验证计划](../roadmap/super-raft.md#p0-双-cli-与-raft-边界验证)核对首次私聊、普通群消息、听记、自动续期、断线恢复、发送署名和回执。 |
| 接入验证 | 受限内部身份如何接入现有 Agent 类型和频道权限 | 验证能发布摘要、建单、进入直派私信，同时没有运行、认领和滥用凭据的入口。 |
| 只读试点 | 历史范围、离职和撤回处理、审核角色 | 正式成员默认可读已确定。按实际信息治理需求决定时间范围和管理动作。 |
| Router 试点 | 模型、上下文预算、不同运行时的隔离和超时策略 | 用同一批脱敏请求比较判断一致性、延迟、成本与越权拒绝。 |
| 扩大运行范围 | 主动提醒规则、自动验收标准、语义检索和第三方记忆引擎 | 依据漏判、误打扰、人工退回和检索效果决定。 |

实施顺序、第一版终点以及各阶段的验收和回退见[长期演进路线](../roadmap/super-raft.md)。
