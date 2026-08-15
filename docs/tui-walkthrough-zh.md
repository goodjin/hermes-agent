# Hermes TUI 与网页聊天走读（中文）

> **对照代码：** `ui-tui/`、`tui_gateway/`、`hermes_cli/pty_bridge.py`、`hermes_cli/web_server.py`  
> **配套网页：** [`tui-walkthrough-zh.html`](./tui-walkthrough-zh.html)  
> **上一篇：** [配置 / 档案 / 会话 / 测试](./base-walkthrough-zh.md) · **下一篇：** [桌面 App](./desktop-walkthrough-zh.md)

终端里那张新脸，和网页后台的聊天页，其实是同一套屏幕。网页只是把这套屏幕塞进浏览器。

---

## 1. 谁画屏、谁干活

```text
你敲字
  → Node（Ink）画界面
  → 一行一行 JSON-RPC
  → Python（tui_gateway）建 / 复用 AIAgent
  → 字和工具进度再推回来
```

终端里：`hermes --tui` 拉起 Node，Node 再拉起 `python -m tui_gateway.entry`。

网页里：**不是**再包一层 `hermes --tui`。后台直接跑 `node ui-tui/dist/entry.js`，用环境变量告诉它「你在仪表盘里」。官方还写 spawn `hermes --tui`——**落后了**。

斜杠命令另有一个工人进程（经典 CLI 那套）。父进程挂了，界面只会说「后端没了」。崩溃日志在档案家的 `logs/tui_gateway_crash.log`。

---

## 2. 斜杠分三路

1. **本地登记表**（`ui-tui/src/app/slash/registry.ts`）：`/help` `/quit` `/clear` `/resume` `/skin` 等。很多仍会调 RPC，只是不经过斜杠工人。
2. **其余**先 `slash.exec`（工人里跑经典 CLI）。
3. 工人不认（技能、快捷命令）再 `command.dispatch`。技能会变成一条普通用户消息发出去。

`/resume` 没参数是打开会话列表；有参数才直接恢复。

---

## 3. 审批怎么弹

Python 侧 `_block()`：发事件 → 等你点 → 超时默认否。

四类：审批、澄清、sudo、密钥。Ink 用浮层接，点完回 `*.respond`。网页聊天页不自己做这套弹窗——嵌进去的 TUI 自己弹。

皮肤：启动第一帧 `gateway.ready` 带皮肤；换肤走 `skin.changed`。网页 xterm 只涂底色，字和框还是 Ink 画的。

---

## 4. 网页聊天是三条管子

| 管子 | 干什么 |
|------|--------|
| `/api/pty` | 真终端画面（字节进出） |
| `/api/ws` | 结构化事件（侧栏用） |
| `/api/events` | 会话信息推送 |

改窗口大小：浏览器发 `\x1b[RESIZE:列;行]`，服务端拦下来调 PTY，**不写进终端**。

鉴权：本机用一次性 token；开了登录用单次票。浏览器不能给 WebSocket 加 Authorization 头，所以票在地址栏。

切到别的档案时，**不准**共用仪表盘内存里那份网关，必须另起一个 `tui_gateway`。否则你会看到 default 档案的会话。

原生 Windows 没有这套 PTY。文档还提 `pywinpty`——**代码没接**。WSL 可以。

仪表盘里禁止 `/quit` 把终端杀掉（`HERMES_TUI_DASHBOARD=1`）。

---

## 5. 红线

1. **不要在网页 React 里重写对话和输入框。** 要改聊天体验，改 Ink。侧栏、选模型、会话列表可以是 React，坏了不能拖死终端。
2. 帧必须一行一条 JSON，写完要立刻送出去，否则握手会卡住。
3. 档案隔离的聊天必须自己起后端。
4. 这是两三个进程，别当单进程调试。
