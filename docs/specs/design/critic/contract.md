# SPEC-DES-011 — Critic：Octo 宿主说明与通信协议

> 状态：v1.5（2026-12-24）· 领域 agents/design
>
> 读者：评审 skill 作者（设计同事）**及其 AI**。读完这一份，应能知道 skill 在 Octo 里是怎么被执行的、能用到宿主的哪些能力、哪些能力不存在，以及需要新能力时怎么提。
>
> 不在本文：具体特性的输入输出格式，写在各特性的 spec 里（见 §5）。
>
> 代码：UXAI 仓库（Octo 客户端 + 服务端）。§7 列出与评审相关的代码位置。

---

## 1. 分工

**宿主（Octo）负责 skill 怎么被触发、在什么环境里跑、结果在 Octo 里怎么呈现；skill 负责评什么、怎么评、报告长什么样。**

两边各自迭代，只在本文和各特性 spec 写明的地方对接。宿主没有写明的能力，视为不存在（§6）。

---

## 2. 评审 skill 在 Octo 里是怎么被执行的（2026-12-17 起，SPEC-DES-013）

### 2.1 触发

用户在 Design 结果页点「评估 → DMG预审」后，宿主：

1. **拍快照**：把被评审的 HTML 拷成**同目录**下的副本 `<页面目录>/.critic-<YYYYMMDD-HHmmss>-<原文件名>`。只拷 HTML 本身，页面引用的样式、脚本、图片仍读原文件，相对引用（含 `../`）照常可用。本次评审的输出目录另建为 `<页面目录>/.critic/<页面名>-<YYYYMMDD-HHmmss>/`，每次评审一份新副本、一个新输出目录；
2. **建评审会话**：以当前对话为父，建一个由评审代理 `octo_critic` 执行的子会话。评审与当前对话**并行**，用户评审期间可以继续在对话里改页面；
3. **执行命令** `/DMG预审`：**SKILL.md 全文**由宿主直接注入评审会话（不经任何代理判断），命令参数为：

```
评估下这个页面: <快照页面的绝对路径>, 评估结果保存到目录: <输出目录>/
```

命令名用的是 **skill 文件夹名**：服务端除 SKILL.md 里的 `name` 外，还会用文件夹名注册同一个命令（`packages/opencode/src/command/index.ts`）。内网 skill 的文件夹名是 `DMG预审`，SKILL.md 里的 `name`（`dmg-review-v2`）不用改。**文件夹名请保持 `DMG预审` 不变**，改了按钮就找不到这个 skill。

（2026-12-17 之前：按钮往当前对话发上面那句话，`/DMG预审` 把 SKILL.md 注入路由代理 `octo_make`，再由它派给 `octo_design` 或 `octo_code` 执行，评审期间对话被占用。）

### 2.2 执行代理能看到什么

执行代理即 `octo_critic`。它能看到：

- SKILL.md 全文，以及上面那句话。**页面路径指向快照副本**，不是用户正在编辑的原页面；评审期间原页面可能被用户改动，评审结论对应的是点击时刻的页面；
- `[Artifact Folder]`：**本次评审的报告目录** `<输出目录>/report`。每次评审一个，再评审不会覆盖上一次的报告。它不再是当前对话的产物目录（2026-12-17 v1.4 起）。

看不到当前对话的产物列表（`[Existing artifacts in this session]`）。

看不到当前对话的生成过程，当前对话也看不到评审过程。

**宿主不会给 skill 脚本传任何参数。**脚本的命令行（包括 `--viewports`、`--out-dir`）都是模型照 SKILL.md 自己拼的。SKILL.md 里的示例写了什么参数，模型就可能照着传什么。

### 2.3 执行代理能做什么

| 能力 | 现状 |
|---|---|
| 读文件、搜索 | 可以 |
| 用文件工具写文件（`write` / `edit`） | **只能写 `.critic/` 下的文件**（即本次评审的输出目录及其下的 `report/`），其他位置会被拒绝，以保证评审不改动原页面 |
| 执行命令（`bash` 工具） | 可以。在用户本机执行：Mac 上是 bash/zsh；**Windows 上优先用 PowerShell**（pwsh → powershell → Git Bash → cmd）。脚本经命令行写文件（如快检输出、报告）不受上一行的限制 |
| 运行 Node 脚本 | 取决于用户机器上有没有 Node。Octo 不保证提供 |
| 派子代理（`task`） | 只能派深评子代理 `critic_batch`，其他不能（SPEC-DES-012）。子代理**看不到 SKILL.md**，只拿到执行代理在任务里交给它的内容（如批次文件路径） |
| 向用户提问（`question`） | **不可用**。评审与对话并行，没有人在等着回答；需要确认的地方请给出默认做法 |
| 连续 3 次完全相同的工具调用 | **会被拒绝**（`doom_loop` 关闭）。被拒后换一种做法，不要原样重试 |

