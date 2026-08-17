# Hermes Agent 模块走读（中文）

> **读者：** 想先摸清整仓结构的开发者与贡献者  
> **对照官方文档：** [Architecture](../website/docs/developer-guide/architecture.md)  
> **对照代码：** 以仓库当前 `main` 为准（Hermes `0.18.0`）  
> **系列索引：** [`walkthrough-index-zh.html`](./walkthrough-index-zh.html) · [文字目录](./walkthrough-index-zh.md)  
> **配套网页：** 同目录 [`architecture-walkthrough-zh.html`](./architecture-walkthrough-zh.html)（含 SVG 图）

本文把 Hermes 拆成 **四层、十二块**。先看整图，再一块一块讲：这块干什么、关键文件在哪、和谁相连、哪里不能乱碰。

---

## 1. 一句话定位

Hermes 是 Nous Research 做的个人 AI 代理。同一套大脑可以挂在终端、Telegram、桌面 App、网页后台、编辑器里。它不只是聊天，还能用终端、浏览器、定时任务、子代理，并且会把经验沉淀成技能。

可以把它想成：**中间一个很瘦的大脑，外面挂了很多手脚。**

两条设计红线贯穿全文：

1. **对话中途不要改「前面那一截」**（系统提示、工具清单）。长对话靠前缀缓存省钱，改一个字，后面每一轮都可能变贵。
2. **核心工具能不加就不加。** 新能力优先走技能、插件、MCP，最后才考虑给模型加一个新工具。

---

## 2. 整仓怎么切

```text
┌─────────────── 第一层：你从哪进来 ───────────────┐
│  经典终端  TUI  消息网关  网页后台  桌面App  编辑器 │
└────────────────────────┬────────────────────────┘
                         ▼
┌─────────────── 第二层：真正干活 ─────────────────┐
│           大脑（想、说话、记上下文）               │
│           工具（能干什么、实际去干）               │
└────────────────────────┬────────────────────────┘
                         ▼
┌─────────────── 第三层：往外长能力 ───────────────┐
│     插件   技能   记忆后端   定时任务   看板      │
└────────────────────────┬────────────────────────┘
                         ▼
┌─────────────── 第四层：底座 ─────────────────────┐
│     配置/档案    会话存储    测试脚本             │
└─────────────────────────────────────────────────┘
```

| 层 | 块 | 一句话 |
|----|----|--------|
| 入口 | 1 经典终端 | 老 REPL + `hermes xxx` 子命令 |
| 入口 | 2 消息网关 | Telegram / Discord / 飞书等长期挂着跑 |
| 入口 | 3 TUI | 新终端界面：TS 画屏，Python 管会话 |
| 入口 | 4 网页后台 | 浏览器管理台；聊天页嵌的是真 TUI |
| 入口 | 5 桌面 App | Electron 独立聊天，不嵌 TUI |
| 入口 | 6 编辑器 ACP | VS Code / Zed / JetBrains 里的 Agent |
| 干活 | 7 大脑 | 拼提示、问模型、派工具、压缩、写记忆 |
| 干活 | 8 工具 | 菜单上有什么菜、后厨在哪炒 |
| 扩展 | 9 插件 | 挂钩子 / 工具 / 平台 / 后端，不改核心 |
| 扩展 | 10 技能 + 策展 | 给模型看的说明书；代理自建技能会归档 |
| 扩展 | 11 记忆 / 定时 / 看板 | 跨会话记住、到点自跑、多实例领任务 |
| 底座 | 12 配置 / 档案 / 会话 / 测试 | 路径、密钥、SQLite、无菌测试 |

六张「脸」都只做一件事：**把你的话翻译成 `AIAgent.run_conversation()`**。聊天循环只有一份，界面各写各的。

---

## 3. 第一层：六张脸

### 3.1 经典终端（CLI）

**干什么：** 你在终端里打 `hermes` 看到的老界面，以及 `hermes setup / tools / cron` 这些命令。

**关键文件：**

| 文件 | 角色 |
|------|------|
| `hermes_cli/main.py` | 总入口，`cmd_chat` 决定走 CLI 还是 TUI |
| `cli.py` | `HermesCLI`：prompt_toolkit 输入 + Rich 输出 |
| `hermes_cli/commands.py` | 斜杠命令总表 `COMMAND_REGISTRY` |
| `hermes_cli/config.py` | `DEFAULT_CONFIG` / `load_config()` |
| `hermes_cli/cli_commands_mixin.py` | 从 `cli.py` 拆出去的命令处理 |

**请求怎么走：** 普通句子直接 `agent.run_conversation()`；`/new`、`/model` 先走 `process_command()`，用 `resolve_command()` 对上总表再分发。

**别在这儿改：** 消息软件适配器、TUI 画屏。新斜杠命令要先登记总表，再写处理逻辑，只改一边另一面会丢。

**坑：** 配置有三条加载链（见 §6.1）。只加在 CLI 里，网关可能看不见。

---

### 3.2 消息网关

**干什么：** 把 Telegram、Discord、飞书等接到同一个大脑上，长期挂着跑。

**关键文件：**

