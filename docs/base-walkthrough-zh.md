# Hermes 配置 / 档案 / 会话 / 测试走读（中文）

> **对照代码：** `hermes_cli/config.py`、`cli.py`、`gateway/config.py`、`hermes_constants.py`、`hermes_state.py`、`scripts/run_tests.sh`  
> **配套网页：** [`base-walkthrough-zh.html`](./base-walkthrough-zh.html)  
> **上一篇：** [记忆 / 定时 / 看板](./collab-walkthrough-zh.md) · **下一篇：** [TUI 与网页聊天](./tui-walkthrough-zh.md) · **总览：** [模块走读](./architecture-walkthrough-zh.md)

第四层是家底：设置从哪读、每个档案住哪、对话记在哪、测试怎么跑才和 CI 一样。

---

## 1. 配置：行为一本，密钥一本

- `config.yaml`：模型、开关、超时、显示。给人看的都写这里。
- `.env`：只放密钥。不要再发明新的「请用户设 `HERMES_*`」——那不是密钥。

内部需要环境变量时，从 yaml **桥过去**（比如 `terminal.cwd` → `TERMINAL_CWD`）。`.env` 里的 `MESSAGING_CWD`、手写 `TERMINAL_CWD` 已经弃用，启动会警告。

只在现有栏目下加一个可选开关，**不用**改 `_config_version`。要改名、搬家、清旧字段，才写迁移并升版本。

---

## 2. 三条加载器，别只改一条

同一份 `config.yaml`，三条路读法不一样：

| 谁 | 函数 | 会不会补默认值 |
|----|------|----------------|
| 交互终端 | `cli.py` 的 `load_cli_config()` | 用自己那份 defaults，**不是** `DEFAULT_CONFIG` |
| `hermes tools` / setup / 多数子命令 | `load_config()` | 会。先拷 `DEFAULT_CONFIG` 再和用户 yaml 深合并 |
| 网关运行时 | `load_gateway_config()` | **不会**全量合并。只抽它认识的键 |

新开关只加进 `DEFAULT_CONFIG`：子命令看得到，聊天网关可能没有。终端要看见，还得补 `cli.py` 那份 defaults，或让用户 yaml 里已经写了这个键。

网关里个别地方会再调 `load_config()`，那些点有完整默认；**启动那条桥**只搬写死的几项（工作目录、时区等）。

---

## 3. 档案：两套锚，别用错

档案是一整套独立的家：配置、密钥、会话、技能、定时任务各过各的。启动时 `_apply_profile_override()` 在几乎所有 import **之前** 设好 `HERMES_HOME`。

| 函数 | 锚在哪 | 干什么 |
|------|--------|--------|
| `get_hermes_home()` | 当前档案 | 代码读写文件 |
| `display_hermes_home()` | 同上，写成 `~/…` | 打印给用户看 |
| `get_default_hermes_root()` | **用户家目录下的 Hermes 根** | `profile list`、看板库、`active_profile` |

运行时档案之间**不互相读配置**。要「像 default」只用创建时 `--clone`。改 default 不会同步到已经建好的档案——这是设计，不是漏做。

两个档案不能同时用同一份 Telegram token：锁在机器级目录，不跟档案走。

定时账本跟档案走（`get_hermes_home()/cron/`）。看板故意锚在根上，好让几个档案领同一块板。

---

## 4. 会话：库一份，索引一份，本子另放

| 放哪 | 记什么 |
|------|--------|
| `state.db`（`SessionDB`） | 会话和消息，带全文搜索 |
| `sessions/sessions.json` | 网关：这个聊天窗口对应哪段对话 |
| `memories/MEMORY.md`、`USER.md` | 给人看的长期本子，**不进** SQLite |

网关窗口钥匙由 `build_session_key()` 拼：默认档案是 `agent:main:…`，其它档案是 `agent:coder:…`。不要手写。

**压缩默认不换会话 id。** 官方和总览里若还写「压缩会拆出子会话」——**落后了**。现在默认 `compression.in_place: true`：旧轮次软归档，id 不动。只有关掉 in-place 才走老路（新 id + `parent_session_id`）。`/branch` 的孩子会显示；委派子代理随父会话一起删。

---

## 5. 测试：一条命令，别直接 pytest

```bash
scripts/run_tests.sh tests/<相关目录>/ -q
```

脚本会清掉密钥、固定 UTC / C.UTF-8，再按**每个测试文件一个新进程**跑。官方英文还写 `-n auto` xdist——**落后了**，现在不是 xdist。

直接 `pytest` 容易「我这过了、CI 挂」：本机 API key、时区、模块级脏状态都会漏过去。

- 测试不准写真实 `~/.hermes/`。夹具会把 `HERMES_HOME` 指到临时目录，但**不会**改 `HOME`。
- 测档案必须两处一起改：`Path.home()` **和** `HERMES_HOME`。只改后者，`profile list` 仍去真家里找。
- 不要快照模型名单、配置版本字面量。写「两份数据必须满足什么关系」。

---

## 6. 红线

1. 代码路径用 `get_hermes_home()`，给人看用 `display_hermes_home()`，禁止写死 `~/.hermes`。
2. 非密钥进 yaml，不进新的用户向 `HERMES_*`。
3. 新开关要对齐三条加载器，或接受「这边有、那边没有」。
4. 档案运行时互不继承。跨档案协作走看板，定时走本档案的 cron。
5. 测试只走 `scripts/run_tests.sh`。
