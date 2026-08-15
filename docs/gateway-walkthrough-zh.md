# Hermes 消息网关走读（中文）

> **读者：** 想搞清「Telegram / Discord 里那条消息怎么变成一次对话」的人  
> **对照代码：** `gateway/`、`plugins/platforms/`（以当前仓库为准）  
> **对照官方英文：** [Gateway Internals](../website/docs/developer-guide/gateway-internals.md)、[Session Lifecycle](./session-lifecycle.md)  
> **配套网页：** [`gateway-walkthrough-zh.html`](./gateway-walkthrough-zh.html)  
> **总览：** [`architecture-walkthrough-zh.md`](./architecture-walkthrough-zh.md)

网关是 Hermes 的长驻进程。它不负责「怎么想」，只负责：**从聊天软件收进来、认人、找会话、交给大脑、再把话送回去。** 定时任务和看板派发，默认也住在这个进程里。

---

## 1. 一句话设计

可以把它想成一座邮局：

- **窗口（Adapter）**：每种聊天软件一个窗口，把外面的消息翻译成统一信封
- **分拣台（GatewayRunner）**：认人、看是不是斜杠命令、这个窗口是不是已经有人在办事
- **档案柜（SessionStore）**：这个聊天窗口对应哪一段对话
- **大脑（AIAgent）**：真正想和做事；网关只调用它，并尽量复用同一个实例，好保住提示缓存
- **投递员（Delivery / Stream）**：把回答、定时任务、跨平台消息送出去

两条设计红线：

1. **每个会话同时只跑一个大脑。** 新消息要么打断、要么排队、要么旁路成控制命令。
2. **控制命令必须穿过两道闸。** `/stop`、`/approve` 这类不能被排进「等会儿再处理」的队列，否则人和会话会打架。

---

## 2. 进程怎么起来

```text
hermes gateway
  → hermes_cli/subcommands/gateway.py
  → hermes_cli/gateway.py :: run_gateway()
  → gateway/run.py :: start_gateway()
       单实例锁 + 日志
       runner.start()          # 连各平台，挂后台任务
       cron 调度线程           # 约 60 秒 tick
       wait_for_shutdown()     # 主循环就是等退出
```

`start` / `stop` / `install` 只是把同一个 `hermes gateway run` 挂到 systemd / launchd / Windows / s6 上。也可以 `python -m gateway.run`。

`GatewayRunner` 在 `gateway/run.py`，从三个 mixin 拼起来：

| Mixin | 文件 | 管什么 |
|-------|------|--------|
| `GatewayAuthorizationMixin` | `gateway/authz_mixin.py` | 认不认这个人 |
| `GatewaySlashCommandsMixin` | `gateway/slash_commands.py` | `/new` `/model` `/sethome` 等 |
| `GatewayKanbanWatchersMixin` | `gateway/kanban_watchers.py` | 看板通知和派发 |

主文件仍很大：生命周期、入站管道、跑大脑、流式投递都在 `run.py`。

启动后挂着的后台活（不是「收一条处理一条」的同步循环）：

- 各平台 adapter 自己回调收消息
- 会话过期清理
- 平台断线重连
- CLI → 网关会话移交
- 后台委派完成回灌
- 看板通知 / 派发（默认开）
- 可选：闲置缩到零、排空控制

**一个平台都没连上，网关也会继续跑**——定时任务还要 tick。

---

## 3. 概念词典

先把名词对齐。后面所有路径都围着这些转。

### 3.1 MessageEvent —— 统一信封

所有平台最终都要变成这一份。定义在 `gateway/platforms/base.py`。

里面有：正文、消息类型、来源（`SessionSource`）、消息 id、图片/语音、回复关系、频道提示、以及 `internal`（系统自己合成的事件，跳过鉴权）。

私聊里少数明文（比如 “restart gateway”）会被改写成 `/restart`。

### 3.2 SessionSource —— 从哪来、回哪去

定义在 `gateway/session.py`。记录平台、聊天 id、是私聊还是群、用户、话题/线程、档案名。

**不要手写会话键。** 一律用 `build_session_key()`。

### 3.3 session_key 和 session_id —— 两个身份

| | session_key | session_id |
|--|-------------|------------|
| 是什么 | 路由主键：这个窗口 | 对话身份：这一段聊天 |
| 稳不稳 | 同一窗口长期稳定 | `/new`、压缩、过期会换 |
| 例子 | `agent:main:telegram:dm:123456` | `20260815_120000_ab12cd34` |

群默认按人隔离（`group_sessions_per_user=True`）。论坛话题默认共享一条会话（`thread_sessions_per_user=False`）。WhatsApp 会先把 JID/LID 收成同一个身份，避免拆成两条对话。