### 2.4 一次评审就是一轮回复

- 模型在评审会话的一轮回复里执行完 skill，回复结束，评审就结束了。**回复结束后，模型不会再被唤起。**
- 让模型在回复里挂着等（例如起一个本机服务等按钮点击），评审卡片会一直显示「评审中」，「DMG预审」也一直不可点。不要这样设计。
- 回复中途就交付的初版报告（SKILL 第 0 步），评审进行中**只显示为「生成中」的占位卡片，点不开**；这一轮结束后才能打开，打开的是同一路径上的最终内容。只有这一轮**正常结束**，卡片才会显示「完成」。中途退出应用等情况，卡片显示「未完成（评审已中断）」。
- 回复过程中写出的中间文件，用户在回复结束前看不到；在回复里声明成产物也要等回复结束才能打开。
- 回复的**最后一句**会显示在评审卡片上（如「严重问题 2 条、一般问题 9 条」），请让它是一句对结果的概括。

### 2.5 结果怎么呈现给用户

- 报告文件写进 `[Artifact Folder]`（本次评审的报告目录），在回复里用一行声明：

  ```
  <artifact type="text/link"><报告文件路径></artifact>
  ```

  对话里会出现一张卡片，点开后在结果区以 tab 显示。报告在点目录 `.critic/` 下，**不出现在「文件管理」里**，评审卡片里的报告卡片是唯一入口；这个 tab 上不提供「DMG预审」。
- 不要在回复里输出报告的完整 HTML（`<artifact type="text/html">…全文…</artifact>`）。界面上它也显示为卡片，但模型要把整份 HTML 逐字输出一遍，回复会明显变慢。
- HTML 在结果区的 iframe 里渲染，页面脚本可以正常运行。iframe 与宿主之间只能用 `postMessage` 通信，可用的消息见 §4。

---

## 3. 宿主能力一览

| 能力 | 状态 | 说明 |
|---|---|---|
| 执行 skill、读写文件、执行命令 | 已有 | §2 |
| 产物卡片展示 HTML 报告 | 已有 | §2.5 |
| 深评派子代理并行 | 已有 | SPEC-DES-012；SKILL.md 第 3 步「支持子代理时 4 批同时发出」即会生效。前提：skill 为 `fix1209g` 及以后（生成 `deep-batches/`），且快检摘要不再把深评指向整包（见该 spec §2） |
| 评审由 `octo_critic` 直接执行，不经路由；与对话并行；评审对象为快照 | 已有 | SPEC-DES-013；skill 不用改（§2） |
| 报告里勾选问题，在修改稿上修改，用户选择是否采用 | 已实现，内网已走通 | SPEC-DES-014（Agent 侧）、SPEC-DES-015（报告侧）；消息格式见 §4 |

---

## 4. 报告页面与宿主的消息

报告页面通过 `window.parent.postMessage` 与宿主通信，宿主的回执发回同一个 iframe。**只有本节列出的消息宿主会处理**，其他消息会被忽略。宿主只处理当前预览 iframe 发来的消息。

| 消息 | 方向 | 用途 |
|---|---|---|
| `od:critic-hello` | 报告 → 宿主 | 报告加载后询问宿主：你是不是 Octo、这份报告支持哪些功能 |
| `od:critic-hello-ack` | 宿主 → 报告 | 回复支持的功能；收不到就说明不在 Octo 里或宿主版本较旧，报告保持原样 |
| `od:critic-fix` | 报告 → 宿主 | 请求修改选中的问题（SPEC-DES-014 / 015） |
| `od:critic-fix-ack` | 宿主 → 报告 | 修改请求的回执，一次请求可能回两次 |
| `od:critic-fix-focus` | 报告 → 宿主 | **v4**：定位到左侧的修改卡片 |
| `od:critic-re-review` | 报告 → 宿主 | **v4**：对原页面重新评审 |

格式（v1）：

