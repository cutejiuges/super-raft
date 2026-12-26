# super-raft 本地开发指南

[返回首页](../README.md) · [架构与源码导读](architecture.md)

以下命令以 `v1.71.2-source.1` 为基线，从仓库根目录执行。先根据要验证的行为选环境。

| 目标 | 路径 | 看不到什么 |
| --- | --- | --- |
| 理解同步算法、CLI 或修改单个模块 | 安装依赖后运行[定向测试](#定向测试) | 跨进程和真实数据服务的行为 |
| 验证页面入口、API 和页面改动 | [PGlite 测试后端和 Vite](#轻量联调) | 真实 CDC、跨副本广播、机器上的 Agent |
| 开发收件箱、附件、Agent 或跨副本功能 | [完整开发环境](#完整开发环境) | 默认不会自动运行种子 Agent。运行模型需另行配置本机运行时 |

## 准备工具

[.node-version](../.node-version) 固定 Node.js `24.22.3`，[根 package.json](../package.json) 指定 `pnpm@12.15.0`。[raftdev](../raftdev) 会检查当前 PATH 中的 Node，低于 `24.0.0` 会直接退出。切换工具后，在仓库内核对实际输出。

```sh
node --version
pnpm --version
pnpm install --frozen-lockfile
```

如果使用 mise，可以在当前终端通过 `mise shell node@24.22.3 pnpm@12.15.0` 选版本，前提是已安装对应工具并启用 shell 集成。遇到版本不一致，先运行 `type -a node pnpm` 查找被优先选中的程序。不要为消除版本差异而改写锁文件。

- [pnpm-workspace.yaml](../pnpm-workspace.yaml) 声明包范围、原生构建策略、依赖覆盖和补丁。这个快照包含根项目和 `packages/` 下 17 个包，锁文件还留有上游应用的条目。当前仓库没有根级 `apps/desktop` 或 `apps/feature-flag-admin` 源码。
- 保留 [patches/](../patches/) 和 [vendor/](../vendor/README.md)。升级依赖时一起检查补丁是否仍适用、本地 tarball 引用和锁文件是否匹配。
- 完整环境还要有 Bash、tmux、lsof、Docker CLI 和可连接的 Docker 引擎。macOS 可用 `brew install tmux` 安装 tmux。启动 Docker 后运行 `docker info` 确认引擎可用。原生 Windows 可在具备 Docker 访问权限的 WSL 中使用这套 POSIX 脚本。

## 轻量联调

缺少 Docker 或只想试页面时，可用项目自带的 [Playwright 测试后端](../packages/server/src/test/startPlaywrightServer.ts)。它在本地创建临时 PGlite 数据库并写入测试数据。这里直接运行 API 和 Vite，使用两个终端，两个终端都要先选好 Node 和 pnpm。

**终端 A** 启动仅供本地测试的 API。使用 `pglite://` 避免连接已有数据库。状态文件使用单独的路径。若另有测试进程占用 4173 或 4174，请先改用一对空闲端口，并在两个终端中保持一致。

```sh
NODE_ENV=test DATABASE_URL=pglite:// \
  SLOCK_TEST_STATE_PATH="$PWD/.slockdev/smoke/playwright-server.json" \
  SLOCK_TEST_SERVER_PORT=4174 VITE_DEV_PORT=4173 \
  pnpm --filter @botiverse/raft-server test:e2e:server
```

等到 `[playwright-server] listening` 再继续。`/health` 可能在种子数据写完之前就已就绪。状态文件的 `user` 字段包含本次登录用的测试账号，文件里也有测试场景凭据，避免分享或提交。

**终端 B** 启动本地 Web，确保没有设置指向远程环境的代理。

```sh
unset SLOCK_WEB_PROXY_TARGET VITE_API_URL
VITE_DEV_HOST=127.0.0.1 VITE_DEV_PORT=4173 SLOCK_SERVER_PORT=4174 \
  pnpm --filter @botiverse/raft-web dev --strictPort
```

打开 [http://127.0.0.1:4173](http://127.0.0.1:4173)。在另一个终端分别检查 API 和经过 Web 代理的请求。

```sh
curl -fsS http://127.0.0.1:4174/health
curl -fsS http://127.0.0.1:4173/api/public/client-config
```

页面的登录验证可以参考 [登录用例](../packages/web/tests/e2e/tests/auth/login.spec.ts)。使用状态文件中的测试账号登录，选择 **Playwright Server**，在测试频道发一条消息。观察 `POST /api/v2/messages` 和 `message:new`，刷新后应只显示一条。相关用例在 [send-message.spec.ts](../packages/web/tests/e2e/tests/channel/send-message.spec.ts)。

结束时分别按 `Ctrl+C`。新进程会重新建库和播种。测试后端使用 [测试应用](../packages/server/src/test/integration/app.ts) 的模拟 Agent 调度器和 [RisingWave 参考查询](../packages/server/src/test/risingWaveReadReference.ts)，仅供本地开发。涉及真实 PostgreSQL 的并发提交、RisingWave 数据新鲜度、Redis 或模型调用时要换完整环境。

## 完整开发环境

[启动脚本](../scripts/dev/raftdev.ts) 用环境名计算端口、容器名、tmux 会话和状态目录。下列示例固定使用 `super-raft`，与仓库目录同名。首次启动需要拉取镜像、执行迁移和建立物化视图。

```sh
command -v docker tmux lsof bash
docker info
./raftdev ports super-raft
SLOCKDEV_TUNNEL=0 ./raftdev start super-raft
```

`start` 检测到 `cloudflared` 时会尝试建立公网预览隧道，上述命令显式关闭它。普通开发无需复制生产环境配置、提供云端密钥或手工创建数据库。启动前检查终端中是否保留了 `RISINGWAVE_DATABASE_URL`、`SLOCK_WEB_PROXY_TARGET`、`VITE_API_URL` 等外部地址，避免将本地服务连到其他环境。

### 启动时发生了什么

1. 根目录的 Bash 包装器核对 Node 版本，随后借助 `@oxc-node/core/register` 执行 `scripts/dev/raftdev.ts`。`cmdStart` 解析参数，检查 Vite、外部命令、已有会话、Docker 引擎和端口占用。
2. 脚本用 Docker 直接管理 PostgreSQL 16、Redis 7、RustFS 和默认启用的 RisingWave。默认模式下 PostgreSQL 打开逻辑复制，RustFS 提供 S3 兼容 bucket。
3. `migrateDevDatabase` 从 Server 的 `db:migrate:deploy` 和[迁移后索引清单](../packages/server/src/db/postMigrationIndexes.ts) 推导本地步骤，执行 [drizzle/](../packages/server/drizzle/) 中的迁移。随后运行 [seed.ts](../packages/server/scripts/seed.ts)，建立工作区、账号、频道和开发机器。
4. 默认模式配置 PostgreSQL CDC 和 [RisingWave 物化视图](../scripts/dev/raftdev-risingwave-bootstrap.ts)，检查种子数据在两侧是否一致。随后编译 `@botiverse/raft`，供 Daemon 中的 Agent 使用。
5. tmux 会话 `slock-super-raft` 运行 Server、Vite 和 Daemon。默认还运行追踪上传 Worker、OpenTelemetry Collector 和空闲清理进程。Server 使用 Node watch，Web 由 Vite 热更新。启动输出给出地址和登录提示。

### 端口与就绪检查

对 `super-raft`，`computeOffset` 的结果是 3。切换环境名时以 `./raftdev ports <name>` 输出为准，它列出预分配地址，也会打印本地数据库连接信息。不同名称有可能得到同一偏移量。

| 组件 | `super-raft` 端口 | 检查内容 |
| --- | --- | --- |
| Web / Server | 15176 / 13004 | 页面加载，HTTP API 和实时连接 |
| PostgreSQL / Redis | 15435 / 16382 | 迁移、业务写入和跨副本事件 |
| RisingWave / 控制台 | 17669 / 17869 | CDC、收件箱和未读投影 |
| RustFS / 控制台 | 19003 / 19103 | 对象上传、下载 |
| Trace Worker / OTLP HTTP / gRPC | 18790 / 17420 / 17320 | 开发环境中的链路追踪 |

```sh
./raftdev status
curl -fsS http://localhost:13004/health
curl -fsS http://localhost:15176/api/public/client-config
./raftdev logs super-raft
```

`status` 检查 TCP 监听。[`GET /health`](../packages/server/src/app.ts) 会查询数据库，正常返回 `{"status":"ok"}`。再打开 [Web](http://localhost:15176)，向测试频道发一条消息，刷新后确认仍在，检查收件箱是否更新。排查实时推送时，用第二个有访问权限的会话观察。`logs` 进入 tmux，按 `Ctrl+B` 再按 `D` 可离开并保持进程运行。

### 可选模式与停止

下表的选项追加到 `SLOCKDEV_TUNNEL=0 ./raftdev start super-raft`。环境已运行时，优先换一个未占用的名称来试不同模式。保留中的 tmux 会话会阻止同名启动。

| 选项 | 适用情况 |
| --- | --- |
| `--no-risingwave` | 只调与 Activity 无关的接口。仍需要 Docker。收件箱、关注线程和未读接口可能返回 503。 |
| `--risingwave=process-only` | 只检查进程与连接池，跳过 CDC 和物化视图。 |
| `--with-onboarding` | 保留首次进入工作区的引导流程。默认种子已完成引导。 |
| `--with-agent-runs` | 允许种子 Agent 执行，可能调用本机配置的真实模型并产生费用。只需要调页面时保持默认设置。 |
| `--replicas 2` | 启两个 Server 副本，共用 PostgreSQL、Redis 和种子数据。第二个 API 端口在第一个基础上加 100。Daemon 默认连接第一个。 |

[启动脚本](../scripts/dev/raftdev.ts) 还支持 `./raftdev trace last --env super-raft` 查看本地追踪。无需追踪时可在启动前设置 `SLOCKDEV_TRACE_WORKER=0` 和 `SLOCKDEV_TRACE_OBSERVE=0`。开发状态在 `.slockdev/super-raft/`，种子文件在 `.dev-env-super-raft.json`，都可能含本地凭据。

**停止会清理数据。** 默认连续一小时没有实际用户 API 活动，清理进程会触发停止。健康检查和后台请求不续期。长时间调试可在启动命令前额外设置 `SLOCKDEV_IDLE_TTL_SECONDS=0`。这只会关闭自动停止。手动停止仍会删除该环境托管的数据库容器、RustFS 数据卷和种子文件等资源，先导出需要的数据。

```sh
./raftdev stop super-raft
```

## 定向测试

这个快照的 [Vitest 追踪报告器](../scripts/vitest/devTraceReporter.ts) 引用了没有随快照提供的 `scripts/devtrace/devTrace` 和 `scripts/devtrace/testImpact`。默认打包配置时可能在测试收集前就报 `UNRESOLVED_IMPORT`。以下包级命令使用 `--configLoader=runner`，让包内配置对可选报告器的延迟导入和异常处理生效。根目录的启动脚本测试另需 `--globals` 提供 `test` 等全局函数。

```sh
# 同步算法和契约
pnpm --filter @botiverse/raft-sync-core typecheck
pnpm --filter @botiverse/raft-sync-core test --configLoader=runner

# 发送回显、消息与重连、频道和任务
pnpm --filter @botiverse/raft-web test --configLoader=runner \
  tests/messagesBaseline/sendEchoBaseline.behavior.test.ts
pnpm --filter @botiverse/raft-server test --configLoader=runner \
  src/services/syncHorizon.test.ts src/routes/channels.threadFollowerManagement.api.test.ts
pnpm --filter @botiverse/raft-server test --configLoader=runner \
  src/routes/messages.api.test.ts src/routes/messagesSyncHorizon.api.test.ts \
  src/routes/tasks.assignee.api.test.ts

# Daemon 运行时路由和 Agent 命令
pnpm --filter @botiverse/raft-daemon test --configLoader=runner \
  src/agentHost/agentHostRouter.test.ts
pnpm --filter @botiverse/raft exec vitest run --configLoader=runner \
  src/commands/message/send.test.ts
pnpm --filter @botiverse/raft build
node packages/cli/dist/raft.js --help

# 开发环境迁移、状态管理和副本端口
pnpm exec vitest run --globals scripts/dev/raftdev-migrate.test.ts \
  scripts/dev/raftdev-state.test.ts scripts/dev/raftdev-cluster.test.ts
```

这是按功能选取的回归用例。Server 的 [集成测试夹具](../packages/server/src/test/integration/README.md) 能在 PGlite 上做 API 验证。涉及真实并发事务和数据库行为，需要看相应 `*.realPg.test.ts` 或 `*.realRw.test.ts` 的环境要求，例如 [并发提交验证](../packages/server/src/services/syncHorizon.realPg.test.ts)。CLI 的 `exec vitest` 只运行指定测试，完整的 `test` 脚本还会核对执行清单。

## 常见问题

| 现象 | 先检查什么 |
| --- | --- |
| `./raftdev --help` 输出了帮助但返回 1 | 此版本的 `usageAndExit` 固定返回 1。用 `./raftdev ports super-raft` 检查启动器能否加载。 |
| 能访问页面但请求发错端口 | 单独运行 Web 时 [Vite](../packages/web/vite.config.ts) 默认监听 5173，[代理](../packages/web/scripts/webProxyTarget.ts) 默认指向 3001。将 `SLOCK_SERVER_PORT` 设成实际 API 端口，并检查 [VITE_API_URL](../packages/web/src/runtimeEndpoints.ts) 是否让请求绕过了代理。 |
| `status` 显示会话存在但网页打不开 | 区分 tmux 会话、TCP 监听和 HTTP 就绪。在 `logs` 内检查 `server`、`web` 或 `daemon` 窗口。修改了 PATH 时也要检查窗口中实际的 Node 和 pnpm 版本。 |
| `/api/product-feedback/tickets` 返回 503 | 先看响应中的错误码。轻量环境未配置反馈集成时会出现 `feedback_integration_unavailable`，普通频道仍可收发消息。见 [反馈路由](../packages/server/src/routes/productFeedback.ts) 和 [配置检查](../packages/server/src/services/productFeedbackConversationService.ts)。 |
| 健康检查正常，Activity 返回 503 | 检查 RisingWave 模式、CDC 初始化、物化视图和种子一致性检查。默认完整模式会拒绝在线重新 `seed`。 |
| 创建表后迁移提示 `push-built` | 本地启动要求迁移历史。不要用 `drizzle-kit push` 代替迁移，手写的 `change_log` 等对象还依赖 SQL。先保留已有数据，再用新环境名验证迁移。 |
| Server 执行 `build` 后找不到 `dist/server.js` | [Server 脚本](../packages/server/package.json) 的 `build` 只执行 `tsrs --noEmit`。本地默认由 `raftdev` 启动 `dev`，它直接加载 TS 源码。 |
| 新增 CLI 命令后 Agent 看不到 | [Daemon 的 dev 脚本](../packages/daemon/package.json) 在进入 watch 前构建 CLI。确认已重新构建并重新启动使用该构建的运行时，检查 `dist/raft.js --help`。 |

## 日常开发

在本地 `main` 跟踪 `origin/main` 的前提下，从最新的私有主线创建功能分支。例如准备改进频道草稿功能时，可以这样开始。

```sh
git fetch origin
git switch --no-track -c feat/channel-drafts origin/main
```

先用当前行为写回归用例，再沿[对应的代码路径](architecture.md)修改。涉及 Web 时，检查功能目录自己的 `AGENTS.md` 和 DOM 测试。改 CLI 时，遵循 [CLI 约定](../packages/cli/AGENTS.md)。改动首次推送时显式指定 `origin`，避免将私有分支发往上游。

## 同步上游

`origin` 指向私有仓库 `cutejiuges/super-raft`，`upstream` 指向公开镜像 `botiverse/raft-source`。远程配置只保存在本地。重新克隆私有仓库后，如果 `git remote -v` 没有列出 `upstream`，执行一次 `git remote add upstream git@github.com:botiverse/raft-source.git`。多远程时可以用 `gh repo set-default cutejiuges/super-raft` 明确 PR 的默认目标。

```sh
git fetch origin
git fetch upstream --tags
git log --oneline origin/main..upstream/main
git diff --stat origin/main...upstream/main
```

上游按版本发布快照，一个提交往往覆盖多个模块。先审阅许可、依赖、数据库迁移、读模型和跨端协议的变化。只需要某个功能时，按依赖关系移植，在提交说明中记录来源版本和 SHA。需要整版合入时，在工作区干净且确有新提交的前提下执行下一段。

```sh
git switch --no-track -c "chore/sync-upstream-$(git rev-parse --short upstream/main)" origin/main
git merge --no-ff --no-commit upstream/main
```

解决冲突后检查 `git diff --cached`，重新安装锁定依赖并运行相关回归测试。决定放弃本次合并可用 `git merge --abort`。确认接纳后完成合并提交，保留英文和中文说明，向 `cutejiuges/super-raft` 的 `main` 提 PR。用 **Create a merge commit** 保留共同祖先关系。需要保留新版本原始标签时，单独核对并推送对应标签。避免使用 `gh repo sync --force` 重置已经独立演进的主线。
