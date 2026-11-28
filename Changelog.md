# kore · 变更记录

本页是仓库门面的变更索引。**完整、权威的更新日志以仓库 [CHANGELOG.md](https://github.com/kore-pl/kore/blob/main/CHANGELOG.md) 为准**（Keep a Changelog 格式，语义化版本）；本页只列最近版本要点与文档导航，不复制全文。

> 文档同步留痕（round51）：本页「当前状态」原停留在早期里程碑的骨架口径（称零业务代码、构建不可运行），与仓库 `CHANGELOG.md [0.1.5]`、可执行的 [QUICKSTART.md](https://github.com/kore-pl/kore/blob/main/QUICKSTART.md) 漂移；2026-11-28 按当前真实现状订正为当前版本口径（官网对标报告 `.agents/verify/website-parity-r51.md`）。

## 当前状态

**当前内核版本 v0.1.5（2026-11-28，patch/fix）**：`make build` 产出可运行的 `bin/kored`，首次启动生成一次性管理员口令、浏览器登录面板后即可操作（[QUICKSTART.md](https://github.com/kore-pl/kore/blob/main/QUICKSTART.md) 从零到登录约 5 分钟）。v1.0 = Linux GA；macOS 12+ / Windows 10 1809+ 为 preview（隔离与限额降级）。安装/升级/备份恢复见 [docs/OPERATIONS.md](https://github.com/kore-pl/kore/blob/main/docs/OPERATIONS.md)。

版本口径提示：0.1.x 系列的 patch 既可能是真 bug 修复，也可能是在 24 个插件仓 `requires_kore` 上界 `<0.2.0` 约束下以 patch 发布的兼容性折中（如 0.1.2 含新功能但按 patch 发布），逐版本动机见仓库 CHANGELOG 每条的引用块说明。

## 最近版本要点

| 版本 | 日期 | 类型 | 要点（详见仓库 CHANGELOG） |
| --- | --- | --- | --- |
| **0.1.5** | 2026-11-28 | fix / patch | round51 真实上手演练发现的 3 个 P1 可用性卡点修复：备份页「最近作业」表头 `TypeError`（有作业记录时渲染失败）改为创建真实 DOM 节点；`store/install` 响应新增 `enabled` 状态与白话提示（装完默认"只装不启"，到「软件商店 → 插件管理」启用）；未启用插件的 invoke 错误文案改为用户能懂的话，内部 API 路径只进日志。 |
| **0.1.4** | 2026-11-28 | perf / patch | 跨 key 全局逐条审计预算，修复 0.1.3 的 deny 突发在 key 轮转下 p95 回弹（69–78ms → 10–14ms，回到 ≤50ms 硬红线）；审计守恒与 fail-closed 不变。 |
| **0.1.3** | 2026-11-28 | perf / patch | `capability.denied` 出口接突发合并器（同键 1s 窗口前 10 条逐条、第 11 条起合并，MAX_MERGE=1000 转逐条），告警同源聚合；新增 `audit.max_records` 按量上限封住高频拒绝的磁盘 DoS；消除认证后低权 DoS 的审计写放大。 |
| **0.1.2** | 2026-11-27 | feat（兼容性折中按 patch 发布） | API token 可选 IP/CIDR 绑定 + `PUT /api/v1/security/tokens/{id}`（端点 72→73）；静默自更新链落地（UDS-only 专用端点 + 进程内更新编排 + 批量更新编排器 + scheduler `update.check` 内置任务 + 用户显式启用的更新源，默认关闭、零出站）。 |
| **0.1.1** | 2026-11-26 | 首个发布版本 | 覆盖 M0（文档与骨架）与 M1（内核骨架 + 首个插件）；公开 SDK `pkg/pluginapi` v0.2.0/v0.3.0（受控写 `file_write` / 受控删除 `file_delete`）；通知通道多路外发（Webhook/邮件/企微/钉钉/飞书）；内核定时任务 scheduler；七语言文档与开源资产。**0.1.0 从未发布**，首个内核 tag 直接是 0.1.1。 |

更早期条目与逐条原始证据（含 SDK tag、门禁扩段、各次 Fixed/Security 明细）请读仓库 [CHANGELOG.md](https://github.com/kore-pl/kore/blob/main/CHANGELOG.md)；签名发行物见仓库 [Releases](https://github.com/kore-pl/kore/releases)。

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
