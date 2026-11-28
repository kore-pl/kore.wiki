# kore · 配置

kore 的配置分两层：**内核配置 `config.yaml`**（单文件、全明文、0600）与**插件配置**（各插件自己的配置 / 状态目录）。内核配置的键名唯一真源是仓库 [docs/DATA-MODEL.md §3](https://github.com/kore-pl/kore/blob/main/docs/DATA-MODEL.md)（本页只做门面摘要，不复制全部字段表）；安全阈值口径见 [docs/SECURITY.md](https://github.com/kore-pl/kore/blob/main/docs/SECURITY.md)。最小可跑配置与凭据生成步骤见仓库 [QUICKSTART.md](https://github.com/kore-pl/kore/blob/main/QUICKSTART.md)。

> 任选项写错（必填缺失、状态不一致、取值越界）一律**拒绝启动、退出码 2**，并在 stderr 指明文件与键路径——不存在"悄悄用默认值继续跑"。

## 1. 配置文件位置与解析优先级

- 路径解析：`KORE_CONFIG` 环境变量 > `--config <path>` > profile 默认路径（设了 `KORE_HOME` 即 `$KORE_HOME/config/config.yaml`，否则 `/etc/kore/config.yaml`）。
- **`serve` 与 `admin-password` 必须用同一个 `--config`**：两命令解析优先级一致，混用会把哈希写进 A 文件、serve 读 B 文件，导致登录永远 401。
- 相对路径按**配置文件所在目录**解析（与启动目录无关）；建议写绝对路径。
- 权限固定 `0600`：口令哈希只存哈希，明文不落盘、不进日志。
- 热更：除明确标注"冷字段"的键外，多数键可 `SIGHUP` 热更；冷字段改后需重启内核生效（见下文逐项标注）。

## 2. 监听与 socket（`server.*`）

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `server.addr` | `""` | 空 = **只开 UDS**、不监听 TCP。非空必须是 `host:port`，MVP 只接受 `127.0.0.1:<port>`；写 `0.0.0.0` 被配置校验拒绝（远程访问要经反向代理，且内核不终结 TLS）。 |
| `server.socket` | `/run/kore/kore.sock` | 主壳管理入口 UDS，父目录启动时创建（0700）。连上仍要会话，登录门不被文件权限绕过（ADR-0043）。 |
| `server.tls` | `false` | MVP 固定 off；置 `true` 启动拒绝并提示走反向代理终结 TLS。 |

浏览器面板默认地址 `http://127.0.0.1:8787/`（需显式写 `addr: "127.0.0.1:8787"` 才开 TCP）。

## 3. 凭据与会话（`auth.*`）

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `auth.admin_username` | `admin` | 单管理员**标识符**（非秘密，不进 state.db）；缺失/空归一 `admin`。**冷字段**（SIGHUP 不热更，改后重启）。v1 不可经 UI 修改。 |
| `auth.admin_password_hash` | `""` | 空 = 首次启动生成 24 字符随机口令、写回 PBKDF2 哈希并置 `initialized: true`；非空必须是 `pbkdf2-sha256$600000$<salt>$<key>` 存储串。更新 / 升级安装**绝不重新生成或覆盖**已有哈希（ADR-0055 §8）。 |
| `auth.initialized` | `false` | 首次生成口令后置 `true`，再次启动不再打印临时口令。`true` 但哈希为空 = 状态不一致，拒绝启动。 |
| `auth.session_ttl` | `168h`（7 天） | 范围 1m–720h。滑动续期阈值 `min(24h, ttl/2)`，绝对上限 30 天；**冷字段**。 |
| `auth.cookie_secure` | `auto` | `auto`\|`true`\|`false`。`auto` 按 TLS / 回环转发头逐请求判定；`true` 恒加（纯 HTTP 会登不上），`false` 恒不加（HTTPS 下 WARN）。 |

首启凭据：全新实例在 TTY 下终端只打印一次明文口令 + 文件路径；非 TTY（systemd / journald / CI）只打印凭据文件路径 `<install>/data/initial-admin-credential`（0600），不在日志里留明文。首登改密是建议（可跳过）；忘记口令只能走 CLI `kored admin-password --set --config <同一路径>`，没有 Web 找回。登录失败防护（验证码挑战 + 递增延时）见 SECURITY §16.2。

## 4. 路径与索引（`paths.*`）

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `paths.state_dir` | `/var/lib/kore` | 必须可写；含 `state.db`、`plugins/`、`tasks/`。 |
| `paths.log_dir` | `/var/log/kore` | 必须可写；插件日志子目录在此。 |
| `paths.run_dir` | `/run/kore` | 0700；主壳与各插件 socket 落此。 |
| `paths.plugin_dir` | `<state_dir>/plugins` | 未显式设置时派生；`KORE_PLUGIN_DIR` 可覆盖。解包目标。 |
| `paths.index_dir` | `/var/lib/kore/index` | **插件索引仓路径**（`plugins.json` + `plugins.json.sig`）；必须可写，空值拒绝启动。商店真源在 `kore-plugins` 索引仓，`/var/lib/kore/store/index.json` 只是离线副本、丢了可删。 |

> 换索引验签公钥必须重启 kored：公钥编在二进制里，旧进程仍用旧公钥验新签名 → 商店全部 401（见 docs/RUNBOOK.md §1）。

## 5. 日志 / 资源 / 签名开关

- `log.level`：`debug`\|`info`\|`warn`\|`error`（默认 `info`）；`log.rotate.max_size_mb` 1–100（默认 10）、`max_backups` 1–20（默认 5）。
- `resources.defaults.memory_mb` 4–12（默认 12）、`cpu_quota` `"10%"`–`"100%"`（默认 `"50%"`）、`pids_max` 16–512（默认 128）——info.json 未声明时的兜底。
- `resources.enforce`：默认 `true`；`false` = 只监控不写 cgroup 限额（无 cgroup 时自动降级）。
- `resources.resident_max` 1–3（默认 2）：resident 插件独占上限；3 = 放弃槽位保护；**冷字段**。
- `plugins.allow_unsigned`（默认 `true`，MVP）：**插件包签名**，M4 起默认 false。
- `store.allow_unsigned`（默认 `false`，零值、刻意不在 `Default()` 中设置）：**索引仓签名**（M2 ed25519）。只可显式配置，为 true 允许未签名/验签失败的索引并写 WARN 审计。与 `plugins.allow_unsigned` 作用对象完全不同，不得混用。
- `plugins.autostart`：`string[]`，元素必须是已安装插件 id，按序拉起；默认空（不硬编码任何插件）。

## 6. 备份与旧版本清理阈值（`backup.*`）

内核侧的 `backup.*` 管的是**插件旧版本目录清理**（ADR-0059 §3.5），与备份插件的备份包策略是两回事：

| 键 | 默认 | 范围 | 说明 |
| --- | --- | --- | --- |
| `backup.keep_count` | `2` | 1–10 | `<plugin_dir>/<id>/` 下旧版本目录保留份数；保底保留当前版本 + 1 份可回滚版本（清理层强制）。**冷字段，需重启生效**。 |
| `backup.max_disk_bytes` | `268435456`（256 MiB） | 1 MiB–1 GiB | 旧版本目录合计字节上限，超限触发清理；**冷字段，需重启生效**。 |

清理不启定时器（G-19）：由装配层在插件 reload / 内核 finalize 成功后同步触发一次；只删严格三段数字版本目录，`.prev` / `.bak-<ts>` / `.staging` 永不删；每次触发（含无删除）写审计 `market.backup.clean`，清理失败不使已成功的安装回滚。

**备份插件（`kore-plugin-backup`）自己的路径白名单**在插件配置里，`allow_roots`（默认 `["/var/www","/etc/kore"]`，每项绝对路径）是备份源路径白名单根，`dir`（默认 `<state>/backups`）是备份包落盘目录；`paths[]` / `target_dir` 必须在白名单下，祖先符号链接解析后二次校验。保存即生效，**不需要重启**（见 docs/PLUGIN-CONFIG.md §7.2）。

## 7. 安全阈值与审计（`security.*` / `audit.*`）

- `security.login_rate_limit.attempts`：默认 5（1–20）；`window` 默认 `60s`（10s–1h）；`lock` 默认 `300s`（30s–24h）——`lock` 是惩罚记忆窗口，不是硬锁定时长。实现口径为「先校验口令、再对错误口令收费」：正确口令任何时刻 0 延迟放行，错误口令 1s→2s→4s→…→30s 递增（SECURITY §3.5 / §16.2）。
- 两项默认关闭的可选加固（面板「安全」页开启，状态存 bbolt `security` 桶）：TOTP 两步验证（RFC 6238 / 6 位 / 30s，10 个单次恢复码）、登录 IP 白名单（CIDR，fail-closed）；另有 API token（`read` / `admin` 两档，TTL 默认 90 天、上限 365 天，可选 `allowed_cidrs` 来源绑定）。
- `audit.invoke_all`：默认 `false`（只审计需要 admin 的写/管理类 invoke，防日志爆炸），`true` 全量（调试用），SIGHUP 热更。
- `audit.retention` 默认 `2160h`（90 天，24h–8760h）；`audit.clean_enabled` 默认 `true`；`audit.clean_interval` 默认 `6h`；`audit.clean_batch` 默认 1000；`audit.max_records` 默认 100000（0 = 不按量封顶）——四项清理参数**冷字段，需重启生效**，复用 scheduler 单 ticker 内置任务 `builtin-audit-clean`，不新增定时器（ADR-0044）。设 `clean_enabled: false` 可回到严格零 ticker，代价是审计无界增长。
- `cert_renew.enabled` 默认 `false`（唯一允许的常驻定时器开关，关闭时内核不创建任何 ticker）；`cert_renew.interval` 默认 `6h`（1h–24h，仅 enabled 时生效）。内核不做 ACME、不联网，到点只标记 `cert.renew_due`。

## 8. 最小可跑示例

```yaml
# ./kore-quickstart.yaml —— 浏览器访问本机面板的最小配置
server:
  addr: "127.0.0.1:8787"        # 空字符串则只开 UDS
auth:
  session_ttl: "12h"
  cookie_secure: "auto"
paths:
  state_dir: "./kore-state"     # 隔离状态目录，首次启动自动创建
  run_dir:   "./kore-run"
  log_dir:   "./kore-log"
```

首次启动：`./bin/kored serve --config ./kore-quickstart.yaml`；完整字段表与注释示例见仓库 [docs/DATA-MODEL.md §3.2](https://github.com/kore-pl/kore/blob/main/docs/DATA-MODEL.md)。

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