| 文件 | 角色 |
|------|------|
| `gateway/run.py` | `GatewayRunner`：收消息、鉴权、跑 agent、回消息 |
| `gateway/platforms/base.py` | 适配器基类、排队、发送约定 |
| `gateway/session.py` | 按平台 / 用户 / 群组建会话 |
| `gateway/platform_registry.py` | 插件先注册、核心后兜底 |
| `gateway/config.py` | 网关自己读 YAML（不走 CLI 那套 merge） |

**请求怎么走：**

```text
聊天软件来一条
  → adapter 收成 MessageEvent
  → GatewayRunner._handle_message（鉴权、/stop /new、打断）
  → _handle_message_with_agent（取/建 session）
  → AIAgent.run_conversation()
  → adapter 发回去
```

平台已经拆开了：

- **核心里还留着的：** Signal、微信、WhatsApp Cloud、QQ、元宝、BlueBubbles，以及 `webhook` / `api_server` 底座
- **插件里的（新渠道走这里）：** Telegram、Discord、Slack、飞书、邮件、IRC、企业微信等（`plugins/platforms/`）

`_create_adapter()` **先查插件 registry，再走内置 if/elif**。新人加渠道，写插件，别往 `gateway/platforms/` 塞。步骤见 [`add-platform-walkthrough-zh.md`](./add-platform-walkthrough-zh.md) · [网页](./add-platform-walkthrough-zh.html)。

**坑：** 消息有两道闸——adapter 的 `_pending_messages`，以及 runner 对 `/stop` `/approve` 的拦截。审批类命令必须两道都绕过，且不能丢进后台 `_process_message_background()`，否则和会话生命周期打架。

更细的走读：[`gateway-walkthrough-zh.md`](./gateway-walkthrough-zh.md) · [网页](./gateway-walkthrough-zh.html)。

---

### 3.3 TUI（新终端界面）

**干什么：** 更好看的终端界面。屏幕是 TypeScript 画的，会话和大脑还是 Python。

**关键文件：**

| 文件 | 角色 |
|------|------|
| `ui-tui/src/app.tsx` | Ink 主布局 |
| `ui-tui/src/gatewayClient.ts` | 拉起 Python 子进程，stdio 上跑 JSON-RPC |
| `tui_gateway/server.py` | `prompt.submit`、建 `AIAgent` |
| `tui_gateway/slash_worker.py` | 斜杠命令另开一个 `HermesCLI` 子进程 |

**请求怎么走：** `hermes --tui` → Node 画屏；输入走 `prompt.submit` → `tui_gateway` 建/复用 `AIAgent` → `run_conversation()`，delta 事件推回 Ink。

斜杠：`/help` `/quit` `/clear` 本地处理；其余 `slash.exec` → `_SlashWorker`（里面是经典 CLI 那套），不行再 `command.dispatch`。

**坑：** 这是两个进程，斜杠 worker 又是第三个。父进程挂了 stdout，界面只会告诉你「后端没了」。崩溃日志在 `~/.hermes/logs/tui_gateway_crash.log`。

**别在这儿做：** 网页后台的 `/chat` 就是嵌这个 TUI。不要在 Dashboard 的 React 里重做 transcript / composer。

更细的走读：[`tui-walkthrough-zh.md`](./tui-walkthrough-zh.md) · [网页](./tui-walkthrough-zh.html)。

---

### 3.4 网页后台（Dashboard）

**干什么：** 浏览器里管配置、定时任务、技能、日志。聊天页**不是重写的**，是把真 TUI 嵌进 xterm。

**关键文件：**

| 文件 | 角色 |
|------|------|
| `hermes_cli/web_server.py` | FastAPI：REST + `/api/pty` + `/api/ws` |
| `hermes_cli/pty_bridge.py` | POSIX PTY，spawn `hermes --tui` |
| `hermes_cli/subcommands/dashboard.py` | `dashboard` 和 `serve` 共用 `start_server` |
| `web/src/pages/ChatPage.tsx` | xterm.js 嵌 TUI |

`hermes serve` 是同一套后端、不打开浏览器，给桌面 App 用。

**坑：** PTY 只认 POSIX，原生 Windows 的 `/chat` 不可用（WSL 可以）。侧栏可以是 React，但失败不能拖死终端。网页聊天和 TUI 是同一篇走读。

---

### 3.5 桌面 App

**干什么：** Electron 里的独立聊天窗口。自己画输入框和对话，**不嵌 TUI**。

**关键文件：**

| 文件 | 角色 |
|------|------|
| `apps/desktop/electron/main.cjs` | 拉起 `hermes serve`（老 runtime 才退回 `dashboard --no-open`） |
| `apps/shared/` | 和网页共用的 JSON-RPC / WS 客户端，不共用页面 |
| `apps/desktop/src/lib/desktop-slash-commands.ts` | 斜杠哪些能跑、哪些出现在补全 |
| `apps/desktop/src/app/session/hooks/use-prompt-actions.ts` | 斜杠真正分发 |

**坑：** `serve` 是后来才有的。老 `hermes` 不认这个子命令，必须 fallback，否则升级中途桌面全挂。收紧斜杠白名单时，别把 skill / quick command 一起滤掉——执行还在，补全没了，看起来像丢了功能。

更细的走读：[`desktop-walkthrough-zh.md`](./desktop-walkthrough-zh.md) · [网页](./desktop-walkthrough-zh.html)。

