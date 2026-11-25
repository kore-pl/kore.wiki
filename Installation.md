# kore · 安装

内容忠实摘自仓库 [README.md](https://github.com/kore-pl/kore#readme)。

## 开始使用

**按目的选入口，别在仓库里找**：

| 我想… | 看这里 |
| --- | --- |
| **把它跑起来**（构建 → 配置 → 启动 → 登录面板） | **[QUICKSTART.md](QUICKSTART.md)** — 从零到登录，约 5 分钟 |
| 日常运维 / 排障 / 索引重签 | [docs/RUNBOOK.md](docs/RUNBOOK.md) — 发布侧动作手册 |
| **升级 kore 自身、备份与恢复状态** | [docs/OPERATIONS.md](docs/OPERATIONS.md) — 升级前备份 + 回滚步骤 |
| 找某类文档（装插件 / 加固 SSH / 写插件 / 查决策） | [docs/README.md](docs/README.md) — 文档总览，按「我想做什么」组织 |

> 第一次用就只看 `QUICKSTART.md`：构建、最小 `kore-quickstart.yaml`（管理员口令 + `server.addr: 127.0.0.1:8787`）、启动 `kored`、浏览器访问、首次登录与 CSRF 全部在里面。

## 镜像仓库

**三端分工（[ADR-0024](docs/DECISIONS/0024-repo-topology-and-gitea.md) 决策 B/D）**：`origin` = 自建 Gitea **权威源**，日常提交 / PR / issue / tag 以它为准；GitHub 为**公开镜像**（CI badge 宿主，已有 8 个 issue 保留为公开镜像）；Gitee 为**国内镜像**。镜像只做代码与发行物的可用性同步，不在镜像上开发。

| 平台 | 地址 | 说明 |
| --- | --- | --- |
| Gitea（权威源，`origin`） | <https://gitea.iouf.cn/kore-pl/kore> | 日常提交、PR、issue、tag 的唯一权威源 |
| GitHub（公开镜像） | <https://github.com/kore-pl/kore> | 镜像 + CI badge 宿主、release 基线；release 全量保留 |
| Gitee（国内镜像） | <https://gitee.com/pengtang1024/kore> | 同步 `main` 与 tag；release 只保留最新 5 个 |

26 个仓库（内核 + 插件中心 + 24 个插件仓）同一策略；推送约定、失败处理与清理脚本见 [docs/GITEE-MIRROR.md](docs/GITEE-MIRROR.md)，拓扑决策见 [ADR-0024](docs/DECISIONS/0024-repo-topology-and-gitea.md)。

## 目录结构

```
cmd/kored/                # 主壳入口：只装配内核，不写业务
internal/core/            # 内核：只定规则，不对外暴露
  httpapi/                # /api/v1 + SSE，鉴权后的唯一 HTTP 入口
  auth/                   # 本地会话签发与校验，无外部账号体系
  registry/               # 插件清单、安装包登记与版本记录
  supervisor/             # 插件进程生命周期、热升级、崩溃回收
  bus/                    # 内核内事件分发，SSE 的数据源
  store/                  # bbolt 键值持久化，唯一状态落盘处
  config/                 # config.yaml 解析、校验与默认值
pkg/pluginapi/            # 公开 SDK：帧格式、方法名、能力白名单、错误码；插件唯一依赖面
web/                      # Vue3 + Vite 前端，dist 经 go:embed 进主壳
docs/                     # 契约与决策文档：先读文档再写代码
docs/DECISIONS/           # ADR：不可逆选择的备选对比与复审条件
.agents/                  # agent 协作中枢：角色、流程、任务板、变更集、门禁、复盘（只存在于本仓库）
.agents/templates/        # 提案 / 任务 / 评审 / 复盘模板，直接复制填写
scripts/                  # 门禁与维护脚本（docs-check 等）
Makefile                  # 唯一入口：make help 看全部目标
```

**本仓库没有 `plugins/` 目录**：插件住在各自的 `kore-plugin-<id>` 仓库，通过 `pkg/pluginapi` + `/run/kore/plugins/<id>.sock` 与内核交互。把插件代码塞进这里会被 G-13 直接打回。

## 快速开始

**M1 起可用**。M0 阶段下面这条命令只是占位：仓库里还没有 `cmd/kored` 源码，`make build` 会打印 `[SKIP] cmd/kored 未就绪` 并以退出码 0 结束——这是骨架的预期行为，不是可运行。

```bash
# M1 起可用：产出 bin/kored 并启动主壳
make build && ./bin/kored
```

M0 阶段真正能跑的是文档门禁：

```bash
make docs-check    # 校验文档头元信息、相对链接可达、占位词不泛滥
make help          # 列出全部 make 目标与 M0 现状
```

### 多仓库本地布局

```bash
~/Work/GolandProjects/
  kore/                # 本仓库（M0 已建）：内核 + pkg/pluginapi + 前端 + docs + .agents
  kore-plugins/        # M1：插件索引
  kore-plugin-echo/    # M1：示例插件仓库
```

跨仓库联调用 Go workspace 编排（`go.work` 是**本机配置，不提交**）：

```bash
cd ~/Work/GolandProjects
go work init kore kore-plugin-echo    # 内部开发时把插件仓库纳入同一 workspace
go work use kore-plugins              # 需要联调索引脚本时再加
```

`go.work` / `go.work.sum` 必须写进 `.gitignore`：workspace 解决"本地同时改两个仓库"，不是交付格式；插件发布仍走各自仓库的 tag。

## 支持的平台

三层分级：Linux 是主线，Windows / macOS 能用但隔离降级，低于下限直接以退出码 6 结束（不做兼容垫片）。

| 层级 | 平台 | 能力 |
| --- | --- | --- |
| **Tier A** | Linux：amd64 / arm64 — Ubuntu 20.04+、Debian 11+、Rocky / RHEL 兼容 8+、Fedora 38+、openSUSE Leap 15.5+、Alpine 3.19+ | 全功能：systemd + cgroup v2 隔离、插件独立用户 `kore-<id>`、socket 权限 + `SO_PEERCRED` 校验、完整资源限额 |
| **Tier B** | Windows 10 1809+、macOS 12+ | 可用，但隔离与限额降级：无 cgroup v2 / 插件独立用户，资源限制与进程隔离强度低于 Linux |
| **不支持** | Windows 7 / 8、macOS 11 及更低、armv7、386 | OS 版本或架构低于下限 → 进程以**退出码 6** 结束，不提供兼容分支 |

- **一个静态二进制**：`CGO_ENABLED=0` + `-buildvcs=false`，不依赖 glibc / musl 运行期；Linux 上 `file bin/kored` 应为 static、无 interpreter。
- **架构基线**：`GOAMD64=v1`（SSE2 起步，不依赖 AVX）、`GOARM64=v8.0`。
- **平台专有 API 隔离**：`internal/core` 不得直接调用 `syscall` / 平台分支，一律收进 `internal/platform`（G-16 / G13 双门禁）。
- **不要求升级内核、不要求关闭 SELinux**：cgroup v2 不可用时降级为只监控；降级矩阵写死"能做什么 / 不能做什么"，**禁止静默降级**。

> **Windows 上插件与主壳同用户运行**，靠 Job Objects 限额 + HMAC 身份校验；隔离强度低于 Linux，生产敏感场景建议用 Linux。

门禁：`make compat-info`（参数 + `file` + `go version -m`）+ Windows / macOS 交叉编译 + `syscall` 隔离检查，三项都进 G13，里程碑层必跑。

## 开发约定

- **依赖白名单**：主壳直接依赖上限 3 = `yaml.v3` / `bbolt` / `protobuf`（M3 引入）；禁 Web 框架、gRPC、NATS、SQLite、Redis 客户端、容器 SDK。
- **禁常驻中间件**：不引入 Redis / MQ / 容器运行时，隔离直接用 systemd + cgroup v2 + 文件系统。
- **资源门禁**：**硬红线（判未完成）** 主壳空载 RSS ≤ 16 MiB、常驻插件单 ≤ 24 MiB / 合计 ≤ 48 MiB、同时常驻 ≤ 3（推荐 ≤2）、单二进制 ≤ 25 MiB、前端首屏 ≤ 300 KiB gzip、空闲 CPU ≤ 0.1%、空载 goroutine ≤ 20 / fd ≤ 64 / 出站 0；**目标（争取，不判）** 主壳 8 MiB、单插件 12 MiB、合计 24 MiB、单二进制 15 MiB。运行时锚点默认 `GOGC=50` + `GOMEMLIMIT=6MiB` + `GOMAXPROCS=8`（仅 >8 核时收敛；ADR-0015，可被同名环境变量覆盖做消融对照）；GOGC 调高只会放大堆峰值，不是压上限的旋钮，且属设计层穷尽后的临时手段。证据口径：`GOGC=50`（默认档，必测）/ `100` / 对照 `200` 各 60 点中位数 × `smaps` 拆 `RssAnon` / `RssFile`，报告必须标档位。
- **前端栈**：Vue3 + Vite + TS + Element Plus（按需）+ UnoCSS + unplugin-icons；composables 不引 Pinia；插件前端是 ES module，用原生 `import()` 动态加载；`web/dist` 经 `go:embed` 进主壳；默认暗色高密度。



## 章节导航

- [开始使用](Installation#开始使用)
- [机制上的差异](Usage#机制上的差异)
- [仓库清单](Usage#仓库清单)
- [镜像仓库](Installation#镜像仓库)
- [能力来源](Usage#能力来源)
- [五锚点](Usage#五锚点)
- [当前状态](Changelog#当前状态)
- [文档导航](Usage#文档导航)
- [目录结构](Installation#目录结构)
- [快速开始](Installation#快速开始)
- [支持的平台](Installation#支持的平台)
- [资源承诺](FAQ#资源承诺)
- [开发约定](Installation#开发约定)
- [开源](Usage#开源)
- [参与方式](FAQ#参与方式)
- [原则](FAQ#原则)
- [License / Contributing / Security](Usage#license-contributing-security)
- [支持本项目](FAQ#支持本项目)


## 相关页面

[首页](Home) · [安装](Installation) · [配置](Configuration) · [使用](Usage) · [常见问题](FAQ) · [变更记录](Changelog)