### 3.4 SessionStore / SessionContext

- **SessionStore**：`session_key → session_id` 的路由表，落在 `sessions.json`；真正的对话内容在 `SessionDB`（SQLite）
- **SessionContext**：塞进系统提示的「当前在哪」：来源、已连接平台、home channel

模型因此知道：`deliver="telegram"` 会送到哪个家。

### 3.5 Adapter / 平台注册表

Adapter 是平台 I/O 边界，必须实现 `connect` / `disconnect` / `send`。入站入口是 `handle_message(event)`。

创建适配器时：**先查插件注册表，再走核心里剩下的 if/elif。** 新平台写 `plugins/platforms/`，不要往 `gateway/platforms/` 塞。

### 3.6 配对 / 白名单 / 鉴权

默认拒绝。认人的顺序大致是：

1. 上游已经鉴权（中继、部分 webhook）
2. 该平台「允许所有人」
3. 白名单（环境变量或 yaml）
4. 配对库里批过
5. 全局允许所有人
6. 否则拒绝

未授权**私聊**默认发 8 位配对码（1 小时过期）。操作员在机器上执行：

```bash
hermes pairing approve telegram XKGH5N7P
```

**没有** `/pair` 斜杠命令。旧文档里的 `/pair` 流程已经过时。

未授权**群聊**默认静默丢掉。邮件默认也不配对，除非显式打开。

### 3.7 正在跑的大脑 / 打断 / 排队

每个 `session_key` 同时只跑一个 `AIAgent`。

- `_running_agents`：这个窗口正在办事
- `_pending_messages`：跟进消息，同窗口多次发送会合并
- `_queued_events`：`/queue` 的先进先出，不合并

忙的时候普通文本有三种模式（`display.busy_input_mode`）：

| 模式 | 含义 |
|------|------|
| `interrupt`（默认） | 打断当前轮，用新消息当下一轮 |
| `queue` | 不打断，排到后面单独跑一轮 |
| `steer` | 插在下一个工具调用之后，不是新一轮 |

有活跃子代理时，打断会降级成排队，避免把子活弄丢。

### 3.8 投递 / 镜像

- **投递（Delivery）**：定时任务、`send_message` 把内容送到某个平台/频道
- **镜像（Mirror）**：把这次投递写进**目标**会话的记录，对面下一轮才知道「有东西从别处送来」

定时任务**不**写进你正在聊的那串主对话，避免消息角色一来一回被打乱。

### 3.9 Home channel

该平台定时任务和通知的默认落点。在那个聊天里发 `/sethome`，或配 `TELEGRAM_HOME_CHANNEL` 这类变量。

目标写成 `telegram`（不带聊天 id）时，就送到这个家。

### 3.10 Hook

网关生命周期事件总线。用户目录：`~/.hermes/hooks/<name>/`。事件包括启动、会话起止、大脑起止、斜杠命令。出错只打日志，不挡主路径。

`gateway/builtin_hooks/` 目前是空的扩展点，仓库不自带任何内置 hook。

### 3.11 Token lock / 档案

两个进程不能抢同一份机器人凭证。Adapter 连接时按 token/账号加锁。

默认：一个档案一个网关进程，整套家（配置、会话、密钥）跟着 `HERMES_HOME` 走。  
`gateway.multiplex_profiles: true` 时，一个进程可以挂多个档案的适配器；这时不要再给次级档案单独 `gateway start`。

---

## 4. 一条消息怎么走（两道闸）

```text
聊天软件回调
  → Adapter 收成 MessageEvent
  → 闸门 1：adapter 的 _active_sessions
  → 闸门 2：runner 的 _running_agents
  → 找/建会话
  → 线程池里跑 AIAgent.run_conversation()
  → 流式改消息，或整段发回去
```

### 闸门 1（窗口还在办事）

在 `gateway/platforms/base.py` 的 `handle_message()`。

这个窗口已有任务在跑时：

- **能解析的斜杠命令** → 立刻交给 runner，不进排队
- `/stop` `/new` → 先回一句，再取消旧任务
- `/approve` `/deny` `/status` → 直接处理，不取消旧任务
- 正在等人回答（clarify）→ 也要立刻送到 runner，否则答案被排到后面，大脑卡死
- 普通文本 → 按忙时模式合并/排队，**到此返回**

空闲时才开后台任务，去调 runner。

### 闸门 2（大脑还在跑）

在 `gateway/run.py` 的 `_handle_message()`。

先重置会话变量（防止并发串台），再走插件 `pre_gateway_dispatch`，再鉴权。

