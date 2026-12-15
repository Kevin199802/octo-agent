# SPEC-DES-012 — DMG 深评按批次派子代理

> 状态：v1.8 已合入（2026-12-15，UXAI PR [#1248](https://github.com/MyHeavenDyf/UXAI/pull/1248)，合入提交 `21a9f781a`，内网版本 1.20.1 暂定）· 规模 [S] · 领域 agents/design
>
> 分工：**Agent 侧全部**；skill 侧不改逻辑，但需 `fix1209g` 及以后的版本（生成批次文件），另有一处措辞待修（§2）
>
> 上游已实现：✓ `task` 子代理、同一条回复里多个工具调用并发执行（`session/llm.ts` 工具调用 `concurrency: "unbounded"`）；本 spec 只新增一个子代理并放开派发
>
> 依据：DMG skill `rubyjing0829-gif/Octo-critic` @ `d0d8f98`（`VERSION: fix1209g`）；宿主说明见 [SPEC-DES-011](contract.md)

---

## 1. 对用户的变化

- **深评更快**：4 批深评同时进行，不再一批接一批。多页评审（每页 4 批）时提速最明显。
- **深评更稳**：每批在独立的上下文里只看自己的检查点和截图，不会因为前几批内容堆积而漏检；某一批出错不影响其他批。

## 2. 现状

- SKILL.md 第 3 步原文：「支持子代理/并行工具调用时，4 批同时发出，每个只给本批文件和截图；不支持时逐批做」。
- 在 Octo 里执行 skill 的是 `octo_design`，它的权限是 `task: "deny"`（`packages/opencode/src/agent/agent.ts`），所以只能走「逐批做」：4 批在同一个上下文里依次完成。
- 批次文件是自包含的：`scripts/dmg-quickcheck.mjs`（约 331 行起）生成的 `deep-batches/batch-N.md` 里有截图清单、快检已确认的问题、本批各类检查点、页面元素摘要、输出格式和规则。子代理不需要看 SKILL.md。
- **skill 侧前提（2026-12-11 内网验证时发现）**：
  - 内网最初部署的是生成批次文件之前的旧版，快检输出里没有 `deep-batches/`，模型只能自己读整包、甚至自己手写批次文件。必须用 `fix1209g` 及以后的版本。
  - 新版快检生成的摘要 `report.md`（`dmg-quickcheck.mjs` 第 267 行）仍写着「要看 `deep-review-pack.md` 做深评」，`references/rules.md` 第 54 行同样如此。模型跑完快检会先读 `report.md`，于是照这句读整包、跳过分批。已请设计同事改为指向 `deep-batches/batch-1..4.md`，并在 `deep-review-pack.md` 开头注明旧格式仅为兼容保留。

## 3. 做法

### 3.0 分批并发是怎么回事

快检脚本跑完后，会把深评要做的事**预先切成 4 份互不依赖的「作业」**，即 4 个批次文件 `deep-batches/batch-1..4.md`。每份只带本批需要的东西：本批负责的问题类别和检查点、快检已报过的相关问题（避免重复报）、相关截图清单、筛过的页面元素摘要（选择器、界面文字、位置和尺寸），以及输出格式。

| 批次 | 看什么 | 结果文件 |
|---|---|---|
| 1 交互与状态 | 操作流程、状态区分、缺失的必要操作、需要澄清的需求点 | `deep/deep-1.json` |
| 2 布局与层级 | 信息分区、主次层级、信息密度、规范一致性 | `deep/deep-2.json` |
| 3 图形与颜色 | 图标、配色语义、图表、风格质感 | `deep/deep-3.json` |
| 4 文案与数据 | 术语用词、中英文混用、数据前后一致 | `deep/deep-4.json` |

```
改动前（一个代理依次做 4 份作业）：
octo_design ── 第1批 ── 第2批 ── 第3批 ── 第4批 ──→ 合并出报告
               上下文越堆越多，后面几批容易漏检

改动后（分给 4 个子代理同时做）：
              ┌─ critic_batch 1（交互与状态）→ deep-1.json ┐
octo_design ──┼─ critic_batch 2（布局与层级）→ deep-2.json ┼──→ 合并出报告
（同一条回复  ├─ critic_batch 3（图形与颜色）→ deep-3.json ┤
 一次派出）   └─ critic_batch 4（文案与数据）→ deep-4.json ┘
```

- **同时**：执行 skill 的代理在同一条回复里发出 4 个 `task` 调用，宿主并发执行。深评耗时从「4 批相加」变成「最慢那一批」。
- **独立**：每个 `critic_batch` 从空白上下文开始，只看自己那份批次文件和截图，写一个结果文件，回一句话。批与批之间互相看不到，一批出错也不影响其他批。
- **合并**：4 个都返回后，执行 skill 的代理再跑一次 skill 的报告脚本（`dmg-report.mjs`），把快检结果和 4 个 `deep-N.json` 合成最终报告。缺批时报告写「深评已回 x/4 批」。

每个 `deep-N.json` 是一个问题列表，每条对应报告里的一张问题卡片：类别、严重度（P0–P2）、标题、位置（`selector` 和 / 或界面文字）、证据、修改建议，以及可选的专家和会议引用。报告脚本按 `selector` / 界面文字在真实页面上找到元素并画框。

### 3.1 新增子代理 `critic_batch`

在 `agent.ts` 注册，写法参照 `insight_reader`（`mode: "subagent"`、`native: false`）。

- **description**（模型据此决定派给谁）：执行 DMG 评审的一批深评——读给定的批次文件和其中列出的截图，按文件里的规则审查，把结果 JSON 写到文件指定的位置。任务里须给出批次文件的绝对路径。
- **提示词**（新文件 `agent/prompt/critic_batch.txt`）只写流程，不写评审知识：
  1. 读任务里给出的批次文件。文件里的相对路径（截图、结果文件）以**批次文件所在目录的上一级**为基准解析。
  2. 用 `read` 逐张查看文件列出的截图。
  3. 严格按文件里的检查点、规则和输出格式完成审查。
  4. 只写文件指定的那一个结果文件（`deep/deep-N.json`），没有问题写 `[]`。
  5. 最后回复一句：第几批、写了几条，或者失败原因。
- **权限**（黑名单，写法同 `insight_reader`：只关不该用的，其余沿用 defaults）：
  - `edit`（`write` / `edit` / `apply_patch` 共用这个权限键）：`{"*": "deny", "**/deep/deep-*.json": "allow", "deep/deep-*.json": "allow"}`。已核实：`write` / `edit` 申请权限时用的是**相对 worktree 的路径**（`path.relative(worktree, 文件)`），页面不在 worktree 内或目录不是 git 仓库时是一长串相对路径；`Wildcard` 的 `*` 会跨 `/` 匹配，Windows 的反斜杠会先归一成 `/`，所以第一条能覆盖这些情况。第二条兜底「快检输出目录正好是 worktree 根」时的 `deep/deep-N.json`；
  - 关掉：`bash`、`task`、`skill`、`question`、`todowrite`、`webfetch`、`websearch`、`lsp`、生图工具（生图工具对所有代理默认可见，各代理都显式关掉）。批次文件里写的「不够再跑 `retrieve.mjs`」是可选步骤，判例已在文件内，不跑不影响结果；
  - **为什么不用白名单**（先 `"*": "deny"` 再逐项放行）：发给模型前，宿主会按代理权限过滤**全部**工具名（`session/llm.ts` 的 `resolveTools`），白名单会把基础设施工具一起关掉，包括：工具按需加载（`OCTO_TOOL_SEARCH`，内网开启）下调用 `read` / `write` 必经的 `search_tools` / `execute_tool`、模型调错工具时兜底纠错的 `invalid`、以及 `external_directory`。实现初版用的就是白名单，经代码核实，内网开着按需加载时子代理会一个工具都用不了（内网验证时从截图里的 `select:` 调用发现）；
- defaults 的 `task` 里加 `critic_batch: "deny"`，让它不出现在 `general` 等其他代理的派发候选里（同 `insight_reader`、`plan`）。
- `hidden: true`：不出现在用户可选的代理列表里（不影响派发候选，同 `octo_design`）。

### 3.2 放开 `octo_design` / `octo_code` 派发

- 两者的 `permission.task` 都由 `"deny"` 改为 `{"*": "deny", "critic_batch": "allow"}`（只放行这一个，写法同 `octo_make` 的候选收敛，`allow` 必须写在 `"*": "deny"` 之后）。
- `octo_design.txt`、`octo_code.txt` 各加一句：「skill 要求把工作分批交给子代理时，用 task 派 critic_batch，每批一个，并在同一条回复里一次发出。」同一条回复里的多个 `task` 会并发执行。
- 为什么两个都放开：路由（`octo_make`）的分类规则里没有「评审已有产物」这一类，派 DMG 评审时在 `octo_design` 和 `octo_code` 之间并不确定，内网实测两种都出现过。只放开一个的话，路由选中另一个时深评仍逐批做。

后续 [SPEC-DES-013](critic-agent.md) 落地后，DMG 改由 `octo_critic` 执行、不再经过路由，这条派发权限随之移过去，`octo_design` 与 `octo_code` 都恢复为 `"deny"`。

### 3.3 前端

不改。内网验证结论（2026-12-15）：`critic_batch` 是 `octo_design` / `octo_code` 子会话下面的孙会话，不在 make 页的子会话白名单里（`index.tsx` 的 `ensureChildSession` 与 `VISIBLE_CHILD_AGENTS`），前端不会同步它的内容，与 `plan` 派出的调研子代理（`explore`）处理方式相同。效果是：

- 执行评审的那一轮里出现 4 张深评子任务卡片，显示标题和状态（完成 / 错误）；
- **卡片点不开**，看不到每批的工具调用过程。

要支持逐批查看，需要前端在点开孙会话卡片时按需加载其内容。本 spec 不做；[SPEC-DES-013](critic-agent.md) 同样要改这份白名单，可以一并考虑。

### 3.4 并发

不预设限流。insight 的串行闸（`octo-task-serialize.ts`）只作用于 insight 会话，不影响这里。内网实测撞到网关限流时，再把 `critic_batch` 纳入同一套「排队而非拒绝」的机制。

## 4. 不做

- 不改 skill 的逻辑（skill 侧只需满足 §2 的版本前提和一处措辞修正）。
- 不由宿主读取批次清单来派发。现在先由模型按 SKILL.md 派；模型漏派时，报告会写明「深评已回 x/4 批」，问题是看得见的。

## 5. 验证

### 5.1 自动化（已通过）

UXAI `packages/opencode/test/agent/agent.test.ts` 新增 2 个用例：

- `octo_design` 的派发候选只有 `critic_batch`，且 `task` 工具本身可见（`allow` 排在 `"*": "deny"` 之后）；`octo_make` / `general` / `octo_insight` 都不能派 `critic_batch`。
- `critic_batch` 能用 `read` / `glob` / `grep`；`bash` / `task` / `skill` / `question` / 生图工具等不可用；`search_tools` / `execute_tool` / `invalid` 不被连带关掉（回归锁）；能写 `…/deep/deep-N.json`（含 worktree 外的长相对路径、Windows 反斜杠），不能写 `findings.json`、批次文件、`cross-deep.json`、页面 HTML。

### 5.2 手动验证在哪做、要什么模型

由测试同学在内网手动执行。

**验证本 PR 不要求能看图的模型。** 本改动验证的是派发、并发和写文件权限，用不能看图的模型照样能验证。区别只在深评质量：模型看不了截图时，子代理读截图那一步会提示「this model does not support image input」，然后只按批次文件里的文字摘要审查，照样写出 `deep-N.json`。改动前由 `octo_design` 逐批做时也是这样，所以这不是本改动带来的问题。深评质量依赖看图，是 skill 自身的前提。

外网目前没有跑端到端：本机能看图的 Gemini 会被宿主拒掉，原因是宿主往每个模型请求体里加了 `isExternal` 字段（`provider/provider.ts` 的 `modelRequestBody`），Google API 不认；不能看图的 DeepSeek 可以验证派发和权限，但计时没有参考价值。

### 5.3 操作步骤

只看行为对不对。**不用盯着过程**：发起评审后可以去做别的事，等这一轮回复结束，再按下面的步骤检查卡片和文件。

**准备**

- 装了本改动的 Octo。
- DMG skill **`fix1209g` 或更新**。旧版本的快检不生成 `deep-batches` 文件夹，本功能不会生效，深评照旧逐批做；这时不出现深评子任务卡片，不算本改动的问题。查看版本（PowerShell）：`Get-Content "$env:USERPROFILE\.config\octo\skill\DMG预审\VERSION"`。
- 模型任选，能看图更好，但不是必须。
- **每次评审都把页面复制到一个新的空文件夹里再评**。同一个文件夹评过多次，新旧结果会混在一起，分不清哪些文件是这一次生成的。

**评审结果在哪里**

快检输出目录就是 HTML 所在文件夹下、含有 `deep-batches` 的那个子文件夹（名字由模型决定，常见的有 `dmg-review`、`dmg-out`）。里面和深评有关的有三样：

| 位置 | 是什么 |
|---|---|
| `deep-batches\batch-1.md` … `batch-4.md` | 快检生成的 4 份深评批次文件，每批一份 |
| `deep\deep-1.json` … `deep-4.json` | 4 个子代理各自写出的结果，**每批一个**。本改动主要看它们 |
| `deep.json`（与 `deep` 文件夹同级） | 报告脚本把 4 批合并后的汇总，所以里面混有各批的问题类别。它存在说明合并成功了，但它不是某一批的结果 |

一条命令列出所有深评结果和修改时间（PowerShell，`<HTML 所在文件夹>` 填被评审 HTML 的完整路径去掉文件名）：

```powershell
Get-ChildItem "<HTML 所在文件夹>" -Recurse -Filter "deep*.json" | Sort-Object LastWriteTime | Format-Table FullName, LastWriteTime, Length -AutoSize
```

不想用命令也可以：在资源管理器里打开 `deep` 文件夹，切到「详细信息」视图看修改日期。

**步骤**（都在回复结束后做）

| # | 操作 | 预期 |
|---|---|---|
| V1 | 点开路由派出的那张子任务卡片（`octo_design` 或 `octo_code`，两种都可能），翻到深评部分 | 里面有 **4 张**深评子任务卡片（标题由模型起，如「Deep review batch 1」…「4」），一张接一张排在一起，状态都是完成 |
| V2 | 用上面的命令（或资源管理器）查看 `deep` 文件夹，再打开最终报告 | `deep-1.json` 到 `deep-4.json` 都在（没问题的批次内容是 `[]`），同级有合并后的 `deep.json`；4 个 `deep-N.json` 的修改时间彼此接近（各批工作量不同，同时跑也会有先有后，相差几十秒到一两分钟都正常）。判断依据是：逐批做时，相邻两个文件之间隔着一整批的耗时（通常是几分钟），4 个不可能挤在同一两分钟内；报告结论区**没有**「深评已回 x/4 批」 |
| V3 | 评审过程中留意有没有弹窗；结束后查看 `deep` 文件夹 | 整个评审过程中**没有**弹出过权限确认框；`deep` 文件夹里只有 `deep-1.json` 到 `deep-4.json`，没有别的文件。深评卡片点不开、看不到工具调用（见 §3.3），子代理「只能写本批结果文件」由权限规则保证，已由单测锁住（§5.1） |
| V4 | 看主对话（最外层）的消息流 | 没有展开 4 段子会话的完整内容，深评子任务只以卡片形式出现在 `octo_design` / `octo_code` 那一轮里 |
| V5 | 新开一个对话，正常提一个生成需求（如「做一个出库审批列表页」） | 正常生成页面，**不出现**深评子任务卡片 |
| V6（可选） | 2 个页面一起评审（多页评审） | 所有页面的批次都派出了（2 页 = 8 张卡片），每页的 `deep` 文件夹里都有 4 个结果 |

V2 的修改时间只能说明「大概率是同时跑的」。要准确知道快了多少，用 5.4 和改动前的版本对比。

跑 V1–V3 时顺带记录：

- **N1**：用的模型能不能看图（V3 里读图片那步是否报错）；
- **N2**：有没有卡片报限流 / 429 / 请求过多之类的错误，报告有没有缺批。

### 5.4 精确耗时评估

量化「深评快了多少」。需要两个版本各跑一次，再用下面的命令读文件时间。

**准备**：

- 两个 Octo 版本：A = 改动前（当前内网发布版），B = 含本改动的版本；
- 同一个模型；
- 同一个 HTML 页面复制两份，分别放进两个**新的空文件夹**，A、B 各用一份，避免和其他结果混在一起；
- A、B 两次用**同一份** DMG skill（`fix1209g` 或更新）。A 版本里深评照旧逐批做，同样会写出 `deep\deep-1..4.json`，所以能用同一个方法计时。如果 A 那次没有写出 `deep-N.json`（模型被快检摘要里那句旧说法引去读整包，见 §2），A 的计时无效，重跑一次。

**计算方法**：

- 深评耗时 = 最后一个 `deep-N.json` 的修改时间 − `deep-batches/plan.json` 的修改时间。
- `plan.json` 在快检结束时写出，`deep-N.json` 在各批做完时写出。这段时间里也包含模型先出快检初版报告的时间，A、B 两次都包含，可以直接比较。

**操作**：A、B 各对自己那份页面点一次「评估 → DMG预审」，等回复结束，然后分别执行下面的命令。命令里的 `<HTML 所在文件夹>` 填被评审 HTML 文件所在的文件夹路径，即它的完整路径去掉文件名（如 `D:\work\demo\page.html` → `D:\work\demo`）。

Windows（PowerShell）：

```powershell
# 1. 找快检输出目录（评审结果在 HTML 所在文件夹下的某个子目录里，由模型决定）
Get-ChildItem -Path "<HTML 所在文件夹>" -Recurse -Directory -Filter deep-batches | ForEach-Object { $_.Parent.FullName }

# 2. 把上一步输出的路径填进 $q
$q = "<快检输出目录>"
$start = (Get-Item "$q\deep-batches\plan.json").LastWriteTime
$files = Get-ChildItem "$q\deep\deep-*.json" | Sort-Object LastWriteTime
$files | Format-Table Name, LastWriteTime, Length
"深评耗时：{0:N0} 秒" -f ($files[-1].LastWriteTime - $start).TotalSeconds
```

Mac（终端）：

```bash
find "<HTML 所在文件夹>" -type d -name deep-batches -exec dirname {} \;
q="<快检输出目录>"
start=$(stat -f %m "$q/deep-batches/plan.json")
ls -lT "$q"/deep/deep-*.json
end=$(stat -f %m "$q"/deep/deep-*.json | sort -n | tail -1)
echo "深评耗时：$((end-start)) 秒"
```

**预期**：B 的深评耗时明显短于 A；A 的 4 个 `deep-N.json` 修改时间一个接一个、间隔明显，B 的彼此接近。多页评审（2 页起）时差距更大。这两个数字即内网观察项 **N3**。

**出问题时请提供**：Octo 版本号、所用模型、出问题那一步的截图、整个快检输出目录的压缩包。

## 6. 变更记录

| 日期 | 变更 |
|---|---|
| 2026-12-10 | 草案 v1 |
| 2026-12-10 | v1.1：已实现（UXAI `feat/critic-batch-subagent`）。§3.1 权限改为白名单写法并写明 pattern 的匹配口径；§5 改为：5.1 自动化；5.2 手动验证在内网做，验证本改动不要求看图模型；5.3 操作步骤（只看行为，不跑命令）；5.4 精确耗时评估（A/B 两版各跑一次，按文件修改时间计算） |
| 2026-12-10 | v1.2：新增 §3.0 说明分批并发的原理和 `deep-N.json` 的内容；§3.2 补 `octo_code`（路由在两者间不确定，两者都放行 `critic_batch`） |
| 2026-12-10 | v1.3：§3.1 权限由白名单改回黑名单（白名单会连带关掉工具按需加载的元工具和 `invalid`，经代码核实内网会导致子代理无工具可用）；§5.3 V3 补充按需加载下的卡片显示 |
| 2026-12-11 | v1.4：「skill 侧零改动」不再成立：§2 补 skill 侧前提（需 `fix1209g` 及以后；`report.md` 一处把深评指向整包的措辞待设计同事修正）。用新版 skill 内网实测已派出 4 个 `critic_batch`，V1–V3 交测试同学验证；版本日志见 [CHANGELOG.md](CHANGELOG.md) |
| 2026-12-11 | v1.5：§5.3 改为回复结束后再检查（不用盯过程），V2 按 `deep-N.json` 修改时间判断是否并发；补「评审结果在哪里」：区分 `deep\deep-N.json`（每批结果）与报告脚本合并出的 `deep.json`（汇总）；准备里加「每次用新的空文件夹」；V1/V4 补 `octo_code` |
| 2026-12-15 | v1.6：内网验证通过（测试同学按 §5.3，4 个 `deep-N.json` 均由子代理写出、修改时间一致）。分支 rebase 到 dev `3eea4b1cb`，PR #1248 转 Ready 待合入 |
| 2026-12-15 | v1.7：PR #1248 合入 dev（`21a9f781a`），内网版本 1.20.1（暂定）。§5.3 V2 补充「修改时间接近」的判断依据 |
| 2026-12-15 | v1.8：§3.3 记内网验证结论：深评卡片只显示标题和状态、点不开看过程（孙会话不在 make 页同步白名单内）；§5.3 V3 改为可在界面上执行的检查（无权限弹窗、`deep` 文件夹只有 4 个结果文件） |
| 2026-12-11 | 头部状态更新为 v1.5 / Draft PR #1248；§3.3、§4 与 v1.2、v1.4 对齐（`octo_code`、skill 侧前提） |