---

### 3.6 编辑器集成（ACP）

**干什么：** 让 VS Code / Zed / JetBrains 把 Hermes 当编辑器里的 Agent。

**关键文件：** `acp_adapter/entry.py`、`acp_adapter/server.py`、`acp_adapter/session.py`

也是 stdin/stdout 上的 JSON-RPC，但协议和 TUI 那套**不是一回事**。标准输出只能给协议用，`print` 调试会把编辑器搞崩。

`session/load` 必须先把历史用 notification 重放完，再回 RPC——Zed 等客户端按这个时序接 transcript。

更细的走读：[`acp-walkthrough-zh.md`](./acp-walkthrough-zh.md) · [网页](./acp-walkthrough-zh.html)。

---

### 3.7 这六张脸，绝对不要混

| 别混的两样 | 原因 |
|------------|------|
| 经典终端 ↔ TUI | 两套 UI。CLI 是 prompt_toolkit；TUI 是 Ink + 子进程 |
| 网页聊天 ↔ 桌面聊天 | 一个嵌真 TUI（PTY），一个自己用 React 画 |
| `gateway/` ↔ `tui_gateway/` | 都叫 gateway。前者对接聊天软件；后者对接本地 UI |
| ACP 协议 ↔ TUI JSON-RPC | 都是 stdin 上的 JSON-RPC，方法名、schema 完全不同 |
| `gateway/platforms` ↔ `plugins/platforms` | 新平台走插件；核心目录只留底座和还没迁走的 |
| `web/` ↔ `apps/desktop/` | 可以共用 `@hermes/shared`，不能共用页面组件 |
| 三条 config 加载链 | CLI / `load_config()` / 网关裸 YAML，只改一条会裂 |

**共享、改一处几面一起受益：** `AIAgent`、`model_tools`、`SessionDB`、`get_hermes_home()`、`COMMAND_REGISTRY`（登记共用，执行各写各的）、`tui_gateway` 的 JSON-RPC、`@hermes/shared`。

---

## 4. 第二层：真正干活

### 4.1 大脑

**干什么：** 把你一句话跑成一整轮——拼提示、问模型、派工具、压缩上下文、写记忆。  
**不干什么：** 不自己实现「读文件、跑命令、开浏览器」。那些是工具的事。

**关键文件：**

| 文件 | 角色 |
|------|------|
| `run_agent.py` | 对外门面。`AIAgent` 还在这，但 `__init__` / `run_conversation` / `_invoke_tool` 大多是转发器 |
| `agent/conversation_loop.py` | 真正的循环 |
| `agent/agent_init.py` | 启动时装好模型、工具、记忆 |
| `agent/turn_context.py` | 每轮开场：消毒、拼 prompt、预压缩、记忆 prefetch |
| `agent/prompt_builder.py` | 无状态拼装：身份、技能目录、AGENTS.md / SOUL.md |
| `agent/prompt_caching.py` | 给 Anthropic 消息打 `cache_control` |
| `agent/context_compressor.py` | 窗口满了用辅助模型摘要中间轮，保住头尾 |
| `agent/memory_manager.py` | 外置记忆插件的唯一入口（同时只允许一个） |
| `agent/tool_executor.py` | 一轮里串行 / 并行真正执行工具调用 |

**一轮对话：**

```text
准备（turn_context）
  → while 还有预算且未中断：
        问模型
        有 tool_calls？ → 执行工具 → 把结果塞回对话 → 继续
        没有？ → 收工，返回最终文本
  → 收尾（存会话、同步记忆）
```

系统提示在一次会话里尽量**只建一次、一字不改**，存在 `agent._cached_system_prompt`，并从 SessionDB 恢复。插件 / `pre_llm_call` 的上下文注入 **user 消息**，不碰 system。

**三条红线：**

1. 对话中途不要改系统提示、不要换工具清单。唯一常规例外是上下文压缩。
2. 消息角色必须严格交替（`system` / `user` / `assistant` / `tool`）。不能连续两条同角色，也不能中途塞一条假 user。
3. `todo` / `memory` / `session_search` / `delegate_task` 必须由 agent loop 处理，不能当普通工具乱调。

**新人先读：** `run_agent.py` 里 `AIAgent` 的方法列表（看门面），然后直接进 `agent/conversation_loop.py` 的 `run_conversation`。

更细的走读：[`brain-walkthrough-zh.md`](./brain-walkthrough-zh.md) · [网页](./brain-walkthrough-zh.html)。

---

### 4.2 工具

**干什么：** 决定模型「能看见哪些工具、调用时跑谁」，以及终端命令实际跑在哪台机器 / 容器上。

三步缺一不可：

1. **注册：** `tools/*.py` 顶层调用 `registry.register(...)`。`model_tools.py` 一被 import 就扫描并加载。
2. **编组：** 名字必须出现在 `toolsets.py` 的某个 toolset 里。`_HERMES_CORE_TOOLS` 是各平台默认继承的核心包。
3. **暴露：** `get_tool_definitions()` 按 enabled / disabled 算出名字集合，`check_fn` 不过就藏起来（没配令牌就没有对应工具）。结果冻进 `agent.tools`，**整场对话不再换**。

