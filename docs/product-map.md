# 五个产品的落地地图

> 状态：索引文档，2026-10-31（多仓化之后更新）
> 用途：回答"这个产品的代码在哪、数据存哪、文档在哪、什么时候做"。
> 关联：[品牌蓝图与需求](sdemo-brand-blueprint.md) · [多仓布局](repository-layout.md) · [工作台规划](workbench-roadmap.md) · [跨产品联动](integration.md)
> 进度快照：[2026-11-16 · 会议](progress-2026-11-16-meeting.md)（按日期留档，长期事实以本表为准）

---

## 1. 一屏总表

| 产品 | 代码位置 | 数据位置 | 设计文档 | 需求编号 | 分期 |
| --- | --- | --- | --- | --- | --- |
| **DesktopAgent**（已有） | 子仓 [`DesktopAgent/`](../DesktopAgent) | `%APPDATA%\SDemo\DesktopAgent\` | [guide/projects](../DesktopAgent/docs/guide/projects.md) | — | 已交付 |
| **DesktopAssembly**（Hub） | 子仓 [`DesktopAssembly/`](../DesktopAssembly) | `%APPDATA%\SDemo\DesktopAssembly\`（仅 `apps\` `widgets.json` `settings.json`，**无业务数据**） | [requirements-v2](../DesktopAssembly/docs/requirements-v2.md) · [ui-v2](../DesktopAssembly/docs/ui-v2.md) · [hub-protocol](contracts/hub-protocol.md) · [widget-contract](contracts/widget-contract.md) | FR-1–8（v2） | P1 |
| **sdemo.planner** | 子仓 [`Apps/Planner/`](../Apps/Planner) | `%APPDATA%\SDemo\Apps\sdemo.planner\`（`planner.db` + `exports\`） | [planner-design](../Apps/Planner/docs/planner-design.md) · [p2-verification](../Apps/Planner/docs/p2-verification.md) · [planner-mcp-surface](../Apps/Planner/docs/planner-mcp-surface.md) | PL-01–14 | P2 已验收 |
| **sdemo.kb**（数据面服务） | 子仓 [`Kb/`](../Kb)（**不在 `Apps/` 下**） | `%APPDATA%\SDemo\Apps\sdemo.kb\`（`kb.db` + `blobs\`） | [kb-design](../Kb/docs/kb-design.md) · [kb-ui](../Kb/docs/kb-ui.md) · [kb-versioning](../Kb/docs/kb-versioning.md) · [requirements](../Kb/docs/requirements.md) | KB-01–13 | P4 |
| **sdemo.meeting** | 子仓 [`Apps/Meeting/`](../Apps/Meeting) | `%APPDATA%\SDemo\Apps\sdemo.meeting\`（`meeting.db` + `meetings\{id}\audio\`） | [meeting-design](../Apps/Meeting/docs/meeting-design.md) · [requirements](../Apps/Meeting/docs/requirements.md) | MT-01–14 | P6 |
| **ModelHost**（根级共享模型网关） | 子仓 [`ModelHost/`](../ModelHost)（**不在 `Apps/` 下**） | `%APPDATA%\SDemo\ModelHost\`（配置/用量/审计）+ `%LOCALAPPDATA%\SDemo\ModelHost\`（密钥/权重/任务）+ `%LOCALAPPDATA%\SDemo\Hub\apps\sdemo.modelhost*`（运行期/token） | [model-host-design](model-host-design.md) · [model-host-protocol](contracts/model-host-protocol.md) · [M1 验证](../ModelHost/docs/modelhost-m1.md) | — | M1 本地能力 ✅（应用接入进行中） |
| **共享层**（非产品） | 还没有独立仓；方案见 [shared.md](shared.md) | 无 | [repository-layout](repository-layout.md) §7 | — | M1 |

进程级数据（端口 / token / 锁）一律在 `%LOCALAPPDATA%\SDemo\DesktopAssembly\runtime\`，不放漫游目录。

## 2. 数据与进程分布

```
%APPDATA%\SDemo\
├─ DesktopAgent\                 ← 已有：settings.json / chats\ / skills\ / plugins\
├─ DesktopAssembly\              ← 外壳（P1）
│  ├─ apps\<appId>\              ← 安装目录：app.json + widget.json + payload\
│  ├─ widgets.json               ← 组件布局（位置/层级/显隐）
│  └─ settings.json
└─ Apps\
   ├─ sdemo.planner\planner.db   ← todo + event（P2）
   ├─ sdemo.kb\kb.db + blobs\    ← 版本链 + 块 + 索引 + 原件（P4）
   └─ sdemo.meeting\             ← meeting.db + meetings\{id}\audio\（P6）