```js
// 报告 → 宿主
{ type: "od:critic-hello", version: 1, multiPage: false }

// 宿主 → 报告：可能晚到，也可能多次，以最后一次为准。
// features 不含 "fix" 表示现在不能修改，message 是给用户看的原因（可能没有）
{ type: "od:critic-hello-ack", version: 1, features: ["fix"], message?: "评审完成后可以在这里选择问题修改" }

// 报告 → 宿主
{
  type: "od:critic-fix", version: 1,
  requestId: "<报告生成的随机串>",
  items: [ { id: "<问题 id>", no: 3, severity: "P1", group: "direct", title: "<问题标题>" } ],
  instructions: "<用「复制全部」的拼装函数、只拼选中条目得到的修改指令全文>"
}

// 宿主 → 报告：先回 received（等用户在 Octo 里确认），再回 started / cancelled / rejected；也可能直接 rejected
{
  type: "od:critic-fix-ack", version: 1, requestId: "<原样带回>",
  status: "received" | "started" | "cancelled" | "rejected",
  reason?: "busy" | "no-source" | "unsupported" | "failed",
  message?: "给用户看的一句话，报告有就直接显示"
}
```

v4 新增（SPEC-DES-014 §10，2026-12-29 定稿）。Octo 侧已合入（2026-12-29）；skill 侧 `lock` 和两条新消息自 1.2.4 起支持，`choices` 自 1.3.0 起支持：

```js
// od:critic-hello-ack 加 lock。有 lock 时 features 不含 "fix"；没有 lock 时按原规则
{ type: "od:critic-hello-ack", version: 1, features: [], lock?: "modifying" | "pending" | "stale", message?: "…" }
// od:critic-fix-ack 因为同样的原因拒绝时也带 lock

// od:critic-fix 的 items 加 choices：这一条有几种做法可选时才带，每个问题至少 2 个选项，第一个是默认做法
items: [ { id, no, severity, group, title, choices?: [ { question: "<要选什么>", options: ["<做法一>", "<做法二>"] } ] } ]

// 报告 → 宿主：提示条上的按钮，没有回执
{ type: "od:critic-fix-focus", version: 1, lock: "modifying" | "pending" }
{ type: "od:critic-re-review", version: 1 }
```

| `lock` | 含义 | 什么时候解除 |
|---|---|---|
| `modifying` | 这个页面正在修改 | 修改完成变为 `pending`；失败、停止、没有改动时解除 |
| `pending` | 修改完成，等用户决定是否采用 | 保留修改前：解除；采用：变为 `stale` |
| `stale` | 已采用修改，这份报告对应的是旧页面 | 不解除，重新评审得到新报告 |

- **能不能修改由宿主判断**，报告只按回复显示或隐藏，不自己判断。
- 消息里不带页面路径：宿主按报告文件的位置自己找原页面。因此报告必须用 `text/link` 声明（§2.5）。
- `od:critic-fix` 发出后 3 秒内一条回执都没有，说明没连上宿主，报告提示用户改用复制。
- 两边都把消息里的文字按纯文本显示。
- 以后新增字段只做加法，`version` 不变，不认识的字段忽略；删字段或改含义时 `version` 加 1。

---

## 5. 特性 spec

每个特性一份 spec，写明对用户的变化、两边各自要做什么、具体的格式和验证方法。

| 编号 | 特性 | Agent 侧 | skill 侧 |
|---|---|---|---|
| [SPEC-DES-012](deep-review-subagent.md) | 深评按批次派子代理 | 新增子代理、放开派发 | 不改逻辑；需 `fix1209g` 及以后，`report.md` 一处措辞待修 |
| [SPEC-DES-013](critic-agent.md) | 按钮直接触发 `octo_critic`，与对话并行 | 新增 agent、页面快照、前端接线与评审卡片 | 无 |
| [SPEC-DES-014](report-fix.md) / [SPEC-DES-015](report-fix-skill.md) | 报告里勾选问题，在修改稿上修改 | 消息处理、确认框、修改稿、独立修改会话、修改卡片、采用 / 放弃 | 打招呼、勾选、发送选中项的修改指令、处理回执 |

---

## 6. 需要宿主新能力时

- **本文和特性 spec 没写的能力，视为不存在。**不要在 skill 或报告里猜宿主的接口、函数名或消息格式。
- 需要时（例如「想知道 AI 这一轮是否结束」「想让报告直接触发某个操作」），把**想让用户得到什么**和**现在卡在哪**告诉宿主开发，由宿主评估后新起一份特性 spec，写进 §3 和 §4。
- 本文的改动由宿主开发维护，变更时在 §8 记录。

