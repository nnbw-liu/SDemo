# ModelHost：统一模型能力网关（设计）

> 状态：**方案已定（2026-12-17）**；子仓 [`ModelHost/`](../ModelHost) 已立（2026-12-23），M0 + M1 本地能力已落地（见 [M1 验证](../ModelHost/docs/modelhost-m1.md)），应用接入进行中；线协议见 [contracts/model-host-protocol.md](contracts/model-host-protocol.md)。
> 关联：[跨产品联动](integration.md) · [落地地图](product-map.md) · [多仓布局](repository-layout.md) · [Hub 连接协议](contracts/hub-protocol.md) · [ASR 中继草案](contracts/asr-relay.md) · [工作台规划](workbench-roadmap.md)

---

## 1. 结论

**给工作台加一个根级共享服务 `ModelHost`：本地模型由它加载/初始化/推理，云端模型由它存 Provider/Key 并转发；对外统一给标准 OpenAI 兼容接口 + 少量 `/v1/ext/*` 扩展。应用只持 per-app token，不持模型凭证。**

同时保留一条底线：**DesktopAgent 仍是可独立运行的 AI 应用**——它保留自己的 Provider/Key 直连云端的能力，不依赖 ModelHost 才能聊天或调工具；ModelHost 只是它的一个可选 OpenAI provider。

被否掉的两个方案：

| 方案 | 否决原因 |
| --- | --- |
| 塞进 DesktopAssembly（Hub） | Hub 是宿主控制面：铁律「零业务数据 / 零模型凭证 / 不认识具体应用」；强模型 OOM/崩溃会拖垮所有组件窗口与托盘；现行 `hub-protocol` 明确不包含模型调用 |
| 云端通知各应用、应用直接持 Key 调厂商 | 违背「`Apps/*` 零模型凭证」；Key 散落、配额/计费/审计/重试各自一套、厂商 `apiShape` 适配重复实现、隐私确认无法统一强制 |

---

## 2. 定位与职责边界

```
Meeting / KB / Planner / DesktopAgent ──► ModelHost（127.0.0.1 + per-app token，OpenAI 兼容）
                                            ├─ 本地：llama.cpp / whisper.cpp / embedding / rerank
                                            └─ 云端：Provider+Key 转发 + 适配 + 用量/审计

DesktopAgent ──（自有 Provider/Key 直连云端）──► 云端     ← 保留；不依赖 ModelHost / Hub
DesktopAssembly（Hub）── 只发现/列出 ModelHost（普通 app），不碰模型流量、权重、Key
```

| 角色 | 拥有什么 | 不做什么 |
| --- | --- | --- |
| **ModelHost**（根级进程，和 `Kb/` 平级） | 本地模型权重与运行时、云端 Provider/Key、别名/路由、ACL、限额、用量/审计、OpenAI 兼容面 | 不做智能体编排/上下文/工具审批；不存应用业务数据；不代理 Hub 流量 |
| **DesktopAgent** | 自身 Provider/Key、模型路由、上下文预算、工具与审批、会话 | 不依赖 ModelHost 才可用；不向其它应用转发云模型（云端统一走 ModelHost） |
| **DesktopAssembly** | 常驻托盘、应用发现/拉起、组件窗口、布局、目录 MCP | 不加载模型、不持 Key、不代理推理；对 ModelHost 的知识仅是「又注册了一个 app」 |
| **`Apps/*`（Planner / Meeting）** | 各自业务数据与 MCP；**零模型凭证** | 不引厂商 SDK、不存 Key/云端地址、不直连云端 |

> 层级判据沿用 [repository-layout.md](repository-layout.md) §3.1：ModelHost 有独立进程、独立数据目录、要单独发版，且写面服务所有应用——所以是**根级**，不放 `Apps/`。它类似 KB 的「共享数据面服务」，但方向相反：KB 被写，ModelHost 被调。

---

## 3. 为什么是「统一入口 + 双宿主」