执行路径反过来：

```text
模型回 tool_call
  → agent/tool_executor.py
  → AIAgent._invoke_tool
  → model_tools.handle_function_call
  → registry.dispatch
  → handler（必须返回 JSON 字符串）
```

**终端后端（`TERMINAL_ENV`）：** local、docker、singularity、modal、daytona、ssh。共同模型：每次命令新起 `bash -c`，会话用记住的 env / cwd，不是一整个长寿 shell。

更细的走读：[`tools-walkthrough-zh.md`](./tools-walkthrough-zh.md) · [网页](./tools-walkthrough-zh.html)。

**坑：**

- 注册了但没放进工具集 = 模型永远看不见。
- `check_fn` 会藏工具。Docker 没起来、token 没配，整个 toolset 可能消失。
- `_last_resolved_tool_names` 是进程全局。子 agent 跑的时候会被暂存 / 恢复。
- schema 里别点名其他 toolset 的工具。对方可能没启用，模型会幻觉去调。交叉提示要在 `get_tool_definitions()` 里动态加。

---

## 5. 第三层：往外长的能力

### 5.1 插件

**干什么：** 从仓库、用户目录、项目目录、pip 四处发现扩展，挂钩子、工具、平台、后端，**不准改核心文件**。

**关键文件：** `hermes_cli/plugins.py`（`PluginManager`、`discover_plugins()`）、`plugins/`

仓库里现在这些类：

| 目录 | 干什么 | 怎么进系统 |
|------|--------|------------|
| `memory/` | 记忆后端 | 自己扫，`memory.provider` 选一个 |
| `model-providers/` | 推理厂商 | `providers` 懒加载 |
| `platforms/` | 消息平台 | `kind=platform`，延迟 import |
| `image_gen/` `video_gen/` `web/` `browser/` | 图 / 视频 / 搜索 / 浏览器 | `kind=backend` |
| `kanban/` | 看板 dashboard + systemd | 普通插件资产 |
| `disk-cleanup`、`spotify`… | 独立功能 | `kind=standalone`，要 `plugins.enabled` |

发现时机绑在 `import model_tools` 上。只读插件状态却没 import 过的路径，要自己再调一次 `discover_plugins()`。

**红线：** 插件不准改核心文件。树里也不再收「别人家的产品」插件（可观测 SaaS、付费对接等）——自己发独立仓库，装到 `~/.hermes/plugins/`。记忆 / 模型厂商走各自发现路径，别硬塞进总管理器。

更细的走读：[`plugins-walkthrough-zh.md`](./plugins-walkthrough-zh.md) · [网页](./plugins-walkthrough-zh.html)。

---

### 5.2 技能 + 策展

**干什么：** 技能是给模型看的说明书（`SKILL.md` + 脚本），不是新工具。策展只收拾「代理自己写的」技能，过期就归档，不删。

| | `skills/` | `optional-skills/` |
|--|-----------|-------------------|
| 规模（约） | 72 个 `SKILL.md` | 101 个 `SKILL.md` |
| 默认 | 默认可加载 | 默认不激活 |
| 侧重 | 常用（github、creative、productivity…） | 重依赖 / 小众 |

技能斜杠命令会当成**用户消息**塞进去，不改系统提示，这样缓存还在。`/skills install` 默认下一会话生效，`--now` 才立即失效缓存。

**红线：**

- 描述 ≤ 60 字、一句、句号结尾。
- 正文里点名的工具必须是 Hermes 原生工具或技能声明的 MCP。
- Curator 只动 `created_by: agent` 的技能；最多归档；钉住的不动。
- 技能类工具禁止 `offset` / `limit` 分页——模型会只读第一页。

更细的走读：[`skills-walkthrough-zh.md`](./skills-walkthrough-zh.md) · [网页](./skills-walkthrough-zh.html)。

---

### 5.3 记忆 / 定时任务 / 看板

这三块都是「协作手脚」，别混。一句话：

- **记忆**是「下次再聊还认得你」——贴在主对话上，长期活着。
- **定时任务**是「到点自己跑一趟」——另开一间小屋，活过进程重启。
- **看板**是「好几个人/几个档案一起领活」——任务写在共享板上，工人是另起的进程。

旁边还有第四种寿命更短的：`delegate_task`。它是这一轮里的短期 fork，进程一死就没了。要跨重启，用 cron 或看板，别用委派。

#### 三者对照（先看这张表）

