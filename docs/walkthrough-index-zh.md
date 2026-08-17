# Hermes 中文走读索引

> **配套网页：** [`walkthrough-index-zh.html`](./walkthrough-index-zh.html)（点卡片进各篇）  
> **对照代码：** 仓库当前 `main`（Hermes `0.18.0`）

同一套大脑，挂在终端、聊天软件、桌面、网页和编辑器上。先看总览，再按你要改的那一层点进去。

---

## 从这里开始

| 篇 | 网页 | 文字 |
|----|------|------|
| 整仓四层十二块 | [html](./architecture-walkthrough-zh.html) | [md](./architecture-walkthrough-zh.md) |

---

## 第一层 · 你从哪进来

| 篇 | 一句话 | 网页 | 文字 |
|----|--------|------|------|
| 消息网关 | 聊天软件来一条，两道闸再交给大脑 | [html](./gateway-walkthrough-zh.html) | [md](./gateway-walkthrough-zh.md) |
| TUI 与网页聊天 | 屏幕是 TypeScript 画的；网页嵌的是同一套 | [html](./tui-walkthrough-zh.html) | [md](./tui-walkthrough-zh.md) |
| 桌面 App | 自己画对话，不嵌终端 | [html](./desktop-walkthrough-zh.html) | [md](./desktop-walkthrough-zh.md) |
| 编辑器 ACP | 和 TUI 那套 RPC 连不上；标准输出只给协议 | [html](./acp-walkthrough-zh.html) | [md](./acp-walkthrough-zh.md) |

---

## 第二层 · 真正干活

| 篇 | 一句话 | 网页 | 文字 |
|----|--------|------|------|
| 大脑循环 | 一门面、一循环；系统提示尽量一字不改 | [html](./brain-walkthrough-zh.html) | [md](./brain-walkthrough-zh.md) |
| 工具系统 | 注册了不等于模型看得见 | [html](./tools-walkthrough-zh.html) | [md](./tools-walkthrough-zh.md) |
| 怎么加新聊天平台 | 走插件，别往核心目录塞 | [html](./add-platform-walkthrough-zh.html) | [md](./add-platform-walkthrough-zh.md) |

---

## 第三层 · 往外长能力

| 篇 | 一句话 | 网页 | 文字 |
|----|--------|------|------|
| 插件系统 | 不改核心；普通插件要手动打开 | [html](./plugins-walkthrough-zh.html) | [md](./plugins-walkthrough-zh.md) |
| 技能 + 策展 | 说明书不是新工具；全文当用户消息 | [html](./skills-walkthrough-zh.html) | [md](./skills-walkthrough-zh.md) |
| 记忆 / 定时 / 看板 | 三种寿命，别混着用 | [html](./collab-walkthrough-zh.html) | [md](./collab-walkthrough-zh.md) |

---

## 第四层 · 家底

| 篇 | 一句话 | 网页 | 文字 |
|----|--------|------|------|
| 配置 / 档案 / 会话 / 测试 | 三条加载器；档案是岛；测试走脚本 | [html](./base-walkthrough-zh.html) | [md](./base-walkthrough-zh.md) |

---

## 建议顺序

总览 → 网关 → 大脑 → 工具 → 加平台 → 插件 → 技能 → 协作 → 底座 → TUI → 桌面 → 编辑器。

测试用 `scripts/run_tests.sh`，不要直接 `pytest`。
