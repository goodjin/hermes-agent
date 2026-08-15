# Hermes 编辑器 ACP 走读（中文）

> **对照代码：** `acp_adapter/`、`acp_registry/agent.json`、`toolsets.py` 的 `hermes-acp`  
> **配套网页：** [`acp-walkthrough-zh.html`](./acp-walkthrough-zh.html)  
> **上一篇：** [桌面 App](./desktop-walkthrough-zh.md) · **总览：** [模块走读](./architecture-walkthrough-zh.md)

编辑器里的那张脸。还是同一套大脑，只是说话方式换成 Agent Client Protocol。

---

## 1. 和 TUI 那套 RPC 不是一回事

两边都是标准输入输出上的 JSON，**方法名完全不同**。TUI 客户端连不上 `hermes acp`，编辑器也连不上 `tui_gateway`。

标准输出只能给协议用。`print` 调试会把编辑器搞崩。日志和给人看的字走标准错误。

启动：

```bash
hermes acp
# 或 hermes-acp
```

要先装可选依赖：`pip install -e '.[acp]'`。Zed 商店走 `uvx --from 'hermes-agent[acp]==版本' hermes-acp`。

JetBrains 文档有的让你指 `acp_registry` 目录——那是发布清单，**不是**启动命令。应配 `hermes acp`。

---

## 2. 一次对话怎么走

编辑器发 `prompt` → 主线程收协议 → 线程池里跑同步的 `AIAgent.run_conversation()` → 工具进度、想法、正文用 notification 推回去。

同时最多大约 4 个会话在跑。同一会话连发两条，第二条会排队，这是设计。

工作区路径会翻译：Windows 盘符在 WSL 里变成 `/mnt/e/...`。附件也走这套。

工具集是缩小过的 `hermes-acp`：有文件、终端、浏览器、技能，**没有**澄清、定时、发消息、画图。编辑器还可以再塞 MCP 进来。

---

## 3. 两个 id，别混

| | 谁用 | 能不能换 |
|--|------|----------|
| ACP session_id | 编辑器握手 | **不能换**。压缩、重连都认这个 |
| Hermes 内部 session_id | 大脑 / 数据库 | 老压缩模式可能换；用 provenance 告诉编辑器 |

用户指南还写「会话只在内存、重启就没」——**落后了**。已经写入 `state.db`，`source=acp`，重启能恢复。

`session/load` 必须先把历史重放完，再回 RPC。晚一步，Zed 会拿到空白对话。

`/compact` 在 ACP 里会暂时摘掉 SessionDB，免得压缩把稳定 id 拆成两条。

---

## 4. 两套审批 + 九条斜杠

终端危险命令：允许一次 / 本会话 / 永远 / 拒绝。超时当拒绝。

改文件另有一套（只在 ACP）：编辑器可选「先问 / 工作区自动过 / 本会话少问」。`.env`、密钥文件仍要问。

斜杠只有九条本地处理：`/help` `/model` `/tools` `/context` `/reset` `/compact` `/steer` `/queue` `/version`。其它 `/xxx` 当普通消息交给模型。不是完整 CLI 命令表。

`--accept-hooks` 写在参数里，**没有接到 ACP**，设了也没用。

---

## 5. 红线

1. 标准输出只给协议。
2. 加载会话必须先重放历史再回包。
3. ACP 的 session_id 必须稳定。
4. 并发会话用上下文变量隔离，别用全局环境变量抢。
5. 别把 ACP 和 TUI 的 JSON-RPC 混着用。