1. **应用只需要一种客户端**：只用标准 OpenAI 接口（`/v1/chat/completions`、`/v1/embeddings`、`/v1/audio/transcriptions`、`/v1/models`）；不需要知道厂商、`apiShape`、本地还是云端。
2. **Provider 适配只写一次**：`deepseek-asr`、`volc-asr`、`openai-audio` 等非 OpenAI 形状的转换都在 ModelHost；应用与服务端解耦。
3. **本地权重一份、调度一处**：Meeting 的 whisper/Qwen3、KB 的 embedding、Planner/Meeting 的总结共用 ModelHost 的模型仓与队列，避免多份权重、多个进程抢 GPU/CPU。
4. **Agent 不空壳**：Agent 的不可替代性是编排/上下文/工具/审批/会话；模型接入是它的输入而不是外包项。保留自有云端 Provider 后，ModelHost/Hub 都不在时它仍是完整 AI 应用（与 [hub-protocol](contracts/hub-protocol.md) §1.1/§7.3 一致）。
5. **凭证边界清晰可审**：只有两个根级宿主可持有模型凭证——DesktopAgent（自身推理，独立可用）与 ModelHost（共享能力 + 云端转发）。`Apps/*` 永远只见 per-app token。

---

## 4. 能力面

线协议细节（请求/响应/错误/限额/验收）统一在 [contracts/model-host-protocol.md](contracts/model-host-protocol.md)。概要：

| 能力 | 端点 | 备注 |
| --- | --- | --- |
| 对话 / 总结 / 翻译 / 提示词生成 / 工具调用 | `POST /v1/chat/completions` | 标准 OpenAI；支持 `stream`、`tools`、`image_url`、`input_audio`（后端支持时） |
| Embedding | `POST /v1/embeddings` | 标准 OpenAI |
| ASR（短音频同步） | `POST /v1/audio/transcriptions` | 标准 multipart；`verbose_json` 带 segments |
| TTS | `POST /v1/audio/speech` | 预留，未实现返回 501 |
| 模型发现 | `GET /v1/models` | 按 appId 过滤；别名 + 附加 `sdemo.capabilities/backend` |
| Rerank（非标准） | `POST /v1/ext/rerank` | Cohere/vLLM 形状的命名空间扩展 |
| 长任务（长音频/长生成） | `/v1/ext/jobs` | queued/running/succeeded/failed/cancelled；结果保留 24h |

规则：

- **模型是逻辑别名**（如 `chat.default`、`embed.default`、`asr.local`、`asr.cloud`）；别名→本地引擎或云端 Provider+真实模型由 ModelHost 配置映射，应用不感知厂商。
- **本地/云端不静默切换**：别名明确选型；失败由应用决定改调哪个别名或改异步任务。
- **云端需显式确认**：调 `backend=cloud` 别名必须带 `X-SDemo-Cloud-Consent: confirmed`（应用在用户确认该次/该会话上云后才设置），否则 `403 MODELHOST_CONSENT_REQUIRED`；不静默把本地请求改发云端，也不在云端厂商间静默回退。
- **异步任务**承接整场会议转写等长耗时请求，避免同步超时；任务归属、查询、取消都按 appId 隔离。

### 4.1 各产品怎么用

| 产品 | 调用 | 说明 / 迁移 |
| --- | --- | --- |
| **Meeting** | `asr.local` / `asr.cloud`（含长音频异步任务）、`chat.default`（翻译/总结） | 现阶段进程内 `WhisperCppProvider` / `Qwen3AsrProvider` 可保留为 ModelHost 不可用时的回落；后续把 `IAsrProvider` 实现改为调 ModelHost 别名。会议分析现有 Agent claim 队列可继续，或后续简化为 ModelHost 调用 + 本应用 MCP 写回 |
| **KB** | `embed.default`、`rerank.default`、`chat.default` | 向量/重排索引仍存 KB 自己的库；嵌入与重排计算交 ModelHost。扫描件 OCR 现有 `/v1/derivations` + Agent 链路暂不迁 |
| **Planner** | `chat.default` | 总结任务、按任务生成提示词；不持 Key、不直连云端 |
| **DesktopAgent** | `chat.default` / 本地别名（可选）+ 自有 Provider 直连 | 设置里加「本机 ModelHost」OpenAI provider 预设（`apiBase` + `sdemo.agent` token）；保留原有云 provider 与路由；ModelHost 不在时自动按原路径走云端 |

