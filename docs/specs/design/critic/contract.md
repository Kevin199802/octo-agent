# SPEC-DES-011 — Critic：Octo 宿主说明与通信协议

> 状态：v1（2026-12-10）· 领域 agents/design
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

## 2. 评审 skill 在 Octo 里是怎么被执行的（2026-12-10 现状）

### 2.1 触发

用户在 Design 结果页点「评估 → DMG预审」，前端往当前对话发送：

```
@DMG预审 评估下这个页面: <页面绝对路径>, 评估结果保存到目录: <页面所在目录>/
```

随后：

1. `@DMG预审` 转为 `/DMG预审` 命令，**SKILL.md 全文**作为这条消息的内容发给路由代理 `octo_make`；
2. 路由代理按自己的提示词判断后，用子会话派给 `octo_design`（生成单页产物的代理）或 `octo_code`（多文件工程的代理），并要求它「先调用 skill 工具加载」该 skill。路由的分类规则里没有「评审」这一类，派给哪一个并不固定，内网两种都出现过；
3. 被派到的代理（下称「执行代理」）加载 skill，按 SKILL.md 执行。

`DMG预审` 这个命令名要和 SKILL.md frontmatter 的 `name` 一致才会生效。

计划中的改动：评审改由专门的 `octo_critic` 直接执行，不再经过路由（SPEC-DES-013）。

### 2.2 执行代理能看到什么

- SKILL.md 全文，以及上面那句话（含页面路径）；
- `[Artifact Folder]`：本会话的产物目录，写进这里的文件可以作为产物卡片展示；
- `[Existing artifacts in this session]`：本会话已登记的产物列表。

**宿主不会给 skill 脚本传任何参数。**脚本的命令行（包括 `--viewports`、`--out-dir`）都是模型照 SKILL.md 自己拼的。SKILL.md 里的示例写了什么参数，模型就可能照着传什么。

### 2.3 执行代理能做什么

| 能力 | 现状 |
|---|---|
| 读写文件、搜索 | 可以 |
| 执行命令（`bash` 工具） | 可以。在用户本机执行：Mac 上是 bash/zsh；**Windows 上优先用 PowerShell**（pwsh → powershell → Git Bash → cmd） |
| 运行 Node 脚本 | 取决于用户机器上有没有 Node。Octo 不保证提供 |
| 派子代理（`task`） | 只能派深评子代理 `critic_batch`，其他不能（SPEC-DES-012，内网验证中）。子代理**看不到 SKILL.md**，只拿到执行代理在任务里交给它的内容（如批次文件路径） |
| 向用户提问（`question`） | 仅当 skill 明确要求用户确认时使用 |

### 2.4 一次评审就是一轮回复

- 模型在一轮回复里执行完 skill，回复结束，评审就结束了。**回复结束后，模型不会再被唤起**，除非用户发新消息。
- 让模型在回复里挂着等（例如起一个本机服务等按钮点击），这一轮会一直显示为进行中，用户在这个对话里做不了别的事。不要这样设计。
- 回复过程中写出的中间文件，用户在回复结束前看不到，除非在回复里声明成产物。

### 2.5 结果怎么呈现给用户

- 报告文件写进 `[Artifact Folder]`，在回复里用一行声明：

  ```
  <artifact type="text/link"><报告文件路径></artifact>
  ```

  对话里会出现一张卡片，点开后在结果区以 tab 显示。
- 不要在回复里输出报告的完整 HTML（`<artifact type="text/html">…全文…</artifact>`）。界面上它也显示为卡片，但模型要把整份 HTML 逐字输出一遍，回复会明显变慢。
- HTML 在结果区的 iframe 里渲染，页面脚本可以正常运行。iframe 与宿主之间只能用 `postMessage` 通信，可用的消息见 §4。

---

## 3. 宿主能力一览

| 能力 | 状态 | 说明 |
|---|---|---|
| 执行 skill、读写文件、执行命令 | 已有 | §2 |
| 产物卡片展示 HTML 报告 | 已有 | §2.5 |
| 深评派子代理并行 | 内网验证中 | SPEC-DES-012；SKILL.md 第 3 步「支持子代理时 4 批同时发出」即会生效。前提：skill 为 `fix1209g` 及以后（生成 `deep-batches/`），且快检摘要不再把深评指向整包（见该 spec §2） |
| 评审由 `octo_critic` 直接执行，不经路由 | 计划中 | SPEC-DES-013；skill 不用改 |
| 报告把修改指令放进对话输入框 | 计划中 | SPEC-DES-014；skill 需配合改报告按钮 |

---

## 4. 报告页面与宿主的消息

报告页面通过 `window.parent.postMessage` 与宿主通信。**只有本节列出的消息宿主会处理**，其他消息会被忽略。

| 消息 | 方向 | 用途 | 定义 |
|---|---|---|---|
| `od:critic-compose` | 报告 → 宿主 | 把一段文字放进对话输入框（不自动发送） | SPEC-DES-014 §3 |
| `od:critic-compose-ack` | 宿主 → 报告 | 回执：是否已放入 | SPEC-DES-014 §3 |

报告在约 1 秒内没收到回执，就说明不在 Octo 里或宿主版本较旧，应退回到原有做法（如复制到剪贴板）。

---

## 5. 特性 spec

每个特性一份 spec，写明对用户的变化、两边各自要做什么、具体的格式和验证方法。

| 编号 | 特性 | Agent 侧 | skill 侧 |
|---|---|---|---|
| [SPEC-DES-012](deep-review-subagent.md) | 深评按批次派子代理 | 新增子代理、放开派发 | 不改逻辑；需 `fix1209g` 及以后，`report.md` 一处措辞待修 |
| [SPEC-DES-013](critic-agent.md) | 按钮直接触发 `octo_critic` | 新增 agent、前端接线、技能名改读配置 | 无 |
| [SPEC-DES-014](report-to-composer.md) | 报告「一键修改」放进输入框 | 接收消息、回执 | 报告按钮改发这条消息 |

---

## 6. 需要宿主新能力时

- **本文和特性 spec 没写的能力，视为不存在。**不要在 skill 或报告里猜宿主的接口、函数名或消息格式。
- 需要时（例如「想知道 AI 这一轮是否结束」「想让报告直接触发某个操作」），把**想让用户得到什么**和**现在卡在哪**告诉宿主开发，由宿主评估后新起一份特性 spec，写进 §3 和 §4。
- 本文的改动由宿主开发维护，变更时在 §8 记录。

---

## 7. 代码位置（UXAI 仓库）

| 内容 | 位置 |
|---|---|
| 「评估」下拉与发送那句话 | `packages/app/octoapp/pages/make/components/result-viewer/action-bar.tsx`（`AssessmentDropdown`） |
| `@技能` 转 `/命令`、发送消息 | `packages/app/octoapp/pages/make/index.tsx`（`sendMessage`） |
| skill 作为命令注入 SKILL.md | `packages/opencode/src/command/index.ts`、`packages/opencode/src/session/prompt.ts` |
| skill 的加载与命名 | `packages/opencode/src/skill/index.ts` |
| 各代理的定义与权限 | `packages/opencode/src/agent/agent.ts` |
| 路由代理、生成代理的提示词 | `packages/opencode/src/agent/prompt/octo_make.txt`、`octo_design.txt` |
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
