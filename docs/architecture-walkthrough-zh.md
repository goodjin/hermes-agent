# Hermes Agent 模块走读（中文）

> **读者：** 想先摸清整仓结构的开发者与贡献者  
> **对照官方文档：** [Architecture](../website/docs/developer-guide/architecture.md)  
> **对照代码：** 以仓库当前 `main` 为准（Hermes `0.18.0`）  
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

**坑：** PTY 只认 POSIX，原生 Windows 的 `/chat` 不可用（WSL 可以）。侧栏可以是 React，但失败不能拖死终端。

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

---

### 3.6 编辑器集成（ACP）

**干什么：** 让 VS Code / Zed / JetBrains 把 Hermes 当编辑器里的 Agent。

**关键文件：** `acp_adapter/entry.py`、`acp_adapter/server.py`、`acp_adapter/session.py`

也是 stdin/stdout 上的 JSON-RPC，但协议和 TUI 那套**不是一回事**。标准输出只能给协议用，`print` 调试会把编辑器搞崩。

`session/load` 必须先把历史用 notification 重放完，再回 RPC——Zed 等客户端按这个时序接 transcript。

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

---

### 5.3 记忆 / 定时任务 / 看板

这三块都是「协作手脚」，别混：

| 块 | 解决什么 | 活过多久 | 关键入口 |
|----|----------|----------|----------|
| **记忆** | 跨会话记住你是谁、做过什么 | 长期。外面后端同时只能开一个 | `agent/memory_manager.py` + `plugins/memory/` |
| **定时任务** | 到点自己跑，结果发到聊天软件 | 活过进程重启 | `cron/jobs.py` + `cron/scheduler.py` |
| **看板** | 多个实例一起领任务 | 活过重启，板与板互相看不见 | `hermes_cli/kanban.py` + `tools/kanban_tools.py` |

**记忆红线：** 树里不再加新 memory provider。新后端独立仓库，实现同一个 ABC。Cron 显式 `skip_memory=True`，免得定时任务污染用户画像。

**定时任务红线：** 必须锚在 `get_hermes_home()`。投递**不写回**用户主会话，自己开 cron 会话，避免角色交替被打乱。3 分钟硬中断防跑飞。后台 `delegate_task` 活不过进程重启；要耐久就用 cron。

**看板红线：** 别把 kanban 工具默认塞进核心 toolset。只有 `HERMES_KANBAN_TASK` 或配置开了 `kanban` toolset 才出现。Board 是硬边界；连续失败（默认 2 次）自动 block。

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

压缩会拆出子会话（`parent_session_id`）。`/branch` 的孩子会显示；delegate 子 agent 会随父会话级联删。Batch / RL trajectory **故意不放这里**。

测试不准写真实 `~/.hermes/`（`tests/conftest.py` 会把 `HERMES_HOME` 指到临时目录）。

---

### 6.3 测试

**不要直接跑 `pytest`。** 用 `scripts/run_tests.sh`。

它保证和 CI 同构：空环境、清密钥、`TZ=UTC`、`LANG=C.UTF-8`、每个测试文件一个新 Python 进程。直接跑很容易「我这过了、CI 挂」。

不要写快照式测试（模型名单、config version 字面量、枚举个数）。要写「两份数据必须满足什么关系」的不变量。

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

1. 本文 + 官方 [Architecture](../website/docs/developer-guide/architecture.md)
2. [网关走读](./gateway-walkthrough-zh.md)
3. [大脑循环](./brain-walkthrough-zh.md)
4. [工具系统](./tools-walkthrough-zh.md)
5. [怎么加新平台](./add-platform-walkthrough-zh.md)
6. 跑测试：`scripts/run_tests.sh tests/<相关目录>/ -q`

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
