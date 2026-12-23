# ModelHost 模型能力协议（v0.1 草案）

> 状态：**草案 v0.1（2026-12-17）**。方向已定；ModelHost 仓开工、实现前必须走完 [契约改动流程](../integration.md) §5。
> 关联：[ModelHost 设计](../model-host-design.md) · [hub-protocol](hub-protocol.md) · [asr-relay](asr-relay.md) · [跨产品联动](../integration.md) · [落地地图](../product-map.md)
> 一句话：**ModelHost 用标准 OpenAI 接口向本机应用提供本地推理与云端转发；应用只持 per-app token，不持 Provider 与 Key，不做云端直连。**

---

## 0. 范围

本契约规定：

1. 应用如何发现 ModelHost、拿到自己的 app token；
2. 应用如何用 OpenAI 兼容接口调用本地/云端模型；
3. 模型别名的语义、按应用 ACL、云端上送的显式确认；
4. 少量非 OpenAI 标准能力的扩展端点（`/v1/ext/*`）；
5. 错误形状、限额、审计与隐私。

**不在本契约内**：

| 项 | 归属 |
| --- | --- |
| 智能体编排、上下文预算、工具调用与审批、会话存储 | DesktopAgent |
| 本地权重下载/校验/卸载、Provider 配置与密钥管理 UI | ModelHost 自己的管理面/CLI（不对应用暴露） |
| 应用业务数据、MCP 工具面 | 各应用 |
| Hub 的发现、拉起、组件窗口、目录 MCP | DesktopAssembly（完全不代理模型流量） |

> ModelHost 是**根级共享数据面服务**（和 `Kb/` 平级），不是 `Apps/` 下的插件应用。它按 [hub-protocol](hub-protocol.md) 以 `appId = sdemo.modelhost` 注册为普通 app；Hub 不认识模型协议。

---

## 1. 角色与信任模型

| 角色 | 说明 |
| --- | --- |
| **ModelHost** | 本机常驻/可启动的模型网关。持有本地模型权重与云端 Provider/Key；对外只监听 `127.0.0.1` |
| **调用方** | 任意 SDemo 应用（`sdemo.meeting` / `sdemo.kb` / `sdemo.planner` / `sdemo.agent` 等），持自己的 app token |
| **DesktopAgent** | 既是调用方之一，又**独立持有自己的云端 Provider/Key**，可直连云端；不依赖 ModelHost 才能工作 |
| **Hub** | 仅目录与进程管理；不接触模型流量、权重或 Key |

信任边界：

- 同用户进程不互信；应用 token 绑定 `appId`，appId 由 token 注入，不接受自报。
- **Provider/Key 永不下发给调用方**，任何响应、错误、日志、`/v1/models` 都不得包含 Key 或密钥路径。
- 云端调用只从 ModelHost 出站；应用自身不得直连厂商端点（DesktopAgent 自有的直连能力除外，它不走本契约）。

---

## 2. 发现与鉴权

### 2.1 运行期文件

ModelHost 启动后按 [hub-protocol](hub-protocol.md) 写：

```
%LOCALAPPDATA%\SDemo\Hub\apps\sdemo.modelhost.json
```

在 hub-app schema 字段之外追加（Hub 忽略未知字段）：

| 字段 | 说明 |
| --- | --- |
| `tokenDirectory` | 应用 token 目录，固定 `%LOCALAPPDATA%\SDemo\Hub\apps\sdemo.modelhost\tokens` |
| `modelHostProtocolVersion` | 本契约版本，当前 `1` |
| `apiBase` | 固定 `<baseUrl>/v1`，供客户端拼 OpenAI base URL |

应用从该文件读 `apiBase` 与 `tokenDirectory`，再读自己的 token 文件。ModelHost 未启动时，应用按各自降级策略处理（不得静默失败）。

### 2.2 per-app token

- 文件：`tokens\<appId>.token`，一行明文，长度 32–256；首次启动为白名单应用签发，文件丢失或库轮换后下次启动重签。
- ACL：写入时断继承，仅当前用户 FullControl（非 Windows 为 600）；不进仓、不进日志、不在 UI 明文展示。
- 轮换：`sdemo.modelhost issue-token <appId>`（CLI/管理面）；轮换后旧 token 立即失效，应用重新读文件。
- 鉴权头：所有 `/v1/*` 必须带 `Authorization: Bearer <appToken>`。只接受 `127.0.0.1`，拒绝非回环 Host。