---

## 5. 凭证与铁律修订

[AGENTS.md](../AGENTS.md) 铁律 3 与原表述「只有 DesktopAgent 持有 Provider 与 Key。任何应用里出现 `ApiKey` / `IChatClient` 都是错的」修订为：

> **应用零模型凭证**：`Apps/*` 不出现厂商 SDK、云端 Provider 端点/Key；只允许经 ModelHost 回环接口（per-app token）调用模型能力。允许持有模型凭证的只有两个根级宿主：**DesktopAgent**（自身推理，必须脱离 ModelHost/Hub 也可用）与 **ModelHost**（本地权重 + 共享云端 Provider/Key）。

配套口径：

- **per-app token 不是模型凭证**；它只证明调用方是哪个应用、决定 ACL/配额/审计归属。
- 应用侧若需要便利客户端，优先用共享的 `SDemo.ModelHost.Client`（见 §10 待决），而不是在 `Apps/*` 里引 OpenAI/厂商 SDK 或裸 `IChatClient`。
- 同一 Provider 可能在 Agent 与 ModelHost 各配一份（互动账号 vs 共享后台账号），这是有意的配额/计费角色分离；UI 可做一次性「从 Agent 导入配置」复制，**不建立运行时依赖**。
- 已有 `docs/integration.md` X-14 / 新增 X-20、`product-map.md`、`repository-layout.md`、`README.md`、`workbench-roadmap.md` 已同步修订。

---

## 6. 数据与目录

沿用「安装与数据分离、进程级数据不进漫游目录」的既有约定：

