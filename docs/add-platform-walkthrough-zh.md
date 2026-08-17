# 怎么给 Hermes 加一个新聊天平台（中文）

> **对照：** `gateway/platforms/ADDING_A_PLATFORM.md`、`plugins/platforms/irc/`、`plugins/platforms/telegram/`  
> **配套网页：** [`add-platform-walkthrough-zh.html`](./add-platform-walkthrough-zh.html)  
> **上一篇：** [工具](./tools-walkthrough-zh.md) · **下一篇：** [插件](./plugins-walkthrough-zh.md) · **总览：** [模块走读](./architecture-walkthrough-zh.md)

**走插件，不要往 `gateway/platforms/` 里塞新文件。** 内置路径要改十多处，漏一项就会半残：能连上但定时任务发不出去，或状态页看不见。

---

## 1. 最小步骤

1. 定一个全小写名字，和目录一致，例如 `myplat`
2. 建目录：仓库里 `plugins/platforms/myplat/`，或用户目录 `~/.hermes/plugins/myplat/`
3. `plugin.yaml` 写 `kind: platform`，`name` 用 `myplat-platform`
4. `__init__.py` 只导出 `register`
5. `adapter.py` 继承 `BasePlatformAdapter`，实现四个必做方法
6. `register(ctx)` 里 `ctx.register_platform(...)`
7. 用户插件还要 `hermes plugins enable myplat`
8. `hermes gateway setup` → `start`，对机器人说一句话

用户插件默认不加载。随包的 `kind: platform` 才会延迟注册，平时聊天不会把你的 SDK 拉进来。

---

## 2. 适配器必做四件事

| 方法 | 干什么 |
|------|--------|
| `connect()` | 连上、开监听、成功就标记已连接。里面加 token lock |
| `disconnect()` | 停监听、**释放 lock**、标记断开 |
| `send()` | 发文本，返回 `SendResult` |
| `get_chat_info()` | 至少返回名字和类型（私聊/群/频道） |

`send_typing` 不是必做，基类默认空。文档若写成必做，以代码为准。

入站固定三步：

```text
source = self.build_source(chat_id=..., chat_type=..., user_id=...)
event = MessageEvent(text=..., source=source, message_id=...)
await self.handle_message(event)
```

不要自己拼来源，更不要自己拼窗口键。过滤自己发出的回声，否则会自己跟自己聊。

`__init__` 里 `super().__init__(config, Platform("myplat"))` 能过：注册表会给插件名造一个伪枚举成员，**不用改核心 enum**。

---

## 3. 信封上必须填对的

- **chat_id**：回信目标。私聊没这个，所有人会挤进同一段对话
- **chat_type**：`dm` / `group` / `channel`
- **user_id**：鉴权 + 群里按人分会话。必须稳定，别用会改的昵称
- **thread_id**：有话题就填，不要自己拼进窗口键
- **text**：命令靠是不是 `/` 开头来认

图和语音：先把字节缓存成本地文件，填进 `media_urls`，不要填远程网址。

---

## 4. 鉴权、家、定时任务、锁

`register_platform` 里挂上：

- `allowed_users_env` / `allow_all_env`：白名单。默认拒绝
- `env_enablement_fn`：只写了 `.env` 也能让状态页看见这个平台
- `cron_deliver_env_var`：**和** `standalone_sender_fn` 两个都要。缺第二个，定时任务会火，但报「没有活着的适配器」
- token lock：抄 Telegram 的 `_acquire_platform_lock`，不要抄 IRC 里把返回值当纯布尔用（已经过时）

家频道：播种函数返回 `home_channel: {chat_id, name}`，或让用户 `/sethome`。

同一份机器人凭证不能被两个档案同时用。`connect` 失败也要释放锁，否则下次启动会报被占用。

---

## 5. 可选能力按需加

基类都有默认，不覆盖也能跑，只是体验差。

| 能力 | 怎么接 |
|------|--------|
| 图 / 语音 | 覆盖 `send_image` / `send_voice`；入站用缓存函数 |
| 按钮审批 | 自己实现 `send_exec_approval`；点击直接调 resolver，不要当成普通聊天 |
| 流式 | 覆盖 `edit_message`；不支持就保持失败，系统会改发新消息 |
| 话题 | `build_source(..., thread_id=...)`，发送时带回同一线程 |

按钮发生在大脑正等着的时候，必须走两道闸旁路，否则死锁。

---

## 6. 测试

不要 `sys.path.insert` 再 `from adapter import`。两个插件都叫 `adapter.py`，并行测试会抢模块名。

```python
from tests.gateway._plugin_adapter_loader import load_plugin_adapter
_mod = load_plugin_adapter("myplat")
```

测关系，不测「现在有几个平台」：播种和 extra 对得上、`register` 把钩子挂上了、入站字段对。

```bash
scripts/run_tests.sh tests/gateway/test_myplat.py -q
```

---

## 7. 对照清单

1. 目录 + `kind: platform` + 导出 `register`
2. 四个必做方法
3. 入站三步：`build_source` → 信封 → `handle_message`
4. 鉴权环境变量、提示语
5. 播种函数 + 家频道
6. 定时任务两个钩子都挂
7. token lock
8. 用户插件要 enable
9. 测试用共享加载器
10. **没改** `gateway/run.py`、核心 enum、`cron/scheduler.py`、`toolsets.py` —— 改了说明走错路了

最小可用抄 `plugins/platforms/irc/`。图、按钮、流式再对照 Telegram。