### 2.3 应用 ACL

ModelHost 维护「appId → 可用模型别名」白名单。白名单同时约束 `/v1/models` 可见项与真实调用；越权返回 `403 MODELHOST_ACL_DENIED`。新增应用或别名需要管理面配置，不靠应用自报。

---

## 3. 模型别名（`model` 字段）

请求中的 `model` 不是厂商模型名，而是**逻辑别名**：

- 格式：`^[a-z0-9][a-z0-9._-]{0,63}$`；建议 `<能力>.<档位>`，如 `chat.default`、`chat.fast`、`embed.default`、`rerank.default`、`asr.local`、`asr.cloud`、`vision.default`。
- 别名由 ModelHost 配置映射到「本地引擎 + 权重」或「云端 Provider + 真实模型」；应用**不得**假设别名背后的厂商、模型名或本地/云端属性，只能通过 `/v1/models` 查询可用项。
- **本地/云端必须显式**：别名本身表达选型（例如 `asr.local` / `asr.cloud`）；任意别名默认**不静默切换**本地↔云端或厂商↔厂商。需要回退时由应用在收到失败后自行决定改调哪个别名，或使用明确的异步任务重试语义。
- 应用允许在 UI 中展示别名的用户可读说明，但不得暴露真实 Key/端点。

### `GET /v1/models`

标准 OpenAI list 形状，按调用方 appId 过滤：

```json
{
  "object": "list",
  "data": [
    {
      "id": "chat.default",
      "object": "model",
      "created": 1797490000,
      "owned_by": "sdemo.modelhost",
      "sdemo": { "capabilities": ["chat"], "backend": "local" }
    }
  ]
}
```

- `sdemo` 为附加字段：`capabilities` 取值 `chat` / `embedding` / `rerank` / `asr` / `speech` / `vision`；`backend` 取值 `local` / `cloud`。标准 SDK 忽略未知字段。
- 未配置或对当前 appId 不可用的别名不出现在列表里。

---

## 4. 标准 OpenAI 端点

以下端点严格使用 OpenAI 请求/响应形状；错误统一用 OpenAI 错误信封（见 §7）。云端转发时由 ModelHost 负责非 OpenAI 厂商形状（`apiShape`：如 `deepseek-asr`、`volc-asr`）的适配；本地引擎（llama.cpp / whisper.cpp / embedding / rerank）由 ModelHost 包装成同一形状。

### 4.1 `POST /v1/chat/completions`

- 支持 `messages`（system/user/assistant/tool）、`stream`（SSE）、`tools` / `tool_choice`、`response_format`、多模态 `image_url`、`input_audio`（若后端支持）。
- 流式：逐块转发 SSE；已开始输出后**不再重试/切换后端**；流内 usage 仅在请求 `stream_options.include_usage=true` 时按标准返回。
- 非流式返回标准 `choices` 与 `usage`（上游缺失时 `usage` 可缺省，审计仍按请求元数据记一条）。

### 4.2 `POST /v1/embeddings`

- 请求：`{ "model": "embed.default", "input": "..." | ["...", ...], "encoding_format"?: "float" }`。
- 响应：标准 `{ "object": "list", "data": [{ "object": "embedding", "index": 0, "embedding": [...] }], "model": "...", "usage": { "prompt_tokens": N, "total_tokens": N } }`。
- 超过单次批量/大小上限返回 `413 MODELHOST_PAYLOAD_TOO_LARGE` 或 `400`，不静默截断。

### 4.3 `POST /v1/audio/transcriptions`

- `multipart/form-data`：`file`（音频）、`model`（如 `asr.local` / `asr.cloud`）、可选 `language`、`prompt`（热词/上文提示）、`response_format`。
- 默认返回 `{ "text": "..." }`；`response_format=verbose_json` 返回带 `segments`（`start`/`end`/`text`，单位秒）的标准形状。
- 单次同步请求有大小/时长/超时上限（默认 100 MB，可由管理面收紧）；**长音频（如整场会议）必须走 §5.2 异步任务**，避免同步请求超时。
- 该端点不支持任意的 SDemo 专有字段；厂商特有参数由 ModelHost 转换或拒绝，不改变标准形状。
- 当前实现：云端别名 `capability=asr` 走 `X-SDemo-Cloud-Consent: confirmed` 校验；Provider `kind=openai-compatible` 转发到 `{baseUrl}/audio/transcriptions` 并归一化响应；`deepseek-asr` 适配为 `{baseUrl}/v1/tools/asr` 的 multipart `file` 并归一化 `{text,duration_ms}`；`volc-asr` 走 v3 WebSocket 二进制协议（`bigmodel_async`，16k PCM 200ms 分片、gzip、`show_utterances`），响应归一化为 `text/language/duration/segments`。