| | 记忆 | 定时任务 | 看板 |
|--|------|----------|------|
| **解决什么** | 跨会话记住你是谁、做过什么 | 到点自己跑，结果发到聊天软件 | 多个档案 / 工人一起领任务 |
| **活多久** | 跟你的 HERMES_HOME 一样久。外面后端同时只能开一个 | 写在 `jobs.json` 里，网关挂了再起来还能接着 tick | 写在共享 SQLite 里，活过重启。工人进程本身是短命的 |
| **和主对话的关系** | **贴在主对话上**：系统提示里有一块，每轮再临时塞一段回忆 | **不进主对话**。自己开 `cron_<id>_<时间>` 会话；投递默认只发消息，不写回你正在聊的那串 | **平时看不见**。普通聊天菜单里没有 kanban 工具；工人被 dispatcher 拉起来才带工具 |
| **配置入口** | `memory.provider`；`hermes memory setup / status / off` | `cron.*`；`hermes cron …` 给人用，`cronjob` 工具给模型用 | `kanban.*`；`hermes kanban …` 给人用；工具只给工人 / 编排档案 |
| **家在哪** | 档案自己的 `HERMES_HOME`（内置 `MEMORY.md` / `USER.md` + 可选外置后端） | **按档案隔离**：`get_hermes_home()/cron/jobs.json` | **故意跨档案共享**：锚在 Hermes 根目录，不是当前档案的家 |
| **谁在转** | 没有后台线程转它。主循环每轮 prefetch / 回合结束再 sync | 默认住在**网关进程**里：守护线程每 60 秒 `tick()` | 默认也住在**网关进程**里：asyncio 每 60 秒 `dispatch_once()` |
| **红线** | 树里不再加新 provider；同时只能一个外置；cron / 子代理 `skip_memory` | 不写主会话；按档案锚路径；cron 工人禁用 `cronjob` / `clarify` / `messaging` | 普通聊天不露工具；board 是硬边界；连续失败（默认 2 次）自动 block |

#### 记忆：两层，外置只能挑一个

记忆其实是**两套叠在一起**，别把它们当成同一个东西：

1. **内置本子**（`tools/memory_tool.py` 的 `MemoryStore`）——`MEMORY.md` + `USER.md`，默认开。走系统提示的「易变层」，不走 `MemoryManager`。
2. **外置后端**（`MemoryProvider` ABC）——Honcho / Mem0 这类。`MemoryManager` 管它们。`memory.provider` 空着 = 只用内置。

`hermes memory` 的帮助写得很直白：外置同时只能一个；内置本子一直在。

**树里现成的外置**（`plugins/memory/<name>/`）：

| 名字 | 一句话（来自各自 `plugin.yaml`） |
|------|--------------------------------|
| `honcho` | 跨会话用户建模，辩证问答 + 语义搜 |
| `mem0` | 服务端抽事实，语义搜 + 去重 |
| `hindsight` | 知识图谱 + 多路召回 |
| `holographic` | 本地 SQLite + FTS5，不依赖云 |
| `openviking` | 会话托管记忆，分层召回 |
| `retaindb` | 云 API，要 `RETAINDB_API_KEY` |
| `byterover` | 知识树，靠 `brv` CLI |
| `supermemory` | 语义长期记忆 + 显式工具 |

怎么选：`hermes memory setup`（curses 点一个，按它的 `get_config_schema()` 填）或直接写 `config.yaml` 的 `memory.provider: honcho`。密钥进 `.env`。`hermes memory off` 清掉外置，回到纯内置。用户自己装的后端放 `$HERMES_HOME/plugins/<name>/`，实现同一个 ABC——**不要再往仓库的 `plugins/memory/` 里加目录**。

发现规则（`plugins/memory/__init__.py`）：先扫仓库自带，再扫用户目录；重名时自带赢。CLI 子命令（比如 `hermes honcho`）**只给当前激活的那一个**注册，免得帮助页挤满关掉的后端。

**和循环怎么接线**（`agent/agent_init.py` → `turn_context.py` → `conversation_loop.py` → `run_agent.py`）：

```text
AIAgent.__init__
  skip_memory? ──是──► MemoryStore = None，MemoryManager = None
       │否
       ▼
  读 memory.memory_enabled / user_profile_enabled → 装 MemoryStore
  读 memory.provider → load_memory_provider() → MemoryManager.add_provider()
       │
       ▼  第二家外置会被拒：Already registered
  initialize_all(session_id, platform, agent_context="primary", user_id, …)

每轮开场 turn_context
  on_turn_start()          ← 先打个招呼
  prefetch_all(用户这句话)  ← 同步召回，结果先搁着

拼系统提示 system_prompt
  MemoryStore 的 MEMORY.md / USER.md     → 易变层（会破缓存，所以单独一截）
  MemoryManager.build_system_prompt()    → 外置的「静态说明书」，不是回忆正文

真正问模型 conversation_loop
  只改「这一轮用户消息」的 API 副本：
    <memory-context> … prefetch 正文 … </memory-context>
  会话库里那条用户消息原样不动 —— 回忆是这一枪临时贴的，不写进历史

回合结束 _sync_external_memory_for_turn
  被打断的回合直接跳过（半截话不当事实）
  sync_all() + queue_prefetch_all() 丢到单线程后台，绝不堵「还在跑」
```

几条容易踩的：

- `prefetch` 是「这一轮用」；`queue_prefetch` 是「趁现在给下一轮预热」。`system_prompt_block` 只放静态说明，别把召回塞进去——塞进去系统提示就变了，缓存废。
- 技能斜杠会把整份 `SKILL.md` 扩进用户消息。`MemoryManager` 先剥掉脚手架，只记住你真正说的那句；光打 `/skill` 没指令，这轮不记。
- 外置工具要过 `memory` toolset 门（`inject_memory_provider_tools`）。核心工具名（`clarify`、`delegate_task`）外置抢不走。
- 内置 `memory` 工具写成功之后，`notify_memory_tool_write` 会镜像给外置。没真正落盘（失败、等你批准）的不镜像。
- 子代理 `skip_memory=True`。活干完，**父**代理的 `on_delegation(task, result)` 才记一笔「我派出去了什么、回来了什么」。