---

## 7. 代码位置（UXAI 仓库）

| 内容 | 位置 |
|---|---|
| 「评估」下拉 | `packages/app/octoapp/pages/make/components/result-viewer/action-bar.tsx`（`AssessmentDropdown`） |
| 快照、命令参数、报告目录前缀、评审卡片状态判定 | `packages/app/octoapp/pages/make/utils/critic-review.ts` |
| 发起评审（快照 → 建会话 → 执行命令） | `packages/app/octoapp/pages/make/utils/critic-launch.ts` |
| 接线、恢复评审会话 | `packages/app/octoapp/pages/make/index.tsx`（`criticLauncher`、`restoreCriticSessionsFor`） |
| 评审卡片 | `packages/app/octoapp/pages/make/components/critic-review-card.tsx` |
| skill 作为命令注入 SKILL.md | `packages/opencode/src/command/index.ts`、`packages/opencode/src/session/prompt.ts` |
| skill 的加载与命名 | `packages/opencode/src/skill/index.ts` |
| 各代理的定义与权限 | `packages/opencode/src/agent/agent.ts` |
| 评审代理、深评子代理的提示词 | `packages/opencode/src/agent/prompt/octo_critic.txt`、`critic_batch.txt` |
| 产物卡片解析 | `packages/app/octoapp/pages/make/utils/artifact-cards.ts` |
| HTML 预览与 iframe 消息 | `packages/app/octoapp/pages/make/components/result-viewer/html-renderer.tsx` |
| Windows 上的 shell 选择 | `packages/opencode/src/shell/shell.ts` |

---

## 8. 变更记录

| 日期 | 变更 |
|---|---|
| 2026-12-09 | 草案 v0：分工边界 + 四文件接口契约 |
| 2026-12-10 | v1：改为「宿主说明与通信协议」。删去四文件契约（skill 现状一项都没有，不作为前置要求）；具体格式下放到各特性 spec |
| 2026-12-11 | v1.1：按内网实测更新——路由会派给 `octo_design` 或 `octo_code`（§2.1）；执行代理可派 `critic_batch`，子代理看不到 SKILL.md（§2.3）；SPEC-DES-012 的 skill 侧前提（§3、§5） |
| 2026-12-15 | v1.2：更正 §2.1——命令名也可以是 skill 文件夹名（服务端注册了别名），`name` 与按钮名不一致不影响触发；文件夹名需保持 `DMG预审` |
| 2026-12-17 | v1.4：按 SPEC-DES-013 v1.5 修正——`[Artifact Folder]` 改为本次评审的报告目录 `<快照文件夹>/report`，不再给当前对话的产物目录与产物列表（§2.2、§2.5）；`doom_loop` 关闭（§2.3）；只有正常结束才显示「完成」（§2.4）；§7 发起编排移到 `critic-launch.ts` |
| 2026-12-17 | v1.3：按 SPEC-DES-013 实现重写 §2——评审由 `octo_critic` 在独立子会话执行、与对话并行；页面先拍快照到 `.critic/<页面名>-<时间>/`，命令参数指向快照；文件工具只能写 `.critic/`；`question` 不可用；回复最后一句显示在评审卡片上。§3、§5、§7 同步 |
| 2026-12-22 | §3、§4、§5 按 SPEC-DES-014 v2 / SPEC-DES-015 更新：「放进输入框」作废，改为报告勾选问题、在修改稿上修改；§4 登记 `od:critic-hello` / `od:critic-fix` 两组消息的 v1 格式 |
| 2026-12-24 | v1.5：按 SPEC-DES-013 v1.7 更新快照位置（与原页面同目录，只拷 HTML）与输出目录（§2.1–§2.3）；更正 §2.4——评审进行中，已声明的报告只显示占位卡片、点不开；结论示例改为只写问题条数；§3 的 012、013 状态改为已有 |
| 2026-12-24 | §4 按 SPEC-DES-014 v3 / SPEC-DES-015 v2 更新：`od:critic-hello` 加 `multiPage`；两种回执加 `message`；`reason` 加 `failed`；`od:critic-hello-ack` 可晚到、可多次 |
| 2026-12-29 | §4 按 SPEC-DES-014 v4 / SPEC-DES-015 v3 增加：`od:critic-hello-ack` 的 `lock`、`items[].choices`、`od:critic-fix-focus`、`od:critic-re-review`；都是加法，`version` 不变 |