> ModelHost 例外放在根级目录：配置/用量/审计 → `%APPDATA%\SDemo\ModelHost\modelhost.db`；
> 密钥/权重/异步任务 → `%LOCALAPPDATA%\SDemo\ModelHost\{secrets.dat, models\, jobs\}`；
> 运行期与 per-app token → `%LOCALAPPDATA%\SDemo\Hub\apps\sdemo.modelhost.json` + `sdemo.modelhost\tokens\`。

> 注意：`%APPDATA%\SDemo\Apps\` 是**运行时数据**约定（按 `appId` 分目录，所有产品一致），
> 与仓库层级无关。KB 的代码仓在根级 `Kb/`，数据仍落 `Apps\sdemo.kb\`。

%LOCALAPPDATA%\SDemo\
├─ DesktopAssembly\runtime\      ← runtime.json（pid/端口/token），不可漫游
├─ ModelHost\                    ← 密钥（DPAPI）/ 本地模型权重 / 运行时 / 异步任务临时文件
└─ logs\
```

**安装与数据分离**：程序在 `apps\`，数据在 `Apps\`；卸载不删数据，升级不动库。

## 3. 各产品：已定 / 未定 / 缺口

### DesktopAssembly（Hub · P1 已实现）

- **现实（2026-11-14）**：v1 Shell 的代码与文档已整体删除（DesktopAssembly 仓 commit `0c9a4e9`），现行是 **Hub v2**：发现 / 连接 / 组件承载 / 目录 MCP / 托盘热键 / 诊断。
- **需求与设计**：[requirements-v2](../DesktopAssembly/docs/requirements-v2.md)（FR-1–8）· [ui-v2](../DesktopAssembly/docs/ui-v2.md) · [控制页](../DesktopAssembly/docs/ui-control-pages.md)
- **验收与收尾**：[requirements-v2-audit](../DesktopAssembly/docs/requirements-v2-audit.md) · 里程碑 [M0](../DesktopAssembly/docs/m0-spike.md) / [M1](../DesktopAssembly/docs/m1-hub-skeleton.md) / [M2](../DesktopAssembly/docs/m2-planner-calendar.md) / [M3](../DesktopAssembly/docs/m3-directory-tray.md) / [M4](../DesktopAssembly/docs/m4-hotkeys-tray.md) · [P0 加固](../DesktopAssembly/docs/p0-hardening.md)
- **契约**：[hub-protocol](contracts/hub-protocol.md)（2026-11-08 冻结）· [hub-app.schema.json](contracts/hub-app.schema.json)；v1 的 [host-protocol](contracts/host-protocol.md) / [widget-contract](contracts/widget-contract.md) 仅作历史参考
- **已定**：宿主只做窗口/进程/摆放，**无业务数据**；回环端点 + 进程级 token；MCP 目录服务（`list_apps` / `list_agents` / `list_mcp_servers`）；组件由应用自己渲染（Blazor Server），Hub 不加载应用 DLL；**Win+D 实测结论 A**（native 组件不会被收起，状态机兜底保留）。

### sdemo.planner（P2）

- **已实现（2026-11-01）**：五工程 + `SDemo.Planner.slnf`；`todo`/`event` 同库不同表、真实 EF migrations + FTS5；主窗口待办 CRUD、日/周/月日历与拖拽改期、回收站、草稿审阅、ICS 导出；13 个 `todo_*` MCP 工具 + 风险元数据 + 审计；桌面组件 ≤8 条。设计见 [planner-design](../Apps/Planner/docs/planner-design.md)，验证见 [p2-verification](../Apps/Planner/docs/p2-verification.md)。
- **宿主联调（2026-11-01）**：装到 `%APPDATA%\SDemo\DesktopAssembly\apps` 后被宿主发现，sha256 通过、ensure 拉起、runtime + MCP 13 工具可用、组件由宿主显示、主窗口按需打开；`tools/accept-host.ps1` 可复跑。过程中修掉安装目录误用 LOCALAPPDATA 与组件 command 路由段数错误。
- **验收（2026-11-01）**：宿主联调、组件 UIA、日历真实拖拽、ICS 导出→Outlook 真实导入全部通过；待办默认导出 `VEVENT`（Outlook 忽略 `VTODO`），`VTODO` 保留为可选任务模式。P2 已验收。
- **已定**：软删 + 7 天回收站；高风险（删除/批量≥5/清空）不可关闭审批；ICS v1 只导出、不导出 RRULE；来源由 MCP 服务端注入。
- **未做**：PL-06 只读订阅、PL-08 提醒、`calendar_*` 工具（P3/P5）；清单/标签管理 UI、事件跨天显示留后续迭代。

### sdemo.kb（P4）

- **已实现（2026-11-15，P4-a/b/c/d/e + Agent OCR）**：七工程 + `SDemo.Kb.slnf`；不可变版本链（DAG，`kb_version_parent` 多父）+ requirement 语义版本（v1.0 起、自动 minor 或显式 v2.0、可从旧版拉分支）+ `kb_merge` 多父合并；内容寻址块 + `kb_change` 变更事实；FTS5 + 2-gram 的三索引面路由；块级 / 词级 diff；引用 `docId@v<seq>#<blockId>` + `/v1/resolve` + 影响面反查；外部引用登记 `/v1/refs`（Planner 监听 link 变化立即登记/撤销）；per-app token 自动签发并收紧 ACL；回环写面 ingest / revise / merge / promote / retract；12 个 `kb_*` MCP 工具；写入方 outbox；staging TTL → 回收站 7 天 → 块/原件 GC；待归档、批量归档、存储统计与保留设置；md / txt / docx / pptx / xlsx / 文字层 pdf / 图片导入（anchor）；原件 sha256 入库；扫描件 / 图片 pending + `/v1/derivations`，DesktopAgent 用系统 OCR 按版面拆块回写后 ready；WPF + BlazorWebView 查看器七屏。79 个 KB 测试 + 984 个 Agent Core 测试覆盖验收项。
- **已定**：零模型凭证；块级操作、禁止整篇覆盖；引用必须带版本；requirement 全留 + 语义版本；笔记 30 版；`kind` 白名单；查看器选项 A（内嵌 KbServer）；会议收尾聚合归 Agent/Meeting，KB 不做跨库合并；token 明文落 `%LOCALAPPDATA%` 且 ACL 仅当前用户。
- **未做**：视觉模型 OCR（caption 已接）；向量检索（P4+）。Meeting 侧 `/v1/refs` 引用登记已接入（2026-12-17）。

