# Hermes 技能与策展走读（中文）

> **对照代码：** `agent/prompt_builder.py`、`agent/skill_commands.py`、`agent/curator.py`、`tools/skills_hub.py`  
> **配套网页：** [`skills-walkthrough-zh.html`](./skills-walkthrough-zh.html)  
> **上一篇：** [插件](./plugins-walkthrough-zh.md) · **下一篇：** [记忆 / 定时 / 看板](./collab-walkthrough-zh.md)

技能是给模型看的说明书，不是新工具。系统提示里只挂一句目录；全文靠斜杠或 `skill_view` 再读。

---

## 1. 三类货源，一个脑子

运行时真正被扫到的，几乎都在 **`~/.hermes/skills/`**。仓库里那两份只是货架。

| 货源 | 默认进脑子？ | 怎么进来 |
|------|--------------|----------|
| `skills/` 捆绑 | 安装时拷进去 | 改过的不会被更新踩掉 |
| `optional-skills/` 官方可选 | 否 | `hermes skills install official/分类/名字` |
| 你手写 / 代理写的 | 丢进 `~/.hermes/skills/` 就进 | `/learn` 或 `skill_manage(create)` |
| Hub | 装完才进 | 出处记在 `.hub/lock.json` |
| `skills.external_dirs` | 进目录和斜杠 | 策展不管；文件系统写得动就能改 |

`optional-skills/` 躺在仓库里零占用，直到你安装。

---

## 2. 加载：目录短、全文另取

系统提示里只有分类 + 名字 + **最多 60 个字的描述**。多写的字会被砍掉，模型在目录里看不见，路由会歪。

要看全文：

1. 打 `/技能名 你的请求` —— 整份说明书当成**这一轮用户消息**塞进去
2. 或让模型调用 `skill_view(name)` —— 一次读完整份，没有分页

**为什么必须是用户消息：** 改系统提示会打断前缀缓存。斜杠是「这一轮多塞一条」，系统提示一字不动。`/reload-skills` 只重扫斜杠表，故意不改系统提示。

`/skills install` 默认下一会话才进目录。`--now` 立刻失效缓存，这轮更贵。打 `/名字` 不需要 `--now`。

---

## 3. 策展：只收拾代理自己堆的

不是给官方目录做编辑。会被自动流转的，要同时满足：不是捆绑、不是 hub、并且打了 `created_by: agent`。

这个标记**只在后台自我改进**时打。你在对话里让代理新建的，算你授意，策展不管。

流转：闲一个月标成陈旧 → 再闲更久就整目录搬到 `.archive/`。**不删除。** 钉住的、被定时任务引用的，不动。捆绑技能默认也可能被闲置归档（`prune_builtins`），唯一死保的是 `plan`。

后台的「删除」其实是归档，还能 `hermes curator restore`。真删只发生在你当面授意。

---

## 4. 怎么写一份技能

1. 描述一句、不超过 60 个字、句号结尾。说能力，不说实现。
2. 正文里的工具名用 Hermes 的：`` `terminal` `` `` `read_file` `` `` `search_files` ``，不要写 grep/cat。
3. 章节：何时用、前提、怎么跑、速查、步骤、坑、怎么验收。
4. 脚本放 `scripts/`，参考放 `references/`。
5. 测试放 `tests/skills/test_<名字>_skill.py`，不许真上网。

个人技能丢进 `~/.hermes/skills/<名字>/SKILL.md` 即可。重依赖、小众的放 `optional-skills/`。不要为「教模型怎么做事」加新核心工具。

现有捆绑经常超 60 字——新技能别学它们，目录里只会剩下前 57 个字。

---

## 5. 红线

1. 技能类工具禁止分页。模型会读第一页然后假装看完。
2. 别改系统提示来「激活技能」。目录是会话级的；全文用斜杠或 `skill_view`。
3. `created_by` 不是「代理碰过」。只有后台 fork 的新建才打标。
4. 策展最大杀伤是归档，不是删除。
5. 外挂目录不是只读墙，进程写得动就能改。
6. Hub 装了才进提示。仓库货架本身零占用。