### 4.4 `POST /v1/audio/speech`

- 形状按 OpenAI 标准（`model` / `input` / `voice` / `response_format` 等）。当前实现：`backend=cloud` 且别名 `capabilities` 含 `speech` 时转发到 OpenAI 兼容提供商（必须带 `X-SDemo-Cloud-Consent: confirmed`，响应回传音频二进制与原 Content-Type）；本地别名 `mode=tts` 由 `llama-tts.exe` 生成 WAV（仅支持 `response_format=wav`，`voice` 可覆盖别名配置），其他未实现返回 `501 MODELHOST_NOT_IMPLEMENTED`。

---

## 5. 扩展端点（`/v1/ext/*`）

不是 OpenAI 标准能力的一律放 `/v1/ext/` 命名空间，独立版本演进，不污染标准端点。

### 5.1 `POST /v1/ext/rerank`

形状参考 Cohere/vLLM rerank：

```json
{
  "model": "rerank.default",
  "query": "如何申请报销",
  "documents": ["文档段落一", "文档段落二"],
  "top_n": 3,
  "return_documents": false
}
```

响应：

```json
{
  "results": [
    { "index": 1, "relevance_score": 0.83 }
  ],
  "usage": { "total_tokens": 128 }
}
```

规则：`documents` 为字符串数组；`index` 对应原数组下标；按 `relevance_score` 降序；结果数不超过 `top_n`。`usage` 可为 `null`。

### 5.2 异步任务 `/v1/ext/jobs`

用于长音频转写、长文本生成等可能超过同步超时的任务：

| 动词 | 路径 | 说明 |
| --- | --- | --- |
| `POST` | `/v1/ext/jobs` | 创建任务；`multipart/form-data`：`kind=audio.transcription`、`model`、`file`、可选 `language` / `prompt`；或 `application/json`：`{ "kind": "chat.completions", "model": "...", "request": { ...标准 chat 请求体... } }` |
| `GET` | `/v1/ext/jobs/{jobId}` | 查询任务：`{ "id", "status": "queued"\|"running"\|"succeeded"\|"failed"\|"cancelled", "progress"?: 0..1, "result"?: {...}, "error"?: {错误信封}, "createdAt", "updatedAt" }` |
| `POST` | `/v1/ext/jobs/{jobId}/cancel` | 取消：进入 `cancelled`；已产生的部分结果由 `result` 可选带出 |

规则：