### sdemo.meeting（P6）

- **已实现（2026-11-16，阶段 A + B + 领域模型 + MCP 读写面）**：10 个工程 + `SDemo.Meeting.slnf`；**schema v3**（会议/音频/run/段/元数据 + 议题/决议/候选 + `mtg_audit`，老库就地迁移）；whisper large-v3-turbo 经 Whisper.net 接通；VAD 分段（窗口打包）+ 增量落库/取消/续转；模型库；低配档自动回落；hotwords / 语言 hint / 质检告警；**主程序 P0**（`SDemo.Meeting.exe` = WPF + BlazorWebView + 进程内 MCP 单进程，双模入口，单实例，`deploy/app.json`）+ **P1 录音卡**（开始/计时/停止自动转写/进度/取消，双轨开关）+ **P2 三栏编辑**（右栏议题/决议/候选/审计，段落「标为决议/候选」带 anchor）+ **P3 KB 投影**（ingest durable、幂等键、离线补投；已与真实 sdemo.kb 联调）+ **P4 分析链路（两端）**：Meeting 队列（request/claim/finish/status）+ Agent 后台 map-reduce（claim → 取段 → 抽 → 写回 → finish）；**回环 MCP 服务**（7 读 + 6 写，写工具 medium/once 且每次落审计）。112 个测试。A5 双轨采集与 P1 真机录音待有麦克风权限的机器复验。
- **已定**：会议不隶属任何项目，用 `mtg_topic` 拆分议题、各自挂 URI；录音与转写全本地（**whisper 主力，Qwen3-ASR 升级档**）；**候选 ≠ 待办**，转待办经 DesktopAgent 中转；分析存档带 `model` + `prompt_version` 可重跑；说话人 v1 手动标注 + `IDiarizationProvider` 预留自动；录音存应用数据目录但可导出。
- **已出（文档与原型）**：[asr-runtime.md](../Apps/Meeting/docs/asr-runtime.md) v0.4（含真机性能表：whisper turbo 纯 CPU RTF≈0.65，Qwen3-0.6B RTF≈0.20）；[asr-relay 契约](contracts/asr-relay.md) 草案（**未启用**）；[界面原型七屏](../Apps/Meeting/docs/ui-mockups/README.md)；[`tools/asr-spike`](../Apps/Meeting/tools/asr-spike/README.md)。
- **未定**：云端 ASR 与升级档是否进 P6；**主力档是否该从 whisper 换成 Qwen3-0.6B**（实测快 3 倍且字错更少，已记入 asr-runtime §7.2 待阶段 B 末尾复核）；会议类型枚举是否够用。
- **缺口**：KB 侧 `kb_block.origin`（从 KB 跳回会议原文）待提跨产品契约；真机录音仍需在放开麦克风权限的机器上人工复验。P2 议题改名/refs 编辑/plannerRef 回填、P3 列表行 KB 徽章与 `/v1/refs` 登记已于 2026-12-17 收尾。