`skip_memory=True` 的地方（这些路径不准污染用户画像）：cron 工人、`delegate_task` 子代理、策展、后台自评。注释写得很凶：cron 的系统提示写进用户画像，会把人记歪。

#### 定时任务：到点另开一间小屋

三件套：

| 文件 | 干什么 |
|------|--------|
| `cron/jobs.py` | 账本。`jobs.json`、调度解析、到期判断、跨进程锁 |
| `cron/scheduler.py` | 干活 + 投递。`tick()` / `run_job()` / `_deliver_result()` |
| `cron/scheduler_provider.py` | **谁来喊「该跑了」**。默认进程内 60 秒转一圈；`cron.provider` 可换成外面的（没有就回退内置，不能没人喊） |

**调度格式——以 `parse_schedule()` 为准**，别背 AGENTS.md 里那句过时的 `"every monday 9am"`：

| 你写 | 实际变成 |
|------|----------|
| `30m` / `2h` / `1d` | **一次性**，从现在起倒计时 |
| `every 30m` / `every 2h` | 按间隔循环 |
| `0 9 * * *` | 五段 cron（要 `croniter`） |
| `2026-06-01T09:00:00` | 一次性，钉在那个时刻（没时区就按 Hermes 配置时区） |

「每周一早上 9 点」请写成 `0 9 * * 1`。蓝图目录会把星期几编成 cron 的 dow 字段，那是另一条路，不是 `parse_schedule` 认英文句子。

到期怎么补：循环任务的宽限是**周期的一半**，夹在 120 秒～2 小时。错过太久不连开几枪，快进到下一个点，但**现在仍跑一次**，免得「跑太久 → 永远跳过」。一次性任务宽限 120 秒。账本用线程锁 + `.jobs.lock` 文件锁，网关和你在终端里 `hermes cron pause` 不会互相踩。

**投递默认不进主对话。** 每次开火自己开会话 `cron_<job_id>_<时间戳>`，`platform="cron"`。跑完可以往 Telegram / Discord 发一条，带着「Cronjob Response: …」头尾（`cron.wrap_response`，默认开）。那条消息**默认不写进**你正在聊的那串——角色交替不能被定时投递打断。想回得上话，开 `cron.mirror_delivery` 或单任务 `attach_to_session=true`（能开话题的平台会另开一条线程）。`deliver=local` 只存 `last_output`，谁也不发。

**不是 3 分钟硬砍。** 文档和技能说明还在说「3 分钟硬中断」，代码已经改成**无活动超时**：工具还在叫、流还在出字，可以跑很久；卡住默认 600 秒（`HERMES_CRON_TIMEOUT`，`0` = 不限）才 `interrupt`。另有脚本超时 `cron.script_timeout_seconds`。真防跑飞的是这套，不是墙上的 180 秒。

Cron 工人还被卸了三套工具：`cronjob`（免得它再套娃预约）、`messaging`、`clarify`（没人在旁边回答）。再叠你在 `agent.disabled_toolsets` 里写的。`skip_memory=True` 见上。

**`hermes cron` 和 `cronjob` 工具是同一本账，两扇门：**

| | `hermes cron` | `cronjob` 工具 |
|--|---------------|----------------|
| 给谁 | 人，终端里 | 模型，聊天里 |
| 动作 | list / create / edit / pause / resume / run / remove / status / tick | create / list / update / pause / resume / remove / run |
| 何时出现 | 一直有 | 要 `HERMES_INTERACTIVE` 或 `HERMES_GATEWAY_SESSION`（交互 / 网关会话）。cron 工人自己没有这套工具 |
| 提示 | 人自己写清楚 | schema 写明：新会话没有当前聊天上下文，prompt 必须自洽 |

人还能加 `--script` + `--no-agent`：到点只跑脚本，stdout 当消息，空输出就闭嘴（看门狗）。模型侧同样的字段叫 `no_agent` + `script`。`context_from` 能把任务 A 上次的输出垫进任务 B，但**不等**同一 tick 里的上游跑完。

**和网关的关系：** 网关 `start_gateway()` 里起一条 `cron-scheduler` 守护线程，`resolve_cron_scheduler().start()`。内置实现就是每 60 秒 `tick()`，心跳写在 `cron/ticker_heartbeat`。`hermes cron status` 看的是这根心跳，不是「网关进程还在不在」——线程死了、进程还活着，以前会报假健康。`.tick.lock` 保证两台机器 / 两个进程不会同时 tick。没有网关、又想试一枪：`hermes cron tick` 或 `hermes cron run <id>`。Cron **按档案隔离**：`coder` 档案的任务在 `~/.hermes/profiles/coder/cron/jobs.json`，用那份 `.env` 和技能跑。别改成共享根目录，那是 #4707 的安全边界。

创建时还会扫网关自杀命令（`cron/lifecycle_guard.py`）：prompt / 脚本里写 `hermes gateway restart` 直接拒，免得定时任务把网关打死、监督进程拉起来、会话自动续上、再约一次，10 秒一轮。