大脑正在跑时：

- `/stop` `/new` `/queue` `/steer` `/approve` `/deny` `/status` 等走专用处理
- 其它已登记斜杠：告诉你「等一下或先 /stop」
- 普通文本：打断 / 排队 / 插话

审批类命令必须 **当场 await**，不能丢进 `_process_message_background()`，否则会和会话生命周期抢跑。

### 交给大脑之后

1. `get_or_create_session()`：按过期、挂起、续聊策略决定新建还是续
2. 拼「当前在哪」进系统提示（同一会话尽量一字不改）
3. 语音转写、图片说明、引用，都挂在**本轮用户消息**上，不改系统提示
4. 按 `session_key` 复用缓存的 `AIAgent`（这是网关侧保住提示缓存的核心）
5. 在线程池里跑同步的 `run_conversation()`，事件循环继续收别的平台的包

---

## 5. 话怎么送出去

三条出站路径，不要混。

### 5.1 对话回复

能改消息的平台默认走流式：先发一条，再按间隔改。工具进度和正文会分段，避免糊在一起。

不能改消息的平台（QQ、部分微信）直接跳过流式，避免「半条 + 终条」重复。

Telegram 私聊还可以用草稿流（`sendMessageDraft`）。总开关是 `streaming.enabled`（默认关，平台可覆盖）。

### 5.2 定时任务 / send_message

`DeliveryRouter` 解析目标：`telegram`（家）、`telegram:聊天id`、`telegram:聊天id:话题id`、或写到本地文件。

永久不可达的目标会记进死亡名单，避免反复砸。

### 5.3 镜像

把投递追加到目标会话记录。定时任务镜像必须当成用户角色写下，否则回放时会连续两条助手消息。

后台命令跑完的通知（`terminal(background=true, notify_on_complete=true)`）会合成一条 `internal` 事件，再走同一套管线。吵不吵由 `display.background_process_notifications` 控制。

---

## 6. 会话什么时候新建、续上、推倒

路由键 `session_key` 一般不动；换的是 `session_id`。

| 情况 | 结果 |
|------|------|
| 这个窗口从没聊过 | 新建 |
| 还在有效期内 | 续上，只更新时间 |
| 刚重启、标记了「待续」且未过新鲜窗口（默认 1 小时） | 同一段对话接着聊 |
| `/new` `/reset` | 新 id，旧记录不删，以后还能 `/resume` |
| 闲太久 / 每天到点（默认两者都开） | 自动新开；有未超时的后台进程会挡住 |
| `/stop` 或卡死循环 | 挂起，下次消息强制新开 |
| 上下文压缩 | **不换窗口**，只换成压缩后的子会话 |
| 压缩到装不下 | 整段推倒，避免死循环 |

缓存的大脑按窗口复用，上限 128，空闲约 1 小时。配置签名变了（模型、工具集、压缩阈值等）会在**下一则消息**重建，不是对话中途拆掉。

---

## 7. 支持哪些功能

### 7.1 斜杠命令

登记表和 CLI 共用 `hermes_cli/commands.py`。网关只做分发。仅 CLI 的命令（`/clear` `/config` `/cron` `/quit` 等）不会出现在聊天里。

网关里常见的：

| 类别 | 命令 |
|------|------|
| 会话 | `/new` `/stop` `/queue` `/steer` `/status` `/resume` `/sessions` `/branch` `/compress` `/sethome` `/title` `/retry` `/undo` |
| 审批 | `/approve` `/deny` `/yolo` |
| 配置 | `/model` `/personality` `/reasoning` `/voice` `/verbose` |
| 工具 | `/skills` `/learn` `/kanban` `/reload-mcp` `/reload-skills` `/memory` |
| 信息 | `/help` `/whoami` `/usage` `/version` `/restart` `/update` |

`/cron` **不是**聊天斜杠。定时任务由网关进程里的调度器跑。  
`/verbose`、`/skills` 可能被配置门闩住：登记表里有，门没开就不给用。

### 7.2 认人与群策略

- 私聊配对码
- 平台 / 全局白名单
- 群：要不要 @ 才回、哪些频道自由回答、哪些群/话题准入
- 斜杠管理员轴：设了 `allow_admin_from` 后，普通人只能跑少数命令（至少 `/help` `/whoami`）

### 7.3 流式、打字、工具进度

- 流式：总开关 + `draft` / `edit` / `auto` / `off`
- 打字指示：默认开；Slack 常关（“is thinking” 会锁输入框）
- 工具进度：`off` / `new` / `all` / `verbose`；可按平台覆盖。Webhook 强制关（不能改消息，进度会刷屏）

