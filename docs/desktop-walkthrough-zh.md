# Hermes 桌面 App 走读（中文）

> **对照代码：** `apps/desktop/`、`apps/shared/`、`electron/backend-command.cjs`  
> **配套网页：** [`desktop-walkthrough-zh.html`](./desktop-walkthrough-zh.html)  
> **上一篇：** [TUI](./tui-walkthrough-zh.md) · **下一篇：** [编辑器 ACP](./acp-walkthrough-zh.md)

桌面是**另一张聊天脸**。自己画对话和输入框，**不嵌**终端界面。网页后台的聊天页才嵌 TUI。

---

## 1. 和另外两张脸怎么分

| | 桌面 | 终端 TUI | 网页聊天 |
|--|------|----------|----------|
| 谁画对话 | Electron + React | Ink | 嵌进去的 Ink |
| 后端 | 自己拉起 `hermes serve` | 自己的 `tui_gateway` 子进程 | 仪表盘进程里的网关 |
| 老版本 | 不认 `serve` 就退回 `dashboard --no-open` | — | — |

`serve` 和 `dashboard --no-open` 是同一套无界面后端。桌面**不打开**浏览器。远程模式只连已经在跑的后端，不会替你在远端启动。

官方有的页还写远程请跑 `dashboard --no-open`——能用，但现在推荐 `hermes serve`。

---

## 2. 两条管子，不共用网页

桌面和网页可以共用 `@hermes/shared` 里的 JSON-RPC 客户端，**不能** import `web/` 里的页面。

- **WebSocket：** 对话、工具进度、斜杠工人
- **REST（经 Electron）：** 设置、技能、定时、档案管理

会话改标题走 `session.title` RPC，不要用 REST 改名——运行中的 id 会 404。

多档案可以同时连：主插座 + 后台插座。换档案不用重启整个 App。`/profile` 只改「下一句新对话用谁」，不是重装。

输入框里选的模型和设置页的默认模型**可以不一样**。这是粘性记忆，不是 bug。

---

## 3. 斜杠：一张表，三道闸

真相在 `apps/desktop/src/lib/desktop-slash-commands.ts`。官方还写「大约 19 条」——**过时了**，以这张表为准。

| 闸 | 函数 | 干什么 |
|----|------|--------|
| 能不能跑 | `isDesktopSlashCommand` | 内置能跑的 + 技能 / 快捷命令 |
| 出不出现在补全 | `isDesktopSlashSuggestion` | 藏终端专用、设置页已有的；**技能要出现** |
| 是不是扩展 | `isDesktopSlashExtensionCommand` | 不在内置表里的 |

策展是为了少吵，不是把你装的技能藏起来。收紧白名单时，两路补全都要放行扩展命令，否则「能打不能搜」，看起来像丢了功能。

派发：本地动作（`/new` `/yolo` `/skin`）自己做；其余 `slash.exec`，不行再 `command.dispatch`。技能变成一条普通消息发出去。

`/browser` 只在本机后端能用，远程会拒绝。

---

## 4. 测试

先在仓库根 `npm install`，再到 `apps/desktop`：

```bash
npm run test:ui -- src/lib/desktop-slash-commands.test.ts
```

根目录没有 vitest 脚本。官方写「仓库根 vitest」指的是依赖装在根上，命令在桌面包里跑。

---

## 5. 红线

1. 别把网页组件搬进桌面。传输层可以共用，页面不行。
2. 技能和快捷命令必须能出现在补全里。
3. 不要假设只有一条 WebSocket。
4. 远程能力会降级，先查是不是 local-only。
5. 老 `hermes` 没有 `serve` 时必须能退回，否则升级中途桌面全挂。