#### 看板：共享板 + 短命工人

三件套：

| 文件 | 干什么 |
|------|--------|
| `hermes_cli/kanban.py` | 给人用的 `hermes kanban …` |
| `hermes_cli/kanban_db.py` | SQLite 账本 + `dispatch_once()` |
| `tools/kanban_tools.py` | 给模型的结构化工具（不靠终端里敲 `hermes kanban`） |
| `plugins/kanban/` | 仪表盘前端 + 可选的 systemd 单元（dispatcher 想单独跑时用） |
| `gateway/kanban_watchers.py` | 网关里嵌的 dispatcher 循环 |

**Board 和 tenant 别混：**

- **Board（板）是硬墙。** 一块板一个库、一套工作区、一串 dispatcher tick。工人环境钉死 `HERMES_KANBAN_BOARD` / `HERMES_KANBAN_DB`，看不见别的板。默认板为了兼容老安装，库文件在 `<根>/kanban.db`；后来建的板在 `<根>/kanban/boards/<slug>/`。
- **Tenant（租户）是软标签。** 同一块板上的命名空间，派工时写成 `HERMES_TENANT`。列表可以按租户滤，但挡不住你拿着库文件乱翻。适合「一支工人队伍服务好几家客户」，工作区路径和记忆键再自己隔。

和 cron 相反：看板**故意跨档案共享**。锚在 Hermes 根（通常 `~/.hermes`），不是当前档案的 `HERMES_HOME`。`hermes -p coder` 和 dispatcher 领的是同一块板——这就是多档案协作的本意。每个档案再锚一次，板会按档案裂开，工人对不上。

**Dispatcher 一圈干什么**（`dispatch_once`，默认 60 秒，`kanban.dispatch_in_gateway: true`）：

1. 收回过期 / 没心跳 / 进程已死的 running
2. 父任务都做完的，todo → ready
3. 有指派人的 ready，CAS 抢锁，然后 `hermes -p <assignee> chat -q "work kanban task <id>"`
4. 连续非成功（拉不起来、超时、崩了）数到 `kanban.failure_limit`（默认 **2**）→ 自动 `blocked`，等人来看。换指派人会清零。额度墙 / 鉴权类错误会更快挡住，避免每个 tick 撞一次。

工人环境里会带：`HERMES_KANBAN_TASK`、`HERMES_KANBAN_RUN_ID`、`HERMES_KANBAN_CLAIM_LOCK`、`HERMES_KANBAN_BOARD`、`HERMES_HOME`（指派人的家）、可选 `HERMES_TENANT`。工具跑在**代理的 Python 进程**里，所以 Docker / SSH 后端里没有 `hermes` 命令、也没挂上库，照样能 `kanban_complete`。

**为什么普通聊天看不到 kanban 工具：**

名字其实写在 `_HERMES_CORE_TOOLS` 里，但每个工具挂了 `check_fn`：

- 生命周期工具（`kanban_show` / `complete` / `block` / `heartbeat` / `comment` / `create` / `link`）：`HERMES_KANBAN_TASK` 有值，**或** 当前档案的 `toolsets` 里显式写了 `kanban`
- 编排工具（`kanban_list` / `kanban_unblock`）：档案开了 `kanban`，**并且** 不是工人（工人不准枚举整块板、不准给别人解锁）

所以你日常 `hermes chat`：schema 里零条 kanban。人用 CLI、仪表盘、`/kanban`。模型只有被 dispatcher 拉去干活、或你把某个档案配成编排器时才看得到。这是省每一个 API 请求的工具税，不是漏做。

#### 和委派、和彼此：谁活过今晚

```text
delegate_task (background=true)
  这一轮里 fork，进程内队列
  子代理 skip_memory
  网关一重启 → 没了
  要跨重启：cron 或 terminal(background=True, notify_on_complete=True)

cron
  到点拉起一个短命 AIAgent
  自己的会话，skip_memory
  jobs.json 活过重启；这一枪的进程不活过重启
  一人做事，按钟点

kanban
  板上的任务活过重启
  工人是另起的 `hermes -p …` 进程，干完就走
  多人 / 多档案抢活，按状态机，不按钟点
```

选的时候可以这么想：只想「过一会儿提醒我」→ cron。想「coder 档案改代码、reviewer 档案看 diff」→ 看板。只想「这一轮平行拆三件事」→ `delegate_task`。想「下次还记得我姓什么」→ 记忆，别写进 cron 会话。

更细的走读：[`collab-walkthrough-zh.md`](./collab-walkthrough-zh.md) · [网页](./collab-walkthrough-zh.html)。

---

## 6. 第四层：底座

### 6.1 配置与档案

**配置分家：**

- `config.yaml`：行为（模型、开关、超时、显示）
- `.env`：只放密钥（API keys、tokens、passwords）

非密钥配置禁止新 `HERMES_*` 环境变量。必要时内部 bridge 到 env，用户文档仍指向 `config.yaml`。

**三条加载器，勿混用：**

| Loader | 位置 | 谁在用 |
|--------|------|--------|
| `load_cli_config()` | `cli.py` | 交互 CLI / `hermes chat` |
| `load_config()` | `hermes_cli/config.py` | `hermes tools` / setup / 多数子命令 |
| `load_gateway_config()` | `gateway/config.py` | 网关运行时，直接读 YAML |

