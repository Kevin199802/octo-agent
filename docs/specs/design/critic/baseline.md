# SPEC-DES-010 — Critic Agent：现状梳理与演进记录

> 状态：现状梳理（2026-12-08）；演进方向**未定案**，第 5 节只列选项与建议 · 领域 agents/design
>
> 上游已实现：✗ —— 「评估」入口、状态机、定位点与结果面板是 Design 模块自建（UXAI `packages/app/octoapp/pages/make/`）；评审 skill 由设计师同事在内网维护，本仓不托管 skill 本体
>
> 依据版本：UXAI `dev@928ceb92e`；skill 为设计师同事提供的离线包 `dmg-skill-v2.4`（2026-12-05）与 `gao-twin-prereview`（合并版，2026-12-03）
>
> 本文用途：给开发和设计同事共用的底稿，先把「宿主现在做了什么、两个 skill 做了什么、两边哪里没接上」讲清楚。
>
> 后续：2026-12-10 起只聚焦 DMG 评审（「规范遵从性评估」由其他同事负责）；DMG skill 已托管到 [rubyjing0829-gif/Octo-critic](https://github.com/rubyjing0829-gif/Octo-critic)，最新版（`fix1209g`）与本文依据的离线包相比，快检改为 24 条，报告内嵌实时页面快照并在页面里画标记，「一键修改」暂停。本文 §4、§5 已由 [SPEC-DES-011](contract.md) 与特性 spec 012–014 承接，本文只保留 12-08 的现状记录。

---

## 0. 名词

| 说法 | 本文含义 |
|---|---|
| Critic | 设计侧对「AI 评审 AI 生成页面」这项能力的统称。代码里叫「评估」（`assessment`），DMG skill 的 description 里也把「Critic 评审」列为触发词 |
| DMG | 设计评审会（与 TMG 对应，评的是 Design）。「DMG 预审」= 上会前由专家或工具先过一遍 |
| 宿主 | Octo 客户端与 opencode 服务端（UXAI 仓），相对 skill 而言 |
| 快检 / 深评 / 任务流 | DMG skill 的三段：脚本确定型检查 / LLM 按类型深度评审 / 按需求自动走操作流程 |
| 分身 | `gao-twin-prereview`：按某位专家（高老师）历史评审原话蒸馏出的方向层预审 |

---

## 1. 一句话现状

**三块东西各自成形，但还没接上。**

- **宿主**（2026-11，haoyu6）：结果页「评估」按钮 → 以 @skill 形式发一句话 → 轮询读 skill 写出的 `annotations.json` → 在页面上打定位点、开结果面板 → 「采纳」把勾选意见回发给模型修改。
- **DMG skill v2.4**：完整的脚本化评审管道（Playwright 渲染 + 27 条快检 + 14 类深评 + 任务流 + 权重），**产出自己的 HTML 报告**，自带截图标框、聚焦、复制修改指令。
- **高老师分身**：方向与价值层的预审，**产出一段 markdown 文本**，明确不碰界面细节。

两个 skill 都**不产出宿主期待的 `annotations.json`**，所以宿主的定位点 / 面板 / 采纳这一整条链路，目前只服务「规范遵从性评估」下的那组 `presetSkills`（这组 skill 本文未拿到，见 §6 Q2）。宿主代码里对此有自知：`assessment-state.ts:316` 的注释写着「不在 = 技能未产出（DMG/中止/回合失败）」。

---

## 2. 宿主侧现状（UXAI）

### 2.1 入口

`components/result-viewer/action-bar.tsx:425` `AssessmentDropdown`。只在 HTML 类型、有文件路径的 tab 上出现，开关是 `utils/subtype-config.ts` 的 `features.assessment`。下拉菜单：

| 一级 | 行为 |
|---|---|
| 规范遵从性评估 | 展开二级，列表来自 `skill_config.json` 的 `presetSkills`。该字段**不由** `desktop/src/main/ipc.ts` 重新生成配置时写入，只能靠内网下发的配置提供 |
| DMG预审 | 技能名**写死**为字符串 `"DMG预审"` |
| 美学评估 | `disabled` 占位 |

切换已选技能时弹 `DialogSwitchAssessment` 确认。

### 2.2 触发链路

```
「评估」→ sendAssessment(skillName)                         action-bar.tsx:513
  发送：@<skillName> 评估下这个页面: <path>, 评估结果保存到目录: <dir>
  → make 页 sendMessage 把 @skill 换成 /skill               make/index.tsx:4324
  → 多斜杠检测：/<name> 命中 sync.data.command 才走命令      make/index.tsx:4405
  → session.command → 服务端 skillCommand 把 SKILL.md 全文当模板注入，
    参数（那句话）附在后面                                    opencode/src/command/index.ts:150
  → 会话 agent = octo_make（路由，禁止自己调 skill）
  → 路由按提示词派发 octo_design 子代理，并写「请先调用 skill 工具加载 <名称>」
  → 子代理加载 skill，执行脚本，写出结果文件
```

要点：

- **Agent 侧没有任何评估专属代码**：`packages/opencode` 里搜不到 assessment / annotations / DMG。评估完全靠「skill 正文 + 前端拼的一句话」驱动。
- **命令名必须和 skill frontmatter 的 `name` 逐字相等**（`opencode/src/skill/index.ts:114`）。不相等时 `/DMG预审` 不会命中命令，退化为一段普通文本发给路由。
- 路由提示词 `agent/prompt/octo_make.txt` 的 A/B/C/D 分类里没有「评审已有产物」这一类。「评估下这个页面」字面上更接近 A（对已有产物的讨论，直接文字回答）；能否派到子代理，取决于模型读了注入的 SKILL.md 之后怎么理解。
- SKILL.md 在路由层整份注入一次，到子代理又加载一次。
- `octo_design` 的权限里 `task: "deny"`（`agent/agent.ts:421`），**子代理不能再派子代理**。

### 2.3 结果契约（宿主单方面定义）

路径：`<被评文件所在目录>/评估报告_<文件名去扩展名>_<技能名>/annotations.json`（`assessment-state.ts:126`）。

```jsonc
[
  {
    "xpath": "/html/body/div[2]/...",   // 定位，非空
    "pin": 1,                            // 定位点编号
    "title": "…",
    "type": "颜色",                      // 子类名，主分类由前端映射表反查
    "solution": [{ "desc": "问题描述", "suggest": "修改建议" }]  // 至少一条
  }
]
```

- 校验在 `parseReviewItems`（`assessment-state.ts:34`）：`[]` 是合法的空结果；整体非数组或全部非法返回 null；部分非法则丢弃并告警。
- 分类写死在前端（`assessment-state.ts:20`）：Token 遵从度（颜色 / 字体 / 间距与尺寸 / 边框圆角阴影 / Token 有效性）、组件遵从度（页面骨架 / 核心 Block / 基础控件 / 规范可追溯性）、页面完整度（页面结构 / 业务内容 / 可见渲染 / 构建交付）。
- **没有严重度字段**，也没有来源、规则 id、证据、引用。

### 2.4 结果采集

`runHarvestTick`（`assessment-state.ts:285`）：

- 每 5 秒轮询，最长 24 小时；会话从忙变闲时额外立刻读一次。
- 先用 `checkTurnEnded`（会话 idle 且有晚于发送时刻的已完成 assistant 消息）确认回合结束，再读文件，读不到重试 3 次。
- 文件夹在、文件不在 → toast「请将评审数据文件命名为 annotations.json」；文件夹也不在 → 只打点、不提示（DMG 走的就是这条）。
- 前端等待发送确认的上限是 20 分钟，超时只提示「评估仍在进行中」，不中断采集。

### 2.5 展示、状态与采纳

- 定位点按 `xpath` 打在 iframe 里（`html-renderer.tsx:432`），结果面板 `assessment-result-panel.tsx` 支持大类页签、子类筛选、勾选，定位点和面板行双向联动（`assessment-events.ts`，window 事件）。
- 状态三态 `idle / pending / paused`，按文件落盘：普通工作区 `.octo/<sid>/assessment/<safe>.json`，代码工作区 `.octo/assessment/<safe>.json`。
- 「采纳」（`assessment-result-panel.tsx:216`）把勾选项拼成「请按以下评审意见修改页面: …【问题N】标题（xpath）问题描述 / 修改建议」作为普通文本发回（不带 skill），成功后退出评估状态。「驳回」只退出。

### 2.6 埋点

`module: "design"`：`assessment`（发起，带 skill）、`assessment-harvest`（采集结果，ok / reason / count / 耗时）、`assessment-pause-panel`、`assessment-exit`（带 action）、`assessment-adopt`（只带**条数**，不带是哪几条）。

---

## 3. Skill 侧现状

### 3.1 DMG 评审（`dmg-review-v2`，v2.4）

**定位**：对 AI 生成或设计师交付的 HTML 页面做 DMG 式评审，输出带严重度、证据、修改建议和历史专家原话的 HTML 报告。触发词含「DMG 评审」「设计走查」「评一下这个页面」「Critic 评审」。

**数据资产**（这是这个 skill 最值钱的部分）：

| 资产 | 规模 | 用途 |
|---|---|---|
| 专家逐条评论 | 714 条全量标注，638 条有效，人工归 14 类（`rules.md` 写的是 734，内部数字不一致） | 深评判例、报告里的专家原话 |
| DMG 会议纪要 | 753 条去重，730 条实质 | 每类 4–5 条会议检查点（共 62 条）、会议原话引用 |
| 检查点 | 96 条 = 专家归纳 34 + 会议 62 | 深评逐条过 |
| 权重表 | 31 个主题，「双高频」13 个 | P2 → P1 上调依据 |
| 规则用例 | 101 个最小正反例页面 | 快检回归 |

**流程**：

1. **快检**（`scripts/dmg-quickcheck.mjs`，纯脚本）：无头 Chrome 渲染，读计算样式、几何、事件监听、文本，自动点页签和子页入口。27 条规则，如 N3 状态前后矛盾（P0）、N4 金额算术（P0）、N2 死控件（P1）、V16 选中态区分度、V19 整页横向溢出等。`no_data` 不算通过，也不进正文。单页约 8–14 秒。
2. **任务流**（`pipeline/lib/taskrunner.mjs`）：按需求文档、生成页面的 prompt 或页面标题写 2–4 个任务并自动执行。脚本判不了的步骤生成 `judge-pack.md`（操作前后截图），**要求模型逐步二选一判「通过 / 不通过」**，不许留待定。
3. **深评**（LLM）：快检写出 4 个批次包（交互与状态 / 布局与层级 / 图形与颜色 / 文案与数据），每批带本批检查点、相关快检结论、截图清单和「页面元素摘要」，**明确禁止打开整页 HTML**。SKILL.md 要求「能开子代理就 4 批并行」。每条必须给 `selector` 和 / 或 `text`，**不接受坐标**。
4. **合并 + 出报告**（`pipeline/lib/merge.mjs` → `scripts/report/build.mjs`）：去重（快检 + 深评同题合并）、加权、判定。报告只能由脚本生成，禁止模型手写。
5. **两段式交付**：快检后先出初版（标「深评与任务流补充中」），补全后用同一条命令覆盖。
6. **按报告修改**（第 6 步）：读 `fix-instructions.md` 逐条改，改完重评，直到 P0–P2 清零。

**判定线**：任一 P0 → 不通过；P1 ≥ 3 → 带问题通过；其余通过。提示、建议（B 类）、待澄清（Q 类）不计入。

**多页**：`dmg-multi.mjs` 支持一个流程的多页合并评审，另有跨页检查、跨页深评、跨页任务流。

**运行依赖**：Node 18+；`playwright-core@1.65.1`（离线包自带 `node_modules`，不能 `npm install`）；本机 Chrome / Edge，找不到时用 `CHROME` 环境变量或包内 headless shell。

**作者自述的局限**（摘）：快检只看默认态和有限点击；阈值只在 3–5 页上校准，由一人标注，有过拟合风险；会议纪要引用约 1/3 偏牵强；权重上调靠标题正则，可能偏严；模型推理耗时未测（v2.4 之前的反馈是「单页 30 分钟、多页 1–2 小时」）。

**对宿主的隐含假设**：

- 能执行 bash / node，且能写会话目录；
- 能并行派子代理（深评 4 批）；
- 报告放进 `[Artifact Folder]`，最终回复用 `<artifact>` 块声明，不在已登记列表时**在回复里输出完整 HTML**；`<artifact>` 的属性写法是占位，README 写着「TODO：拿到 OctoAgent 示例后替换」。

### 3.2 高老师分身（`gao-twin-prereview`）

**定位**：只用《高老师有话说》纪要（约 7.5 万字，2025-03 至 2026-11，121 个带日期标题）作口径，对评审材料、方案或 AI 生成页面做预审。**只管方向和价值，界面细节交给 DMG。**由两个设计侧 skill 合并而来（`MERGE-NOTES.md`）。

**输出**（固定模板，约一屏半）：一句话结论 → 他会先问的问题 → 他会指的方向 → 他会追的依据 → 上会前要补的 → 本次没法判断的部分 →（可选）他会认可的。每条必须同时有「材料里的证据」和「带日期的逐字原话」，缺一样就不写。

**口径**：六个关注点（先问价值 / 要观点不要罗列 / 真实工作场景 / 精致且有竞争力 / 务实落地沉淀资产 / AI 时代往前一步），按出现场次标置信度；评单个页面属「迁移使用」，置信度整体降一档。

**硬性规则**：开头必须写「基于历史评审的预判，不代表本人」；不做检查表、不出「通过 / 不通过」；不给具体改法；不评颜色、对齐、文案等界面细节；仅限公司内部使用，不发到外部服务。

**与 DMG 的衔接**（`references/dmg-handoff.md`）：DMG 先跑，分身后跑，只取 DMG 报告的问题分类与数量作输入，输出单独成一节放在 DMG 清单之后。

**校准机制**：采纳 / 驳回回写 `references/feedback/` 正例库与反例库（**目前两个库都是空表**），按连续采纳或驳回次数升降关注点置信度。回测只做过一次：3 场 11 条，原则层 10/11、具体层 4/11、对照基线 8/11，作者自述不是盲测，合并后需用 2026-12 之后的新评审重做。

**附带脚本**：`scripts/verify_quotes.py` 检查输出原话能否在全文里找到。

### 3.3 设计侧对 Critic 的规划（摘自分身示例里的被评材料）

`gao-twin-prereview/references/example.md` 的「被评材料」是一页关于 Critic 能力的汇报胶片，可视作设计侧当前的目标表述：

- **目标**：用户对话修改轮次从约 20 轮降到 5 轮（2027 年，轮次数待定）；建立含正 / 负样本的动态循环评审机制。
- **举措**：夯实数据资产（专家评论库、统一指标库、规范与外部标准、用户反馈作飞轮原料）；独立评审模型与阈值定标；两级评测（快检确定型 + 深评语义）；「评审意见自动回灌，AI 先自改，设计师只处理剩余问题」；通过的页面进范例库，驳回、误报、漏报进反例库，规则库按版本迭代。

分身对这页的输出指出：缺 Why、20→5 无依据、举措未对应目标、缺阶段拆分。**这些问题同样是本项目开发侧要回答的。**

---

## 4. 宿主 × skill 对接缺口

| # | 项 | 宿主现在期待 | DMG skill 实际 | 分身实际 | 后果 |
|---|---|---|---|---|---|
| G1 | 技能名 | 写死 `DMG预审` | frontmatter `name: dmg-review-v2` | `name: gao-twin-prereview`（description 里含「DMG预审」触发词） | ~~原样安装时 `/DMG预审` 不命中命令~~ **2026-12-15 更正：不成立。**服务端会用 skill 文件夹名注册命令别名，内网文件夹名为 `DMG预审`，可以命中（见 SPEC-DES-011 §2.1） |
| G2 | 结果文件 | `评估报告_<文件名>_<技能名>/annotations.json` | `[Artifact Folder]/dmg-report-<page>.html`，旁边有 `report.json` / `issues.json` / `fix-instructions.md` | 回复里的 markdown | 定位点、面板、采纳都不会出现；采集静默结束 |
| G3 | 定位 | `xpath` | `selector` + `text`（明确拒绝坐标） | 不定位 | 结构不通 |
| G4 | 分类 | 3 大类 13 子类（规范遵从） | 14 类问题代码（X A I C F H D M V K W L B Q）+ 快检规则 id | 六个关注点 | 前端分类表套不上 |
| G5 | 严重度 / 判定 | 无 | P0 / P1 / P2 / 提示 / 建议 / 待澄清 + 判定线 | 明确不出判定 | 面板无法排序、无法给结论 |
| G6 | 修改建议 | `solution[{desc, suggest}]` | `fix` + 按元素生成的修改指令（含当前样式值） | 只指方向、不给改法 | DMG 的修改指令比宿主的更可执行 |
| G7 | 并行深评 | — | 要求 4 批并行子代理 | — | `octo_design` 禁止 `task`，只能串行，耗时直接乘 4 |
| G8 | 产物声明 | 宿主产物协议 | `<artifact>` 写法是占位 TODO；未登记时要在回复里输出完整 HTML | — | 报告可能整份进回复，token 与渲染都有风险 |
| G9 | 路由 | octo_make 无「评审」分类 | — | — | 能否派到子代理不确定；SKILL.md 重复注入 |
| G10 | 执行环境 | — | 需 node + 本机 Chrome / Edge，包内带 `node_modules` | 可选 python | 内网 Windows 上的 bash 权限、浏览器查找、包体积待确认 |

---

## 5. 演进建议（供讨论，未定案）

按依赖顺序排。每条写清是开发侧还是需要和设计同事对齐。

### 5.1 先定「评审结果契约」（需对齐，最优先）

宿主面板、DMG 报告、后续任何评审 skill 都需要一份共同的结构化结果，否则每接一个 skill 就要改一次前端。业界可参照的三种做法：

| 做法 | 结构要点 | 取舍 |
|---|---|---|
| SARIF（OASIS 静态分析结果交换格式） | run → rule → result{level, message, locations, fixes} | 最完整、跨工具；对页面评审偏重，位置模型以「文件 + 行列」为主 |
| Lighthouse 报告 JSON | audits{id, score, details.items[{node{selector, snippet}}]} | 面向渲染后页面，元素用 selector 定位，和本场景最像 |
| axe-core 结果 | violations[{id, impact, nodes[{target[selector], failureSummary}]}] | 轻量，`impact` 四档 ≈ 严重度，`target` 用 CSS selector |

**建议**：不发明新格式，以 DMG 已经在用的 `issues.json` 条目为母本（它已覆盖 id / 来源 / 规则 / 严重度 / 标题 / 证据 / 修改建议 / selector + text / 引用 / 置信度），按 Lighthouse / axe 的思路把定位定为 **selector + 可见文字**，宿主现有 `annotations.json` 当作它的子集映射过去。xpath 对模型生成的页面很脆弱，DMG 作者也已经论证过「按元素找、找不到就不标」比坐标可靠。

### 5.2 报告呈现：宿主面板为主，DMG HTML 作导出件（需对齐）

现在有两套几乎同构的呈现：宿主「定位点 + 面板 + 采纳」，DMG「截图标框 + 清单 + 复制修改指令」。宿主这套的优势是标在**活页面**上、「采纳」一键回发就是 DMG 第 6 步「按报告修改」的闭环；DMG 报告的优势是能脱离 Octo 拿去上会。建议在 Octo 内以宿主面板为主入口，DMG HTML 报告保留为可下载的交付件，不进回复正文（顺带解决 G8）。

### 5.3 评审 agent 独立出来（开发侧，需先读完 5.1）

| 方案 | 说明 | 问题 |
|---|---|---|
| A 维持现状 | 路由 → `octo_design` → 加载 skill | G7 不能并行；生成代理带着生成职责去做评审；G9 路由不确定 |
| B 新增 `octo_critic` 子代理 | 路由加「评审已有产物」分类，派给它；权限上只允许写报告目录、允许 `task` 派深评批次 | 路由仍是模型判断，多一层不确定 |
| C 前端直接以评审 agent 发起 | 「评估」按钮不经路由，直接对评审 agent 执行命令 | 需要确认 make 页会话模型能否在同一会话里切 agent（或开子会话） |

倾向 B 或 C：「评审」与「生成」职责分开，本来就是设计侧规划里的「独立评审模型」；评审 agent 不应有改源文件的权限。按 CLAUDE.md，动接口前还要再查上游 opencode 有没有可复用的子会话或 agent 切换机制。

### 5.4 确定性的部分不经模型（开发侧，可讨论）

快检、合并、出报告都是纯脚本，现在却要模型读 SKILL.md 后自己拼命令去跑，模型漏步或拼错参数时只能整体失败。可以考虑让宿主（或一个专用工具）直接调快检和出报告，模型只做深评和任务流判定这两件真正需要判断的事。代价是宿主和 skill 内部脚本耦合，需要和 skill 作者约定脚本入口与参数是稳定接口。

### 5.5 反馈数据由宿主采集（开发侧，规划里的「飞轮」靠它）

设计侧规划里的「动态循环」（采纳进正例、驳回 / 误报 / 漏报进反例）和分身的 `feedback/` 库，目前都没有数据来源。宿主是唯一能看到用户逐条操作的地方，但 `assessment-adopt` 只记了条数。建议把逐条的「采纳 / 驳回 / 忽略」连同条目 id、规则、来源记下来，作为回灌给 skill 校准的原料（落点、隐私范围要先定）。

### 5.6 先定评测基线（需对齐）

「20 轮降到 5 轮」目前没有基线数据；DMG 只在 2–5 页上回归，分身只有 3 场 11 条且非盲测。建议先约定：一个固定评测集（页面 + 真实 DMG 专家意见）、指标（精确率 / 召回率 / 每页耗时 / 修改轮次），宿主埋点补「评估 → 采纳 → 再评估」的轮次链。没有基线，后面每次改规则都无法判断好坏。

### 5.7 其他

- **入口配置化**：`DMG预审` 不要写死，统一从 `skill_config.json` 读名称映射（G1）。
- **分身的形态**：分身本质是「专家人设 + 方法论」，和 Insight 的专家模式（SPEC-INS-035）同构；设计侧提到的「每个专家一个 skill」扩展时，可以评估是否复用那套注入机制，而不是每个专家一个 skill。
- **版本与分发**：DMG 包自带 `node_modules`，内网分发、涨号规则按 SPEC-DES-001 §5.2.4。
- **合规**：分身含内部人名与项目，要求「不发到外部服务」，需确认 Octo 内网实际调用的模型通道满足这一条。

---

## 6. 待核实 / 待对齐

| # | 问题 | 找谁 |
|---|---|---|
| Q1 | 内网的「DMG预审」按钮实际对应哪个 skill？有没有一个 `name` 就叫 `DMG预审` 的包装 skill？ | 设计同事 / haoyu6 |
| Q2 | 「规范遵从性评估」的 `presetSkills` 内网配置了哪些 skill，谁维护？它们是唯一产出 `annotations.json` 的一组吗？ | haoyu6 |
| Q3 | 两个 skill 在内网 Octo 里实跑过吗？单页端到端耗时多少，卡在哪一步？ | 设计同事 |
| Q4 | 分身在产品上的使用方式：独立入口，还是 DMG 之后自动串联？ | 设计同事 |
| Q5 | 「美学评估」有没有规划？ | 设计同事 |
| Q6 | 用户在 Octo 里看评审结果，要的是活页面上的定位点，还是可拿去上会的报告，还是两者都要？（决定 5.2） | 设计同事 / 产品 |

---

## 7. 验证（本文现状结论如何复核）

外网可复现：

- **V1 宿主链路**：在 UXAI `dev` 上读 §2 列出的文件与行号；`git grep -nI "assessment\|annotations" -- packages/opencode/src` 无结果，即「Agent 侧无专属代码」。
- **V2 技能名不命中（G1）**：本机装上两个 skill（只放 `~/.config/octo/skill/` 下，并在 `skill_config.json` 给 `octo_make` 开放），在 make 页对一个 HTML 结果点「评估 → DMG预审」，DevTools console 看 `[MakePage] slash-detect result`：`hasCommand: false` 即确认。
- **V3 采集静默结束（G2）**：同一次操作，等回合结束后看打点 `assessment-harvest` 的 `reason: "file-missing"`，界面上不出定位点、不弹提示。
- **V4 子代理不能并行（G7）**：读 `packages/opencode/src/agent/agent.ts` 中 `octo_design` 的 `task: "deny"`。
- **V5 DMG skill 本身能跑**：在 skill 根目录 `node scripts/selftest.mjs`（Mac 需装 Chrome），再按其 README「在自己的应用上试」对一个 Design 产出的 HTML 跑快检，看 `findings.json` 的结构，与 §5.1 的契约讨论对照。

内网验证（依赖内网 skill 配置与模型）：

- **N1**：内网 Octo 点「DMG预审」，记录实际加载的 skill、是否派到子代理、报告落在哪、端到端耗时（对应 Q1、Q3）。
- **N2**：点「规范遵从性评估」下任一项，确认 `annotations.json` 正常出定位点与面板（宿主链路本身可用的基线）。

---

## 8. 变更记录

| 日期 | 变更 |
|---|---|
| 2026-12-08 | 初版：宿主现状、两个 skill 现状、对接缺口 G1–G10、演进建议（未定案）、待核实 Q1–Q6 |
| 2026-12-09 | 移入 `design/critic/` 子目录 |
| 2026-12-10 | 头部补充：聚焦 DMG、skill 仓库地址与最新版变化；§4–§5 由 011–014 承接 |
| 2026-12-15 | 更正 §4 G1：skill 文件夹名会注册为命令别名，技能名不一致不影响触发 |
