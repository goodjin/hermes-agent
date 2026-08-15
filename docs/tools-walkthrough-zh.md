# Hermes 工具系统走读（中文）

> **对照代码：** `tools/registry.py`、`model_tools.py`、`toolsets.py`  
> **配套网页：** [`tools-walkthrough-zh.html`](./tools-walkthrough-zh.html)  
> **上一篇：** [大脑](./brain-walkthrough-zh.md) · **下一篇：** [加平台](./add-platform-walkthrough-zh.md)

大脑决定「这一轮说什么」；工具决定「菜单上有什么、后厨在哪炒」。

---

## 1. 三步缺一不可

```text
tools/*.py 顶层 register()
  → toolsets.py 里有这个名字
  → get_tool_definitions() 拍成清单，冻进这一场对话
```

**只注册、不写进工具集，模型永远看不见。**

### 注册

`model_tools.py` 一被 import，就扫描 `tools/*.py` 顶层的 `registry.register(...)`，再发现插件。`mcp_tool.py` 故意不自动扫。

`requires_env` **不参与门控**，只给界面显示「缺哪个密钥」。真正让工具从模型眼前消失的是 `check_fn`（有 30 秒缓存和 60 秒失败宽限，避免 Docker 抖一下就把读文件抽走）。

### 编组

`_HERMES_CORE_TOOLS` 是 CLI 和几乎所有消息平台的默认腰。改一处，各平台一起变。

在核心列表里 ≠ 每次都带上。没配 Home Assistant 令牌，相关工具照样藏着。

Webhook 默认是缩小包（几乎只有搜索、视觉、提问），防注入直接打本机。这不是漏了。

### 暴露

`AIAgent` 创建时拍一张快照，整场对话不再换。中途换工具集会打破提示缓存。

用户开关现码是 **`platform_toolsets.<平台>`**，不是旧文档写的 `tools.<platform>.enabled`。全局还能用 `agent.disabled_toolsets` 做减法。禁用 `hermes-discord` 这种包名，不会把核心的终端和读文件一起抽空。

---

## 2. 模型点了工具名之后

```text
tool_executor（并行或串行）
  → invoke_tool
  → 是大脑专属？用这个 agent 身上的仓库
  → 否则 handle_function_call → registry.dispatch
  → 必须返回 JSON 字符串
```

文档写「多个就并行」偏乐观。现码：提问、终端、委派、写同一文件 → 串行；只读或路径不重叠 → 并行。

### 必须由大脑自己处理

待办、记忆、会话搜索、委派，schema 在名册里，执行权在 agent 身上。普通分发传不进仓库，会报「必须由 agent loop 处理」。

现码里提问、读终端、记忆后端自己的工具，也在 `invoke_tool` 里截获。两条路径不完全对称：绕过 `invoke_tool` 直接分发，回调可能是空的。

---

## 3. 终端：六个后厨，每次新开一份 bash

用户写 `terminal.backend`。代码读的是桥过去的环境变量，好让子进程同一套。

六个：本机、Docker、SSH、Singularity、Modal、Daytona。共同模型：每次命令新起 `bash -c`，不是一直挂着的那个壳。持久的是环境快照和当前目录，所以 `cd` / `export` 下次还在。

文件工具和终端共用探活。Docker 探活失败，`read_file` 也会从菜单消失。

---

## 4. 危险命令怎么问人

顺序大致是：隔离容器可跳过（绑了宿主机目录的 Docker **不跳**）→ 硬禁（格式化磁盘、`rm -rf /`，yolo 也过不了）→ 智能判断或弹窗 / 聊天按钮。

网关里：大脑线程卡住等；用户 `/approve` `/deny` 必须穿过两道闸。沉默 ≠ 同意。超时和拒绝都是硬拦，并写明不要改写重试。

---

## 5. 该不该加核心工具

从省到费：

1. 终端 + 读文件 + 一份技能说明书
2. CLI 子命令 + 技能
3. 没配密钥就不出现的门控工具
4. 插件 `ctx.register_tool`
5. MCP
6. **最后才是新核心工具**（几乎人人用，且终端做不了）

加核心必须两处都改：`tools/xxx.py` 注册 + `toolsets.py` 写进某组。少一步模型看不见。

---

## 6. 红线

1. 会话中途不准换工具清单。
2. 工具说明书里别点名其它组的工具。对方可能没开，模型会幻觉去调。交叉提示要在拼清单时动态补。
3. 处理器必须返回 JSON 字符串。
4. 大脑专属工具禁止当普通工具分发。
5. 插件不准改核心文件。
6. 硬禁审批不可旁路。
7. 给「必须读完」的说明书加分页，模型会只读第一页。

文档和代码已经分叉的地方：探活缓存时长、MCP 发现时机、平台开关的配置键、同名覆盖默认拒绝。以代码为准。
