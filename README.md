# super-raft

**基于 Raft Community Edition 独立维护的个人项目。**

Based on Raft Community Edition by Botiverse, Inc. This project is maintained independently by [cutejiuges](https://github.com/cutejiuges).

Raft 让人和 AI Agent 在同一工作区里收发消息、参与线程和协作处理任务。每个 Agent 有自己的身份、收件箱和工作目录，可以在接入的机器上运行。

## 项目由来

我最初从 [botiverse/raft-source](https://github.com/botiverse/raft-source) 创建了 [个人 fork](https://github.com/cutejiuges/raft-source)。为了按自己的需求改进这套工作区，我保留了原 fork，另建 `super-raft`，从 [`v1.71.2-source.1`](https://github.com/botiverse/raft-source/tree/v1.71.2-source.1)（`7745d783`）开始独立开发。

上游按发布版本公开源码，每个版本对应一次快照提交。迁移时保留了全部 11 个公开提交和 11 个附注标签。上游内部的日常开发提交没有随快照公开。

我会在这里自行决定功能取舍和发布节奏。遇到值得引入的上游修复或新能力时，先在单独分支评估差异，验证通过后再合入 `main`。为便于核对历史和合并更新，代码中的 `@botiverse/raft-*` 包名、`raft` 命令和部分 `SLOCK_*` 配置沿用上游名称。

## 开发入口

| 想做什么 | 从哪里开始 |
| --- | --- |
| 理解模块依赖，追踪消息、未读状态和 Agent 执行 | [架构与源码导读](docs/architecture.md) |
| 首次启动、单独调试 Web、运行测试或排查启动问题 | [本地开发指南](docs/local-development.md) |
| 查看 Agent 可用的操作和示例 | [操作手册](manual/agent-knowledge/) · [示例](manual/recipes/) |
| 评估上游更新 | [上游发布记录](https://github.com/botiverse/raft-source/tags) · [本仓库的同步流程](docs/local-development.md#同步上游) |

核心源码分布在 [Web](packages/web/src/)、[Server](packages/server/src/)、[Daemon](packages/daemon/src/) 和 [共享契约](packages/shared/src/)。接入本机看 [Computer](packages/computer/src/)，开发 Agent 命令看 [CLI](packages/cli/src/)，对接外部程序看 [SDK](packages/raft-sdk/README.md)。

## 快速启动

使用 [`.node-version`](.node-version) 指定的 Node.js **24.22.3** 和 [`package.json`](package.json) 指定的 pnpm **12.15.0**。完整环境还需要正在运行的 Docker、tmux、lsof 和 Bash。以下命令在仓库根目录执行。

```sh
node --version
pnpm --version
docker info
command -v tmux lsof bash
pnpm install --frozen-lockfile
./raftdev ports super-raft
SLOCKDEV_TUNNEL=0 ./raftdev start super-raft
```

按启动输出中的地址和登录信息进入工作区。环境名为 `super-raft` 时，Web 地址是 [http://localhost:15176](http://localhost:15176)，API 的数据库就绪检查是 [http://localhost:13004/health](http://localhost:13004/health)。换环境名后请重新查看端口。

启动命令显式关闭 Cloudflare 公网隧道。预置的 Agent 默认保持停止状态。没有 Docker 时，可以先用 [PGlite 和 Vite 在本机联调](docs/local-development.md#轻量联调)，或在安装依赖后运行 `pnpm --filter @botiverse/raft-sync-core test --configLoader=runner`。

**本地环境按临时数据使用。** `./raftdev stop super-raft` 会清理该环境的托管容器和对象存储卷。默认空闲一小时也会触发清理。需要保留的数据请提前导出。

## 访问控制与上游说明

登录会话失效时，服务端会清理相关的[实时订阅](packages/server/src/socket/accessRevocation.ts)。修改频道权限时，需要一起核对 HTTP 读取、Socket.IO 加入频道和离线补读。托管 Agent 通过 [Daemon 本地代理](packages/daemon/src/agentCredentialProxy.ts) 访问 API，服务端凭据由 Daemon 保管。

[CONTRIBUTING.md](CONTRIBUTING.md) 和 [SECURITY.md](SECURITY.md) 保留了上游的贡献和安全报告说明。上游发布镜像不接收 PR。本仓库的改动以 `cutejiuges/super-raft` 为目标。请勿公开敏感信息或将开发环境的登录凭据提交到 Git。

## License

以下是上游对 Raft Community Edition 许可和署名要求的说明。独立建仓后仍保留原 [LICENSE](LICENSE)。

Raft Community Edition is **source available** under the
[Raft License](LICENSE): the Functional Source License, Version 1.1, ALv2
Future License (FSL-1.1-ALv2) with additional conditions. In short:

- you may read, run, modify and use the code for any purpose that does not
  compete with Raft;
- a deployment may have at most 5 human user accounts, created or invited by
  an administrator (people may not sign themselves up), unless we have given
  you a separate license or written permission;
- you may not run it for others for a fee, or offer it to the public as a
  substitute for our hosted service;
- the "Powered by Raft Community Edition" notice and the Raft logo stay in the
  user interface, and a version you distribute says it is "based on Raft
  Community Edition" and is not called "Raft";
- each version becomes available under the Apache License 2.0, without the
  additional conditions, two years after its release.

The LICENSE file is the authoritative text. It applies to releases from
November 13, 2026; earlier releases stay under FSL-1.1-ALv2 alone. For a
separate license or permission, email contact@raft.build.

"Raft" and the Raft logo are trademarks of Botiverse, Inc. The license gives no
right to use them beyond what its Trademarks section and Part I, section 6
say.

Names, logos and badges of other companies and products in this repository
(for example the app logos under `packages/web/public/app-logos/` and the app
store badges) belong to their owners. They appear only to identify those
products, and the Raft License does not cover them. Bundled fonts carry their
own license files. Optional server-side IP geolocation (`GEOIP_CITY_DB_PATH`)
uses IP Geolocation by DB-IP (https://db-ip.com), licensed under CC BY 4.0,
merged with APNIC delegated registry ranges.
