# kore · 常见问题

内容忠实摘自仓库 [README.md](https://github.com/kore-pl/kore#readme)。

## 资源承诺

| 承诺 | 硬红线（判未完成） | 目标（争取，不判） |
| --- | --- | --- |
| 空载进程数 | 1 个主壳（`kored`） | — |
| 同时常驻插件 | ≤ 3 个（22 个插件全装也按需唤醒，不常驻） | 1–2 个 |
| 主壳空载内存 | ≤ 16 MiB（硬红线） | 8 MiB（目标） |
| 常驻插件内存 | 单 ≤ 24 MiB / 合计 ≤ 48 MiB（硬红线） | 单 12 MiB / 合计 24 MiB（目标） |
| 空闲 CPU | 空载 60s CPU 时间 ≤ 60ms（0.1%，无轮询） | ≈ 0 |

这是设计约束，不是营销数字：每个里程碑用 `make idle` + `ps` 实测，**超硬红线按未完成论处（G-03 / G-19）；红线与目标之间只记 WARN + 趋势，不返工**（ADR-0016）。

## 参与方式

Kore 由 6 个固定角色的 agent 协作推进：lead 拆解与验收、architect 定边界、implementer 实现、verifier 独立复跑门禁、red-team 蓝军攻击、scribe 维护文档与复盘。
所有任务都走 Kore Loop 七阶段：提案 → 双评审 → 拆解 → 实现 → 验证 → 蓝军 → 归档复盘，产物落文件而不是停在对话里。
入口、角色卡与反模式清单见 [.agents/README.md](.agents/README.md)；开工前先读根 [AGENTS.md](AGENTS.md)。
**插件开发请去对应的 `kore-plugin-<id>` 仓库**；本仓库只收内核与协议 SDK，跨仓库改动按变更集登记（见 [.agents/WORKFLOW.md](.agents/WORKFLOW.md)）。

## 原则

- **开源**：代码可见可改，没有闭源黑盒。
- **无厂商锁**：不绑定云服务、不绑定商业控制面，换台机器照样跑。
- **无遥测**：不上报任何使用数据，出网连接为零。
- **配置明文**：YAML 明文，看得懂、改得动、可版本化。

## 支持本项目

如果 Kore 帮你省下了折腾面板的时间，欢迎给仓库点一个 ⭐ star——这是最简单也最直接的鼓励，也让更多人能找到它。想一起改进的话，从 [CONTRIBUTING.md](CONTRIBUTING.md) 入手。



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