### 7.4 语音

入站语音可自动转写（`stt.enabled`）。成功则把原文贴进这一轮，失败只留一句「转写不了」，不把配置细节写进历史。Discord 另有语音频道。`/voice` 开关。

### 7.5 审批

危险命令会弹出按钮（有的平台）或让你打 `/approve` `/deny`。`/yolo` 跳过。按钮和「好的 / 不行」这类自然语言，在有待批时会合成同一套处理。

### 7.6 定时任务和看板

都默认挂在网关进程里。

- 定时：约 60 秒看一次谁到期；投到 home 或指定频道；自己开一条 cron 会话，不写主对话
- 看板：通知订阅聊天；派发器全机只跑一份。可用环境变量关掉，改跑 `hermes kanban daemon`

### 7.7 Webhook 和 API 服务

- **webhook**（默认 :8644）：按路由收 HTTP，可只投递、可先跑一轮大脑。带签名、限流、幂等
- **api_server**（默认 :8642）：OpenAI 兼容 HTTP + 运行 SSE + 审批接口

### 7.8 没有的东西

- **没有**改完配置就热加载平台和 token。改连接必须重启（`/restart` 会先排空）
- 部分显示/模型键会在**下一则消息**重读，不是对话中途改
- `/reload` 只属于经典终端；网关对应的是 `/reload-mcp`、`/reload-skills`

---

## 8. 支持哪些平台

主力聊天软件已经搬到插件目录。核心里还直接捏的，多半是底座或还没迁走的。

**核心里还在的：** WhatsApp Cloud、Signal、个人微信、QQ、元宝、BlueBubbles、webhook、api_server、Graph 入站、实验性 relay。

**插件里的：** Telegram、Discord、Slack、Baileys WhatsApp、Matrix、Mattermost、飞书、钉钉、企业微信、邮件、短信、LINE、Teams、IRC、Google Chat、ntfy、Home Assistant、Photon、SimpleX、Raft 等。

能力不是齐的。Telegram 最完整（草稿流、论坛话题、按钮、语音）。IRC / 短信 / ntfy 基本只有文本。Webhook 不能改消息，所以没有流式进度。

加新平台：对照 `plugins/platforms/telegram/` 和 `gateway/platforms/ADDING_A_PLATFORM.md`。必做 `connect` / `disconnect` / `send`；图、语音、按钮按需补。

---

## 9. 配置怎么读

网关**不**走 CLI 那套 `DEFAULT_CONFIG` 深合并。`load_gateway_config()` 自己读 YAML + 环境变量 + 旧的 `gateway.json`。

所以：只写在默认配置里、用户文件没写的键，终端里可能有默认，网关当没配。

每平台常见项：开不开、凭证、home、打字指示、要不要 @、白名单、群策略、未授权私聊是配对还是忽略。

会话重置：`daily` / `idle` / `both` / `none`。默认两者都开（闲 1440 分钟，或每天 4 点）。

---

## 10. 和大脑怎么接、有哪些坑

网关不实现对话循环。接线点在 `_run_agent_inner()`：

- 按平台取出工具集
- 按窗口复用 `AIAgent`
- 在线程池里跑同步循环
- 流式回调、进度回调、打断/插话从闸门 2 打进去

系统提示同一会话字节稳定。每轮变化（语音原文、引用、频道回填）只挂在用户消息上。

**最容易踩的坑：**

1. **两道闸都要旁路。** 新的控制命令如果大脑卡住时还要到达，必须同时穿过 adapter 和 runner，并且当场处理。
2. **会话变量是任务本地的，不是全局环境变量。** 工具应读 `get_session_env()`。写 `os.environ` 会在并发消息之间串台。
3. **复用大脑是为了省钱。** 会话中途换工具清单、重灌记忆、重建系统提示，会让前缀缓存失效。
4. **三条配置加载器。** 新键只加在 CLI 默认里，网关看不见。
5. **官方英文文档有几处落后：** 还写着核心树里的 `telegram.py`，配对还写 `/pair`。以代码和本文为准。

---

## 11. 新人从哪读

1. 本文 + 网页图
2. `gateway/platforms/base.py` 的 `MessageEvent`、`handle_message()`（闸门 1）
3. `gateway/session.py` 的 `SessionSource`、`build_session_key()`、`SessionStore`
4. `gateway/run.py` 的 `_handle_message()`（闸门 2）和 `_run_agent_inner()`
5. 加渠道：`plugins/platforms/telegram/` + `ADDING_A_PLATFORM.md`
6. 测试：`scripts/run_tests.sh tests/gateway/ -q`