- `jobId` 由 ModelHost 生成（UUIDv7）；任务与结果按 `jobId` 幂等；同调用方可选带 `Idempotency-Key` 头去重（TTL 24 小时）。
- 状态终态后结果保留 24 小时（可在管理面配置），过期删除；任务与结果文件放 `%LOCALAPPDATA%\SDemo\ModelHost\jobs\`。
- 任务只能由创建它的 appId 查询/取消；他人 `404`。
- 失败不自动切换本地/云端；`error.code` 使用 §7 的错误码并标 `retryable` 语义（通过 `error.type` 或 HTTP 语义表达，文档以 `error.code` 为准）。
- 当前实现：创建返回 `202`（幂等重放 `200`）；`audio.transcription` 结果 `{text,language,duration,segments[{id,start,end,text}]}`，`chat.completions` 结果为标准 chat completion 对象；终态保留 24 小时，ModelHost 重启时未完成任务标记 failed。

### 5.3 实时转写流 `POST /v1/ext/asr/stream`

用于会议边说边转：请求与响应均为 NDJSON（`application/x-ndjson`，每行一个 JSON，服务端逐行 flush）。

请求（chunked 发送，服务端同时回流事件）：

```json
{"type":"start","model":"asr.local","language":"zh","prompt":"可选热词","sampleRate":16000,"channels":1,"bits":16}
{"type":"audio","pcm":"<base64 16 kHz/单声道/16-bit s16le PCM>"}
{"type":"end"}
```

- `model` 为 `capability` 含 `asr` 的本地别名；当前仅本地引擎，云端别名未实现（`501`）。
- PCM 固定 16 kHz / 单声道 / 16-bit 小端；按句累积，服务端周期性重转当前整句（整句上下文随音频增长持续更新），静音结束一句或达到 15 秒上限时定稿。

响应事件：

| `type` | 字段与语义 |
| --- | --- |
| `ready` | `model`、`protocolVersion`；响应头已就绪，可开始收事件 |
| `partial` | `utteranceId`、`revision`（递增）、`startMs`、`endMs`、`text`（当前整句全文，**替换语义**不是追加）、`stableText`（与上一修订的公共前缀） |
| `final` | 同一句定稿：`utteranceId`、`revision`、`startMs`、`endMs`、`text`、`language`；之后进入下一句 |
| `error` | `code`、`message`；不伪装成功，后续事件仍按流继续或结束 |
| `done` | 所有句子定稿后的终止事件：`utterances`、`durationMs` |

规则：同一 `utteranceId` 的每个 `partial`/`final` 都应覆盖该句当前显示文本；应用侧不得把 `partial` 当追加段。消费端断开连接即取消上游转写。审计记 `audio_seconds`、token 与字节数，不记音频/文本正文。

### 5.4 其他

- OCR/版面、TTS、批量 embedding 任务等以后需要时再在 `/v1/ext/` 增补；补之前先改本契约。KB 扫描件 OCR 现有 `/v1/derivations` + Agent 链路保持不变，不在 v0 内迁到 ModelHost。

---

## 6. 云端上送与确认

- 只有 `backend = cloud` 的别名会出站；该类别名必须在 appId 白名单内。
- 调用云端别名必须带请求头 `X-SDemo-Cloud-Consent: confirmed`；缺失返回 `403 MODELHOST_CONSENT_REQUIRED`。应用只能在用户已对该次/该会话上云明确确认后设置该头（Meeting 录音的逐场确认、KB 文档上传确认等）。
- ModelHost **不**代替应用发起确认，也**不**静默将本地请求改发云端。
- 云端调用失败时不得自动切换到另一个云端厂商；是否回退本地由应用显式改调本地别名决定，并在 UI 标注。

---

## 7. 错误

HTTP 状态码遵循 OpenAI 语义；响应体统一：

```json
{ "error": { "message": "人类可读说明", "type": "invalid_request_error", "param": null, "code": "MODELHOST_ACL_DENIED" } }
```

| HTTP | `code` | 场景 | 调用方处理 |
| --- | --- | --- | --- |
| 400 | `MODELHOST_BAD_REQUEST` | JSON/字段不合法 | 不重试 |
| 400 | `MODELHOST_UNSUPPORTED_FEATURE` | 后端不支持该标准参数 | 不重试，按能力降级 |
| 401 | `MODELHOST_AUTH_FAILED` | token 缺失/无效/过期 | 重读 token 文件或提示重新签发 |
| 403 | `MODELHOST_ACL_DENIED` | appId 无权使用该别名 | 不重试 |
| 403 | `MODELHOST_CONSENT_REQUIRED` | 云端别名缺确认头 | 等用户确认后重试 |
| 404 | `MODELHOST_UNKNOWN_MODEL` | 别名不存在/未配置 | 不重试，刷新 `/v1/models` |
| 404 | `MODELHOST_JOB_NOT_FOUND` | 任务不存在或不属于当前 appId | 不重试 |
| 413 | `MODELHOST_PAYLOAD_TOO_LARGE` | 超过大小/批量上限 | 拆分或改异步任务 |
| 429 | `MODELHOST_RATE_LIMITED` | 超 per-app 速率/并发 | 按 `Retry-After` 退避 |
| 429 | `MODELHOST_QUOTA_EXCEEDED` | 超日/月配额 | 提示用户，不自动重试 |
| 429/503 | `MODELHOST_BUSY` | 本地队列满/模型加载中 | 退避重试或排队 |
| 501 | `MODELHOST_NOT_IMPLEMENTED` | 端点/能力未实现 | 不重试 |
| 502 | `MODELHOST_BACKEND_ERROR` | 上游/本地引擎异常 | 按 `Retry-After`/退避有限重试 |
| 503 | `MODELHOST_BACKEND_UNAVAILABLE` | 后端未配置/down/未加载 | 提示或改其他别名，不静默切换 |
| 504 | `MODELHOST_TIMEOUT` | 上游/本地超时 | 可改异步任务 |

`message` 不得包含 Key、上游完整响应体或本机敏感路径。

---

## 8. 限额、可靠性与取消

| 项 | 约定 |
| --- | --- |
| 并发/速率 | 按 appId 与按别名分别限额；本地模型另有全局队列并发上限 |
| 本地调度 | 按任务类型设优先级（交互 chat > 短 embedding > 长 ASR/批量）；排队与取消可见 |
| 超时 | 同步请求默认超时由别名配置决定；流式在首个 token 后不重试 |
| 重试 | 云端仅可在**尚未向调用方输出任何字节**时按幂等语义重试一次；模型调用是非幂等的，不在 ModelHost 内静默重放已开始/已完成的生成请求 |
| 取消 | 调用方断开连接即取消上游/本地请求并释放槽位；异步任务用 cancel 端点 |
| 背压 | 429/503 附 `Retry-After`（秒）；流式连接中途失败按 OpenAI 流终止语义结束，不伪装成功 |

---

## 9. 审计与隐私

- ModelHost 自有本地库（`%APPDATA%\SDemo\ModelHost\modelhost.db`）记 `usage/audit`：`appId`、`requestId`、别名、`backend`、上游模型标识（可空）、token 数或音频秒数、`costCny`（未配置价目时为 `null`，不写 0）、字节数、状态/错误码、耗时、时间、是否云端、是否带确认。
- **不记正文**：prompt、消息、文档、音频内容、转写文本一律不落审计/日志；日志只记 id 与元数据并遮罩 Key。
- 响应头 `X-SDemo-Request-Id` 回传请求 id，供应用侧审计对账。
- 保留期默认 90 天，管理面可配置/清空；用量与费用在 ModelHost 自己的 UI 展示。
- 模型权重下载落 `%LOCALAPPDATA%\SDemo\ModelHost\models\`，附 sha256 清单校验；密钥落 `%LOCALAPPDATA%\SDemo\ModelHost\secrets.dat`（DPAPI CurrentUser），不进漫游目录、不进仓、不进日志。

---

## 10. 版本与兼容

- 运行期文件 `modelHostProtocolVersion` 当前 `1`；`/v1/ext/*` 独立演进，破坏性改动走路径升级或在此登记。
- 新增可选字段、可选响应属性视为兼容；删除字段、改必填、改鉴权方式、改别名语义（如默认后端）必须升协议版本。
- 应用应容忍响应里的未知字段；ModelHost 遇到未知请求参数按标准 400 处理，不猜测。
- 本契约变更必须先改主仓 `docs/contracts/`（见 [integration](../integration.md) §5）。

---

## 11. 验收清单

| 编号 | 场景 | 期望 |
| --- | --- | --- |
| M-01 | 应用带自己的 token 调 `chat.default`（流式 + tool calls） | 正常返回 SSE 与工具调用；OpenAI SDK 可直接用 |
| M-02 | 无 token / 错 token | 401 `MODELHOST_AUTH_FAILED` |
| M-03 | appId A 调只授权给 B 的别名 | 403 `MODELHOST_ACL_DENIED`；`/v1/models` 里不可见 |
| M-04 | 调 `asr.cloud` 不带确认头 | 403 `MODELHOST_CONSENT_REQUIRED`；带确认头才出站 |
| M-05 | 云端别名失败 | 返回 `MODELHOST_BACKEND_ERROR`/`UNAVAILABLE`，不自动改发本地/别家 |
| M-06 | embedding / rerank / transcription 标准调用 | 形状符合 §4/§5；`verbose_json` 带 segments |
| M-07 | 长音频走异步任务 | queued→running→succeeded；取消/过期正确 |
| M-08 | 任意响应与日志 | 不出现 Key、明文 token 或正文内容 |
| M-09 | 审计 | 有 appId、别名、用量、费用（或 null）；无正文 |
| M-10 | ModelHost 不在/重启 | 应用明确降级/重试；DesktopAgent 直连云端不受影响 |
| M-11 | Hub 视角 | ModelHost 以普通 app 被发现/列出；Hub 无模型流量/凭证 |
