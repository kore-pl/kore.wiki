# kore · 使用

内容忠实摘自仓库 [README.md](https://github.com/kore-pl/kore#readme)。

## 机制上的差异

| 维度 | 传统运维面板 | Kore |
| --- | --- | --- |
| 功能承载 | 功能全部塞进同一进程，一处异常全站陪葬 | 每个插件是独立进程，按需拉起、用完即退，崩溃不互相传染 |
| 资源姿态 | 常驻全家桶 + 内置中间件，空闲也占几百 MB | 内核个位数 MB；低频功能零常驻；默认零后台定时器 |
| 归属方式 | 账号体系 + 联网校验 + 隐式上报，用户拿不到完整控制权 | 无账号、无联网校验、无隐藏上报、无审核；代码开源、配置明文 |

## 仓库清单

Kore 是**多仓库项目**：内核一仓、插件中心一仓、每个插件一仓。本仓库（`kore`）只放内核、公开协议 SDK、主壳前端与协作中枢。

| 仓库 | 定位 | module 路径 | 状态 |
| --- | --- | --- | --- |
| [`kore`](.) | 内核 + `pkg/pluginapi` 公开 SDK + 主壳前端 + `docs/` + `.agents/`（唯一协作中枢） | `github.com/kore-pl/kore` | M0 已建 |
| `kore-plugins` | 纯静态索引（`index/plugins.json` + 校验脚本），不审核、不代管包、无账号 | `github.com/kore-pl/kore-plugins` | M1 计划 |
| `kore-plugin-echo` | 示例插件仓库：`main.go` / `info.json` / `web/` / `Makefile` / `CHANGELOG.md` | `github.com/kore-pl/kore-plugin-echo` | M1 计划 |
| `kore-plugin-site` | 站点类插件仓库 | `github.com/kore-pl/kore-plugin-site` | M2 计划 |
| `kore-plugin-backup` | 备份类插件仓库 | `github.com/kore-pl/kore-plugin-backup` | M2 计划 |

插件只依赖 `kore/pkg/pluginapi`；`kore` 不 import 任何插件仓库（依赖单向，见 [AGENTS.md](AGENTS.md) G-13）。

## 能力来源

内核不含任何运维业务：功能由 **18–22 个插件仓库**提供，每个插件独立仓库、独立版本线、独立 CI，可以只装需要的那些。
首次安装可选 **8 类场景预设**一键成型——预设 embed 在二进制里，可刷新到新版本，离线环境下也有目录兜底；装完之后由软件商店自管：装什么、卸什么、升不升，用户说了算，没有审核队列、没有账号。

**和宝塔 / 1Panel 的关系**（不贬低竞品，只说取舍）：Kore 覆盖 **22 项能力域——12 项生产级 / 8 项基础级（边界用例延 v1.1）/ 6 项明确不做**。**明示不做，比含糊对标更可信**：不做的 6 项是多用户 RBAC、集群 / 多机、模板市场、厂商云存储深度集成、拖拽建站、多语言（i18n）。

**现状**：v1.0 = **Linux GA**；macOS 12+ / Windows 10 1809+ 为 **preview**（可用，隔离与限额降级，见上文「支持的平台」）。

| 维度 | Kore | 同类面板（宝塔 / 1Panel 等） |
| --- | --- | --- |
| 更轻 | 内核只做调度，空载 RSS 硬红线 ≤ 16 MiB / 目标 8 MiB，单静态二进制 | 面板与功能通常由同一套发行包承载 |
| 更开放 | 无账号、无联网校验、无隐藏上报，配置全明文 | 以各自产品形态与授权策略为准 |
| 插件独立仓库 | 一个插件一个仓库、一条版本线、一套 CI，可单独替换或干脆不用 | 多以插件市场 / 内置模块形式分发 |

选哪个取决于你要什么：要开箱即用的全家桶，成熟面板更省事；要小而可控、能自己改，看 Kore。

## 五锚点

| 锚点 | 含义 | 量化判据 |
| --- | --- | --- |
| ① 形态 | 无存在感的常驻者，功能按需唤起、用完即退 | 内核常驻进程恒为 1 个 `kored`；oneshot 插件空闲进程数 = 0；默认后台定时器数量 = 0；空闲 CPU ≈ 0 |
| ② 架构 | 内核只定规则不做业务，插件可装、可卸、可替换 | `internal/core` 出现插件 import（含历史 `plugins/` 路径）命中数 = 0；内核内业务模块数 = 0 |
| ③ 资源 | 内核与常驻插件都吃得住预算，低频功能不占地 | 主壳空载 RSS 硬红线 ≤ 16 MiB / 目标 8 MiB；常驻插件单 硬红线 ≤ 24 MiB / 目标 12 MiB、合计 硬红线 ≤ 48 MiB / 目标 24 MiB；oneshot 空闲 RSS = 0；空载 1 进程 + 同时常驻 ≤ 3（推荐 ≤2） |
| ④ 开放 | 代码开源、配置明文、协议开放，无账号无联网校验 | 出网 HTTP 客户端数 = 0；遥测上报点 = 0；`/etc/kore/config.yaml` 全明文 |
| ⑤ 体验 | 效率优先：合理信息密度、最短路径、克制视觉 | 前端首屏 ≤ 300 KiB gzip；默认暗色高密度；高频操作 ≤ 2 次点击 |

## 文档导航

| 文件 | 内容 | 适合谁读 |
| --- | --- | --- |
| [docs/VISION.md](docs/VISION.md) | 定位、五锚点、非目标、成功判据 | 所有人，先读 |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | 组件图、进程模型、插件状态机、故障域 | architect / implementer |
| [docs/CORE.md](docs/CORE.md) | 15 个内核模块 + 3 个支撑小节（共 18 节）的职责、输入输出、失败模式、不做什么；71 个端点（64 业务 + 7 store，含 ADR-0056 的 3 条 system/restart·config 与 ADR-0057 的 1 条 auth/captcha） | 改内核的人 |
| [docs/GLOSSARY.md](docs/GLOSSARY.md) | 术语表：五锚点、插件类型、能力、预算、角色的准确定义 | 所有人，写文档前先对齐用词 |
| [docs/PLUGIN-PROTOCOL.md](docs/PLUGIN-PROTOCOL.md) | UDS + 4B 长度前缀 + JSON、8 MiB 帧上限、方法表、错误码、生命周期 | 写插件 / 写 supervisor |
| [docs/RESOURCE-MODEL.md](docs/RESOURCE-MODEL.md) | 预算表、cgroup v2 落地、度量口径、超预算处置 | 做资源门禁的人 |
| [docs/DATA-MODEL.md](docs/DATA-MODEL.md) | config.yaml schema、bbolt bucket/key、日志轮转、备份恢复 | 改存储 / 部署 |
| [docs/FRONTEND.md](docs/FRONTEND.md) | 主壳路由、插件前端契约、暗色令牌、go:embed 构建 | 前端 |
| [docs/SECURITY.md](docs/SECURITY.md) | 威胁模型、鉴权会话、CSRF、能力校验点、隔离手段 | 安全 / red-team |
| [docs/DECISIONS/](docs/DECISIONS/) | ADR：每个不可逆选择的备选对比、后果与复审条件 | 想改设计前先读 |
| [docs/ROADMAP.md](docs/ROADMAP.md) | M0–M4 目标、交付物、退出条件、依赖图 | 排期 / 验收 |
| [docs/PLAN.md](docs/PLAN.md) | M0 WBS、后续 sprint、DoD 四维、验收命令 | 开工前 |
| [docs/MILESTONE-M0.md](docs/MILESTONE-M0.md) | 本次交付文件级清单与可执行验收标准 | 验收时 |
| [.agents/README.md](.agents/README.md) | agent 体系为什么存在、角色总览、产物地图 | 新加入的 agent |
| [.agents/WORKFLOW.md](.agents/WORKFLOW.md) | Kore Loop 七阶段门禁、讨论协议、状态机 | 每个任务 |
| [.agents/QUALITY-GATES.md](.agents/QUALITY-GATES.md) | G1–G10 门禁命令与分层 | 交付前 |

## 开源

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Kore 以 **MIT** 协议开源。**版权人**是 [`pengtang1024`](https://github.com/pengtang1024)（自然人），**仓库归属**是 GitHub 组织 [`kore-pl`](https://github.com/kore-pl)——两者是不同概念，Go module 路径仍是 `github.com/pengtang1024/kore`（见 [ADR-0024](docs/DECISIONS/0024-repo-topology-and-gitea.md)）。内核、索引与 24 个插件仓放同一份 `LICENSE`；治理规则（贡献、决策、发版、安全披露）唯一真源见 [docs/OPEN-SOURCE.md](docs/OPEN-SOURCE.md)。

**25 个兄弟仓统一九件套**（24 个插件仓 + `kore-plugins`：`CONTRIBUTING` / `SECURITY` / `CODE_OF_CONDUCT` / `AGENTS` / PR 模板 / issue 模板三件 / `ci.yml` / README 开源段）：唯一真源是 `scripts/plugin-templates/`，幂等同步 `bash scripts/plugin-oss-sync.sh`，跨仓校验 `bash scripts/plugin-oss-check.sh`，并由 `make check` **第 13 段**逐仓复核（口径见 [OPEN-SOURCE.md §3–§4](docs/OPEN-SOURCE.md)）。

- **如何贡献**：[CONTRIBUTING.md](CONTRIBUTING.md)——PR 即按 MIT 授权（inbound = outbound），**不要求 CLA**，签名用 `git commit -s`（DCO）；行为准则见 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。
- **安全披露**：[SECURITY.md](SECURITY.md)（披露流程，72 小时确认 / 90 天协调披露）与 [docs/SECURITY.md](docs/SECURITY.md)（安全设计）——**两者不要混**。
- **本项目不收集任何遥测**：无账号、无上报、无隐藏出网；空载 `ss -tnp` 为空。CI 只在主干 / tag / PR 上跑（少触发），与遥测无关——省的是 runner 分钟，不是数据。

## License / Contributing / Security

- [License](LICENSE) — MIT，版权人 `pengtang1024`
- [Contributing](CONTRIBUTING.md) — 开发环境、提交规范、PR 要求与 G-01 ~ G-25 门禁清单
- [Security](SECURITY.md) — 漏洞披露流程；安全设计见 [docs/SECURITY.md](docs/SECURITY.md)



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