| 内容 | 路径 | 说明 |
| --- | --- | --- |
| 配置/别名/用量/审计 | `%APPDATA%\SDemo\ModelHost\modelhost.db` | SQLite；只存元数据，不存 prompt/正文/音频 |
| 云端密钥 | `%LOCALAPPDATA%\SDemo\ModelHost\secrets.dat` | DPAPI（CurrentUser）加密；不进漫游、不进仓、不进日志、永不下发 |
| 本地模型权重 | `%LOCALAPPDATA%\SDemo\ModelHost\models\` | 含 `models.json`（sha256 清单）；模型文件不入库；可由 pack 脚本/用户导入 |
| 异步任务临时文件 | `%LOCALAPPDATA%\SDemo\ModelHost\jobs\` | 终态后默认保留 24h |
| 运行期文件 | `%LOCALAPPDATA%\SDemo\Hub\apps\sdemo.modelhost.json` | 按 hub-app schema；追加 `tokenDirectory` / `apiBase` / `modelHostProtocolVersion` |
| per-app token | `%LOCALAPPDATA%\SDemo\Hub\apps\sdemo.modelhost\tokens\<appId>.token` | 明文一行，ACL 仅当前用户；轮换后旧 token 立即失效 |
| 日志 | `%LOCALAPPDATA%\SDemo\logs\modelhost.log` | 只记 id/元数据/错误码，遮罩 Key，不记正文；10 MB 轮转 |

---

## 7. 安全、审计与隐私

- 只监听回环；拒绝非回环 Host；`/v1/*` 全部 Bearer token；token 绑定 appId。
- Key 只存在 `secrets.dat`；任何接口/错误/日志/`/v1/models` 不回传 Key、密钥路径或上游完整错误体。
- 云端出站必须显式确认；默认别名配置为本地时不触网。
- 审计记 `appId/requestId/别名/backend/usage/costCny/是否云端/是否确认/状态/耗时`；`costCny` 缺价目时为 `null`。**绝不记正文**。
- 下载的模型权重校验 sha256；上游返回的错误脱敏后映射为协议错误码。
- 本地推理引擎（llama-server 等）用子进程隔离，单引擎崩溃可重启，不拖垮 ModelHost/应用；本地队列按优先级调度，支持取消与背压。

---

## 8. 生命周期与降级

- **启动**：ModelHost 先按普通根级应用由用户/托盘启动（沿用 Hub「不自动拉起」规则）；启动后写 `sdemo.modelhost.json`、签发缺失 token。是否由 Hub `ensure` 自动拉起属于 `hub-protocol` 变更，不在 v0，列入 §10 待决。
- **发现**：应用读运行期文件与自己的 token 文件；文件不存在/探活失败视为不可用。
- **降级**：
  - Meeting：本地进程内 ASR 保留为回落；云端不可用就提示或排队；
  - KB：无 ModelHost 时退回关键词/FTS，embedding/rerank 不可用要显式提示；
  - Planner：AI 功能显示不可用，不影响待办/日历；
  - DesktopAgent：ModelHost 不在时继续用自有云端 Provider，完全不受影响。
- **故障**：ModelHost 挂掉或重启后 token 文件保持有效（按文件/DB 校验）；引擎子进程可独立重启；用量/审计幂等按 `requestId` 去重。

---

## 9. 分期落地

| 阶段 | 内容 | 验收 |
| --- | --- | --- |
| **M0 契约 + 骨架** | 立 `ModelHost/` 根级仓（`Contracts/Core/CloudProviders/LocalRuntimes/Host` 模板）；回环 HTTP + per-app token + 运行期文件 + SQLite 配置/审计；`/v1/models`、`/v1/chat/completions`（本地 llama.cpp + 云端转发）、`/v1/embeddings`；密钥 DPAPI | 协议 §11 M-01/02/03/04/05/08/09/11 过；OpenAI SDK 可用；Hub 能发现/列出 ModelHost |
| **M1 本地能力补齐** | 本地 embedding / rerank、ASR（whisper.cpp / Qwen3）接入；优先级队列与取消；首批客户端：Planner 总结/提示词、KB embedding、Meeting 翻译；Agent 增加 ModelHost provider 预设 | 三应用零凭证接入；Agent 在 ModelHost 关闭时仍正常工作 |
| **M2 扩展与长任务** | `/v1/ext/rerank`、`/v1/ext/jobs`（长音频异步）、TTS 预留；KB rerank、Meeting 云端长转写接入；`costCny` 价目表与配额 | 协议 §11 M-06/07 过；长会议转写可取消/查询 |
| **M3 收敛** | 评估把 Meeting 进程内 ASR 主路径迁到 ModelHost 本地别名（保留回落）；共享客户端包形态定稿；模型仓/UI 完善 | 权重只留一份；计量与审计完整 |

> 实现顺序按「先本地、后云端转发、再接长任务」推进：本地阶段完全不碰 Key 归属，最先把接口形状与调度验证扎实。

---

## 10. 未决事项（实现前拍板）

| # | 议题 | 建议 |
| --- | --- | --- |
| Q1 | 应用侧共享客户端交付形态 | 4 个调用方（Meeting/KB/Planner/Agent）→ 值得在 `Shared/` 立薄包 `SDemo.ModelHost.Client`；先定 OpenAI 形状 DTO，避免应用各自引厂商 SDK |
| Q2 | ModelHost 启动/保活 | v0 手工/Hub 用户触发启动；若需要 Hub `ensure` 自动拉起，单独改 `hub-protocol` 并评审 |
| Q3 | 云端自定义参数（热词之外） | v0 只接受标准字段 + `prompt`；确需时以 `sdemo` 命名空间扩展写入本契约，不偷偷加字段 |
| Q4 | OCR/视觉能力归位 | KB OCR 留现有链路；视觉理解走 `vision.default`（chat 多模态）；是否加 `/v1/ext/ocr` 待 KB 需要时再定 |
| Q5 | Agent 与 ModelHost 同 Provider 配置重复 | 先允许各自配置（不同账号/配额），UI 提供一次性导入复制；不做共享密钥仓（除非后续痛点明确） |
| Q6 | 异步任务结果文件是否加密/落盘粒度 | 默认落 `%LOCALAPPDATA%` + 当前用户 ACL，24h 过期；有需求再上 DPAPI |