新 key 只加一条，会出现「终端里生效、网关里没有」。

**档案（profile）** 是一整套独立的 `HERMES_HOME`：配置、密钥、会话、技能、定时任务各过各的。`_apply_profile_override()` 在其它模块 import **之前** 设环境变量。

- 代码路径用 `get_hermes_home()`
- 给用户看的路径用 `display_hermes_home()`
- 禁止写死 `~/.hermes`
- 档案是岛，运行时不互相继承配置。要「像 default」只用创建时 `--clone`

---

### 6.2 会话存储

`hermes_state.py` 的 `SessionDB` 是 SQLite + FTS5。CLI、TUI、网关共用。  
`gateway/session.py` 再包一层：这个聊天窗口对应哪段对话。

**压缩默认不换会话 id**（`compression.in_place: true`）：旧轮次软归档，id 不动。只有关掉 in-place 才拆出子会话（`parent_session_id`）。`/branch` 的孩子会显示；delegate 子 agent 会随父会话级联删。Batch / RL trajectory **故意不放这里**。

测试不准写真实 `~/.hermes/`（`tests/conftest.py` 会把 `HERMES_HOME` 指到临时目录，但不会改 `HOME`）。

---

### 6.3 测试

**不要直接跑 `pytest`。** 用 `scripts/run_tests.sh`。

它保证和 CI 同构：空环境、清密钥、`TZ=UTC`、`LANG=C.UTF-8`、每个测试文件一个新 Python 进程。官方英文还写 `-n auto` xdist——**落后了**。直接跑很容易「我这过了、CI 挂」。

不要写快照式测试（模型名单、config version 字面量、枚举个数）。要写「两份数据必须满足什么关系」的不变量。

更细的走读：[`base-walkthrough-zh.md`](./base-walkthrough-zh.md) · [网页](./base-walkthrough-zh.html)。

---

## 7. 谁可以依赖谁

```text
                    ┌─ hermes_constants ─┐
                    │  （底，谁都能引）   │
                    └────────┬───────────┘
                             │
                    hermes_cli/config.py
                    hermes_cli/profiles.py
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
 hermes_cli/plugins.py   agent/memory_*      hermes_state.py
        │                    │                    │
        │              plugins/memory/      gateway/session.py
        └──────────┬─────────┴──────────┬─────────┘
                   │                    │
            model_tools.py         cron / kanban
                   │               （起短命 agent）
              run_agent.py
                   │
         六张脸 / 定时任务工人 / 看板工人
```

**不该出现的依赖：**

- 插件回头改 `run_agent.py` / `cli.py` / `gateway/run.py`
- 总 PluginManager 去加载 memory / model-providers / context_engine（各走各的发现）
- Cron 写进你正在聊的那串对话，或默认开记忆
- 档案运行时互相读配置
- 看板工具出现在普通聊天菜单里
- 测试去写真实 HOME / 带上你的 API key
- 技能说明书里发明一个新核心工具

---

## 8. 神文件规模（便于找路）

逻辑在往外抽，但编排层仍然很大：

| 文件 | 大约行数 | 说明 |
|------|----------|------|
| `gateway/run.py` | 1.97 万 | 仍最大；已拆鉴权 / 斜杠 mixin |
| `cli.py` | 1.59 万 | 已拆 agent setup / commands mixin |
| `hermes_cli/main.py` | 1.37 万 | 所有 `hermes xxx` 子命令入口 |
| `run_agent.py` | 0.60 万 | 已从约 1.2 万瘦下，多为转发 |
| `agent/conversation_loop.py` | 0.52 万 | `run_conversation` 主体 |

---

## 9. 新人阅读顺序

1. [系列索引](./walkthrough-index-zh.md) → 本文 + 官方 [Architecture](../website/docs/developer-guide/architecture.md)
2. [网关走读](./gateway-walkthrough-zh.md)
3. [大脑循环](./brain-walkthrough-zh.md)
4. [工具系统](./tools-walkthrough-zh.md)
5. [怎么加新平台](./add-platform-walkthrough-zh.md)
6. [插件系统](./plugins-walkthrough-zh.md)
7. [技能 + 策展](./skills-walkthrough-zh.md)
8. [记忆 / 定时 / 看板](./collab-walkthrough-zh.md)
9. [配置 / 档案 / 会话 / 测试](./base-walkthrough-zh.md)
10. [TUI 与网页聊天](./tui-walkthrough-zh.md)
11. [桌面 App](./desktop-walkthrough-zh.md)
12. [编辑器 ACP](./acp-walkthrough-zh.md)
13. 跑测试：`scripts/run_tests.sh tests/<相关目录>/ -q`

---

## 10. 规模速查（约数，会变）

| 项 | 约数 |
|----|------|
| 版本 | `0.18.0`（`pyproject.toml`） |
| 内置技能 / 可选技能 | 72 / 101 |
| 推理后端插件 | ~30 |
| `tools/*.py` | ~89 |
| 消息适配器（核心 + 插件） | ~27 |
| `tests/test_*.py` | ~1853 |

数字会变。测试应断言关系，不要断言这些字面量。