### ModelHost（根级共享模型网关）

- **定位（2026-12-17 已定）**：根级共享数据面服务（和 `Kb/` 平级，不放 `Apps/`）。**本地模型由它加载/初始化/推理；云端模型的 Provider/Key 由它保存并转发**；对外统一提供标准 OpenAI 兼容接口 + 少量 `/v1/ext/*` 扩展；应用只持 per-app token，应用零模型凭证。
- **与 Agent 的边界**：DesktopAgent **保留自有 Provider/Key 直连云端**，不依赖 ModelHost 或 Hub 才能工作；它把 ModelHost 当普通 OpenAI provider 接（可选）。Hub 只把 `sdemo.modelhost` 当普通 app 发现/列出，不碰模型流量、权重、Key。
- **已落文档**：[model-host-design](model-host-design.md)（方案/边界/数据目录/分期/待决）· [model-host-protocol](contracts/model-host-protocol.md)（发现、token、别名/ACL、OpenAI 兼容面、`/v1/ext/rerank`、异步任务、错误码、审计、验收清单）。
- **状态**：子仓 [`ModelHost/`](../ModelHost) 已立（2026-12-23）；M0 + M1 本地能力已落地（回环网关/token/ACL/审计、本地 llama.cpp OpenVINO+Vulkan、chat/embedding/rerank/ASR、调度器）；下一步应用侧客户端与 Planner/KB/Meeting/Agent 接入。验证见 [ModelHost/docs/modelhost-m1.md](../ModelHost/docs/modelhost-m1.md)。

## 4. 还缺哪几份设计文档

| 待写 | 服务于 | 什么时候需要 | 建议落位 |
| --- | --- | --- | --- |
| `planner-design.md`（event / 日历视图 / ICS / RRULE / 组件布局） | P2 | P2 开工前 | `Apps/Planner/docs/` |
| `calendar_*` 扩进 `planner-mcp-surface.md` | P2 / P3 | P2 中后期 | `Apps/Planner/docs/` |
| `shared-foundation.md`（UUIDv7 / HLC / outbox / FTS 助手 / MCP 信封） | M1 | 定共享层方案时 | `docs/`（见 [shared.md](shared.md)） |
| `sync-design.md`（op-log 格式、合并规则、冲突呈现） | P5 | P5 开工前 | `Apps/Planner/docs/` |

已写齐、可直接用的：`desktop-shell` / `widget-contract` / `host-protocol` / `kb-versioning` / `meeting-design` / `asr-runtime`（v0.3，含开发计划）/ `agent-workspace` / `sdemo-brand-blueprint` / `workbench-roadmap`；2026-12-17 新增 `model-host-design` 与 `contracts/model-host-protocol`（草案，待实现）。

## 5. 分期与依赖

```
M0 基建（已做）──► M1 共享层 ──┬──► P1 Shell ──► P2 Planner ──► P3 Agent 接 MCP
                               │                                   │
                               └───────────────────────────────────┴──► P4 KB ──► P5 同步 ──► P6 Meeting
```

- **P1** 是唯一有技术不确定性的（窗口管控 + Win+D），先做它，失败就得改口径。
- **P3** 是横切的一步：DesktopAgent 学会连 MCP server、按风险审批、解析跨应用引用。它做完之后，P4/P6 的产品才真正"可用"。
- **P5** 可以在 P4 之后任意时点插入；schema 已经预留 `revision` / 墓碑 / outbox。
- 多仓之后每个期次对应一个子仓的主线，跨仓联动需求见 [integration.md](integration.md)。

## 6. 想知道什么去哪找

| 问题 | 去哪 |
| --- | --- |
| 这个产品到底要做哪些功能 | [sdemo-brand-blueprint](sdemo-brand-blueprint.md)（DA / PL / KB / MT 编号） |
| 什么时候做、多少工作量 | [workbench-roadmap](workbench-roadmap.md) §6 |
| 代码放哪个仓、几个工程 | [repository-layout](repository-layout.md) §3–§5 |
| 现在有没有开始建 | `pwsh tools/ws.ps1 list` 与 `workspaces/<id>.json` 的 `status` |
| 数据写在哪、能不能备份 | 本文 §2 |
| 组件清单长什么样、宿主怎么拉起 | [contracts/widget-contract](contracts/widget-contract.md) / [contracts/host-protocol](contracts/host-protocol.md) |
| 某个应用的工具有哪些、谁要审批 | 各产品设计文档 + [integration](integration.md) §4 |
| 应用怎么获得本地/云端模型能力（为什么是 ModelHost、不是 Hub/应用自带 Key） | [model-host-design](model-host-design.md) · [contracts/model-host-protocol](contracts/model-host-protocol.md) |








