# Hermes 插件系统走读（中文）

> **对照代码：** `hermes_cli/plugins.py`、`plugins/`、`providers/__init__.py`  
> **配套网页：** [`plugins-walkthrough-zh.html`](./plugins-walkthrough-zh.html)  
> **上一篇：** [加平台](./add-platform-walkthrough-zh.md) · **下一篇：** [技能](./skills-walkthrough-zh.md)

插件是往外长能力的正路：**不改核心文件**，挂钩子、工具、平台、后端。

---

## 1. 从哪发现、谁覆盖谁

总入口 `discover_plugins()`。扫描顺序（后到的同名覆盖前面的）：

1. 仓库 `plugins/`
2. 当前档案的 `$HERMES_HOME/plugins/`
3. 项目 `./.hermes/plugins/`（默认关，要环境变量才开）
4. pip 的 `hermes_agent.plugins`

总管理器**故意不加载**这几类，各走各的发现：

| 种类 | 谁加载 | 怎么激活 |
|------|--------|----------|
| 普通 standalone | 总管理器 | 必须写进 `plugins.enabled` |
| backend（搜图/搜网页等） | 总管理器 | 随包的自动开；用户装的要 enable |
| platform | 总管理器延迟 import | 随包自动登记；通道还要在网关里打开 |
| model-provider | `providers` 懒加载 | `--provider` / 配置选模型 |
| memory | `plugins/memory/` 自己扫 | `memory.provider` 选一个 |
| context engine | 自己扫 | `context.engine` |

没写 `kind` 时，会读源码猜：像记忆后端就当 exclusive，像模型厂商就当 model-provider。猜错会双重注册。

官方文档还写「随包一律自动加载」——**落后了**。随包的普通插件也要 enable；随包的 backend / platform 才自动进。

---

## 2. `register(ctx)` 能挂什么

- 钩子、中间件（能改行为，不是只看）
- 工具、斜杠命令、`hermes xxx` 子命令
- 平台适配器
- 图 / 视频 / 搜索 / 浏览器 / TTS 等后端
- 技能（要显式 `skill_view("plugin:skill")` 才读，不进默认目录）
- `ctx.llm` 借用用户当前模型（换模型要配置允许）

**不能**在总 ctx 上挂记忆后端。记忆走自己那条线。

换掉内置工具：随包默信；用户插件必须 `allow_tool_override: true`。

---

## 3. 钩子何时被叫

最常用的：

| 钩子 | 何时 | 返回值有没有用 |
|------|------|----------------|
| `pre_tool_call` | 工具执行前 | 可以拦住 |
| `post_tool_call` | 工具执行后 | 只看 |
| `pre_llm_call` | 进循环前 | 只能往**本轮用户消息**塞字，不准改系统提示 |
| `transform_llm_output` | 收尾 | 第一个非空字符串替换回复 |
| `pre_gateway_dispatch` | 网关鉴权前 | 可丢掉或改写正文 |
| `on_session_end` | **每条用户消息结束** | 名字骗人，别在这里关连接 |
| `on_session_finalize` | 会话真正拆掉 | 这里才关连接 |

未知钩子名会挂上但没人调用，只有一句警告。

---

## 4. 最小步骤

放到 `~/.hermes/plugins/hello/`：`plugin.yaml` + `__init__.py` 里 `register(ctx)` 登记一个工具，然后：

```bash
hermes plugins enable hello
```

用户插件默认不开。`hermes plugins install` 也不问就开，要加 `--enable`。

---

## 5. 红线

1. 不准改 `run_agent.py` / `cli.py` / `gateway/run.py`。缺能力就加通用钩子。
2. 别人家的 SaaS、付费对接，不要再往这个仓库的 `plugins/` 里塞。自己发独立仓库。
3. 记忆后端树里不再加新的。
4. 发现时机绑在 `import model_tools`。只读插件状态却没 import 过的路径，要自己再发现一次。
5. 覆盖方向别混：总管理器和模型厂商是后到的赢；记忆是**随包的赢**。
6. `requires_env` 不挡加载。没密钥时工具自己的 `check_fn` 才会藏起来。
