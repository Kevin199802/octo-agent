# Specs 登记表

> 本表是 spec 编号 → 文件的**唯一登记处**：找一个 `SPEC-INS-NNN` 对应哪个文件、或者反过来查一个文件有没有编号，查这里，不用全文检索。
> 参考业界惯例（Rust RFC 索引 / Python PEP 0 / K8s KEP 索引）：编号旁路维护一张登记表，不塞进 [ROADMAP.md](../../ROADMAP.md)（那张表只面向未来待办）。

**新建 spec 编号规则**：按模块分序列，各自独立递增 —— `SPEC-INS-NNN` 只用于 insight 专属 spec、`SPEC-DES-NNN` 只用于 Design（octo_make）专属 spec；下一个号 = **该序列所在表**当前最大编号 + 1（**先查本表，不要凭记忆猜**）；新建 / 编号变更后随手把对应的表更新掉。编号一旦发布视为永久 ID，不因为"后来发现顺序不对"就整体重排（历史撞车修法见下方脚注）。

---

## 已编号 · Insight（SPEC-INS-001 ~ 035）

| 编号 | 标题 | 状态 | 领域 | 文件 |
|---|---|---|---|---|
| 001 | 文件附件上传交互（AttachmentBar） | 草案 | ui/insight | [insight-attachment.md](ui/insight-attachment.md) |
| 002 | 对话流与输出卡片（Conversation & OutputCard） | 草案 | ui/insight | [insight-conversation.md](ui/insight-conversation.md) |
| 003 | 中间面板结果查看器（ResultViewer） | 框架已实现 | ui/insight | [insight-result-viewer.md](ui/insight-result-viewer.md) |
| 004 | 右侧 Workspace 工作区面板 | 草案（部分被取代，见 014 §10） | ui/insight | [insight-workspace.md](ui/insight-workspace.md) |
| 005 | 对接 opencode 原生数据层（Data Layer Reuse） | ✅ 已落地（保留设计记录） | ui/insight | [insight-data-layer-reuse.md](ui/insight-data-layer-reuse.md) |
| 006 | insight/ 自建组件轻审计 | 草案（诊断报告，非实现 spec） | ui/insight | [insight-component-audit.md](ui/insight-component-audit.md) |
| 007 | 产品流程改版：预置提示词 + promptAsync + 输入区整改 | ✅ 主体已落地 | ui/insight | [insight-prompt-redesign.md](ui/insight-prompt-redesign.md) |
| 008 | 引用型 MCP 工具的设计 | 草案 | ui + agent contract | [insight-references.md](ui/insight-references.md) |
| 009 | 分享过来的对话：fastui / chart 产物在本机接手后预览 —— 会话分享把对话与产物带到对方机器后，预览卡片打不开、也没法 @skill 接着改：代码工作区导出丢了工程标记、标记里是发送方的环境绝对路径、`node_modules` 链接不随包、对方可能没装环境、导入后会话 ID 变了。采纳**打开时按需接手**（否决导入时还原 / 静态构建快照；提示词触发只作次入口）：点卡片时宿主发现「工程根没有 `node_modules`」即先调 skill 脚本（`ensure-env` → 需要时安装脚本 → `new-session --reuse`）补环境、改写标记、重建链接，遮罩「首次在本机打开，正在准备预览环境…」，再照常起服务；@skill 时 `new-session` 自动认出导入工程并接手，且与宿主同序先查会话 `outputs`（消除「普通→代码工作区」导入产生的两份副本分叉）。分享侧 `portable.ts` 放行 `.octo-fastui.json`、排除 `.octo-fastui/`；旧客户端导入含标记的包会失败（已接受）。一套方案覆盖两个 skill | 已合入（2026-11-19，内网验证通过；skill fastui 1.2.0 / chart 1.5.0） | infra/design | [fastui-shared-session-adopt.md](design/fastui-shared-session-adopt.md) |
| 009 | 任务面板按需弹出（ResultViewer reveal） | 草案 | ui/insight | [insight-result-panel-reveal.md](ui/insight-result-panel-reveal.md) |
| 010 | Insight 独立化：放弃 cowork 接线层，自包含可挂载模块 | ✅ 主体已落地（PR1/PR2 + D10/D11） | ui/insight | [insight-standalone-extraction.md](ui/insight-standalone-extraction.md) |
| 011 | Insight 内网调试可观测工具（debug-observer） | 草案 | ui/insight | [insight-debug-toolkit.md](ui/insight-debug-toolkit.md) |
| 012 | Insight 对话目录归属（跟随所选目录） | 已落地 | ui/insight | [insight-directory-scoping.md](ui/insight-directory-scoping.md) |
| 013 | Insight 会话列表服务端分页 | 草案 | ui/insight + infra/session | [insight-session-list-pagination.md](ui/insight-session-list-pagination.md) |
| 014 | Insight 本地工作目录布局（worktree 文档本地化） | 草案（v3，UI 打磨对齐 Design） | infra/insight | [insight-worktree-layout.md](infra/insight-worktree-layout.md) |
| 015 | Insight Agent 文件传参机制（上传 / 路由）；**2026-09-02 修订**：③ 图片去 S3，改走本地路径 + 服务端读盘转 base64（[ADR-017](../adr/017-insight-image-local-path-base64.md) 推翻 ADR-015 决策 2 在 insight 的适用——opencode server 是本机 sidecar） | 草案；①②④ 已落地，③ 改版已合入 dev（UXAI [#754](https://github.com/MyHeavenDyf/UXAI/pull/754)，`993e64bae`），内网验证待做 | infra/insight/agent | [insight-file-passing.md](infra/insight-file-passing.md) |
| 016 | `extract_document` 工具（office → 文本） | 已实现，内网验证中（UXAI PR #272） | infra/insight/tool | [insight-extract-document.md](infra/insight-extract-document.md) |
| 017 | MCP 显式入口（输入框 chip 触发） | ✅ 已实现（外网，分支 `feat/mcp-explicit-entry`） | infra/ui/insight | [insight-mcp-explicit-entry.md](infra/insight-mcp-explicit-entry.md) |
| 018 | 本地解析 v1（长上下文直喂，观点解析先行） | 草案（2026-07-11 修订：工具面拆出至 021、锚点+校验器、能力形态定案） | infra/insight | [insight-local-analysis-v1.md](infra/insight-local-analysis-v1.md) |
| 019 | Insight 对话面板顶部标题栏 | 上游已实现 ✓ | ui/insight | [insight-conversation-header.md](ui/insight-conversation-header.md) |
| 020 | 聊天区排版产品化 — 现状取证 + 设计对接 | 现状取证阶段 | ui/insight | [reasoning-content-typography.md](ui/reasoning-content-typography.md) |
| 021 | insight 工具集收敛 + 权限交互 + extract_document 入口修正 | 实现已合入 dev（032 在其基础上改 `extract_document` gate）；人工验证清单见 spec §8 | infra/insight | [insight-toolset-convergence.md](infra/insight-toolset-convergence.md) |
| 022 | Insight 响应式布局适配（窄屏三栏 / 抽屉） | 草案（v2 已实现，外网，PR #369；未真机验证，待设计确认） | ui/insight | [insight-responsive-layout.md](ui/insight-responsive-layout.md) |
| 023 | Insight 输入框 `@` 引用面板 | 已实现（外网），待内网验证 | ui/insight | [insight-mention-at.md](ui/insight-mention-at.md) |
| 024 | 输入区草稿保留（per 会话分桶 · 跨模块通用） | v1 已实现（外网，UXAI 分支 `feat/composer-draft-per-session`；insight 已接入，make / pattern / studio 待接） | ui（跨模块） | [composer-draft.md](ui/composer-draft.md) |
| 025 | Insight question 工具答题 UI（对齐 Claude AskUserQuestion） | 草案（待实现） | ui/insight | [insight-question-dock.md](ui/insight-question-dock.md) |
| 026 | Insight 产物身份模型（身份 = 磁盘路径 · 命名/类型/去重单一来源） | 草案（入口卡三态已落地 UXAI PR #467，其余待实现） | infra/insight | [insight-artifact-identity.md](infra/insight-artifact-identity.md) |
| 027 | 会话排队 drain 运行器（UI 无关 · 跨模块通用） | ✅ 实现已合入 dev（`pages/insight/queue-runner.tsx` + `octoapp/utils/session-queue-runner.ts`；insight 页内两处 in-page flush 触发器已移除） | ui（跨模块） | [session-queue-runner.md](ui/session-queue-runner.md) |
| 028 | 会话工作目录声明对齐 — 修「skill 产物散落在选中目录根」：把模型看到的 `Working directory` 从选中目录改成会话产物目录，bash / read / write 三个通道的相对基准一并对齐；含产物子目录放开 | ✅ 实现已合入 dev（§6 落地清单 5 项全完成，插件更名为 `octo-session-workdir.ts`，旧 `octo-outputs-redirect.ts` 已删）；**spec v2**（§3.2.3 声明层预建，推翻 v1 的「声明层不碰磁盘」）随 UXAI PR #682 已合入 dev | infra/insight | [insight-workdir-declaration.md](infra/insight-workdir-declaration.md) |
| 029 | @技能激活的服务端事件上报（`extra.skills` → `skill.used`）— 补 023 §2.2 明确接受的「不发 SkillUsed 事件」那项代价 | 草案（待实现） | infra/insight | [insight-skill-activation-event.md](infra/insight-skill-activation-event.md) |
| 030 | Insight 吸收内网知识库问答 + chat 模块下线（chat→insight 合并）— supersede 旧 chat-knowledge-search；含新接口契约 / 历史迁移 / account 限流必修 | PR-A/B/C 已实现待内网验证（UXAI #633 / #634）；Q3 已定案（2026-08-22：只查全量库、不做多库路由）；PR-D（切新接口走全量库）未开始 | agents / infra/ui/insight | [insight-knowledge-search.md](agents/insight-knowledge-search.md) |
| 031 | Chat 历史会话迁移 — 设置里一次性把 chat 老会话（agent=octo_ai）改归属到 insight：回填 agent + directory + project_id，用户选目标目录；备份即记录、可重新迁移、不做还原按钮；**临时功能，后续版本整体下掉** | 草案（待实现） | infra/insight | [insight-chat-session-migration.md](infra/insight-chat-session-migration.md) |
| 032 | Insight 子代理分治（多文档通读）+ 工具面声明化 — 一份文档一个 `insight_reader` 子代理（子代理自己抽取、只回传结论），解 016 v2 遗留的「10 份文档通读撞窗口」；`extract_document` 的 gate 从 registry 按 agent 名硬编码改为**权限层声明**（defaults deny + 显式 allow，第三方 skill 可自助）；task 常驻放开但候选收敛到 `insight_reader` 且不外溢到其他 agent；工作区判据改「会话树根会话」。**v2（2026-08-21）补入口覆盖面**：md/txt 不走 `extract_document`、而是被上游翻成一次 50KB 封顶的 `read`，10 份两三万字第一轮就超限且单份已被静默截断——改为发送前按**总字节**分层（≤32KB 内联不变，超了整批转分治），单份 >150KB 响亮失败；并给子代理补「读完 / 读准」的硬判据（总行数自查、原话锚点、边读边记） | v1 已合入 dev（#683）；v2 入口覆盖面已实现；**v3（2026-08-27 内网实测回补：office 分治判据 / 单份超量改切段 / 子代理会话 id 守卫 / 串行闸）待内网验证** | infra/insight | [insight-subagent-dispatch.md](infra/insight-subagent-dispatch.md) |
| 033 | 会话身份工具 `get_session_identity` — 供 skill 调内网接口时拿当前用户 `userId` / `account` 与当前 `sessionId`：renderer 从 `localStorage.userInfo` 经 `promptAsync.extra` 透传，原生工具原样输出进模型上下文（skill 访问不到 `ctx.extra`）；缺 userId 显式失败；只开放给 `octo_insight`；含「给 skill 作者的约定」与二期 `uuid~` 执行前校验后续项 | 已合入 dev（UXAI [#909](https://github.com/MyHeavenDyf/UXAI/pull/909)），外网 API 层验证通过，UI 内 V4 与内网 N1 待验 | agents | [insight-session-identity.md](agents/insight-session-identity.md) |
| 034 | 研究报告库检索工具 `insight_report_search` — 并列新增一个原生工具，查内网**独立的「研究报告库」**（既往用户研究报告的 MD 灌成的库，与 wiki 全量库不重叠）；形态照抄 SPEC-INS-030 的 `knowledge_search`（同 host、path 换 `queryReportKnowledge`、body `{question, account}`、扁平数组、缺工号显式拒答、只给 `octo_insight` 且 chip turn 关闭），`knowledge_search` 一字不改；响应多一个 `downloadUrl`，**当前真实数据恒为 null，本期只解析存进 `metadata.sources`、UI 零改动**；引用 UI 复用现成的 `knowledge-references`；后续项 = 下载交互（问用户 → 落文件管理 → `@` 继续对话）与二期按用户权限过滤（必须服务端做） | 已实现待验证（2026-09-24） | agents | [insight-report-search.md](agents/insight-report-search.md) |
| 035 | Insight 专家模式（会话级角色层按需注入）— 输入框加「专家」选择器，选中后把一份**人设 + 工作流**的 md 按轮注入系统提示词，让模型按既定用研方法论走；对标 WorkBuddy「专家」（人设 + 方法论 + 工具链）。核心定义是**分层**：平台层（`octo_insight` 常驻提示词）管契约（文件怎么读 / 材料怎么分治 / 产物怎么落盘），专家层只管流程，**只叠加永不替换**（替换掉平台契约会让模型用 `read` 读 docx、自己逐份读爆上下文）。注入层采纳 **`system` per-turn**（上游 `PromptInput.system` 现成、零服务端改动，且因只取 `lastUser` 而支持**真取消**），否决「一专家一 agent」（侧栏 / dispatch / 技能面板按 agent 名硬编码）与「synthetic part 进历史」（取消删不掉、会被 compaction 摘要）。另定案：能力面由代码单边决定（**专家 md 禁止写工具名或声明白名单**）；skill 可见性三道门有两道在云端、关掉是**模型完全看不见的静默降级**，故走 `requires_skills` 确定性检查而非提示词牵引；chip turn 内 chip gate 覆盖专家；`system` 漏传**无兜底**→ 专家态须会话级持久化。含 UI 七项（chip / 选择器 / **消息流留痕条** / 侧栏标记…）、专家 md 撰写约束与「润色大概率是负作用」的提醒、溯源版本字段 | 草案（2026-11-25，机制部分可实现；§10 三项待产品侧首份 md 实测后补齐） | agents / infra+ui/insight | [insight-expert-mode.md](agents/insight-expert-mode.md) |

> **025 编号说明（2026-07-28）**：question 工具答题 UI 起草时取号 023，但同期 `@` 引用面板已用 023 落地并推送、`composer-draft` 已占 024。按下方 019 / 020 确立的"孤儿号改分配新号，不动已发布号"原则，未推送的这份改分配为 025。

> **019 / 020 编号说明（2026-07-11）**：这两份历史上分别误标成 009 / 010，与 [009](ui/insight-result-panel-reveal.md) / [010](ui/insight-standalone-extraction.md) 撞号。撞号排查发现后者才是被外部引用坐实的真号（前者零外部引用），按"孤儿号改分配新号，不动已发布号"处理，改分配为当时的下一个空闲号 019 / 020。001–018 未受影响。

---

## 已编号 · Design / octo_make（SPEC-DES-001 ~ 015）

| 编号 | 标题 | 状态 | 领域 | 文件 |
|---|---|---|---|---|
| 001 | fastui/lake 组件代码生成：预览与交付管道 —— 设计师用自然语言生成基于内网 fastui/lake 组件库的 `.vue`，在**真实脚手架**里编译渲染（不做轻量模拟预览，因组件与微组件框架深度耦合），交付开发可直接 `yarn install && yarn serve` 的工程。核心机制：**共享依赖池 + 依赖外置**——依赖每台机器只装一份，链接建在会话根而非工程内，直连 cli-service 启动绕过 yarn/lerna，`turboui.config.js` 三处环境变量注入全部带回退（交付给开发无需改回）；**产物目录零链接**，压缩与文件管理天然安全 | 草案（v18，内网全流程跑通；v16 首装不再必须下载 node（复用系统 node，绕开 504/403 那条链路）；v17 漏 import 门禁补上 vue API 一档并定下 WARN / FAIL 两档的依据；§4.4 / §8.6 已拆出为 002 / 003；UXAI 侧 dev server 宿主化 / 导出代码包按钮 / 预览就绪时序均已实现，后两者待内网实测） | infra/design | [fastui-vue-codegen-pipeline.md](design/fastui-vue-codegen-pipeline.md) |
| 002 | fastui 环境的内网托管操作手册（从 001 §4.4 拆出）—— **给内网运维 / 资源投放的人照着做**：三样资产各走哪条分发链路、portable node 下载哪几个精确文件名、sha256 从 `SHASUMS256.txt` 抄还是自算、投放到内网 `/design/fastui-env/` 的目录与自检命令、`manifest.json` 完整示例与 URL 写在哪；含首装两批实测坑（代理三层堵不满导致 manifest 504、macOS yarn 路径错等）与「装不上时跑什么」两条命令（`doctor.mjs` 环境快照 + 安装脚本 `--check` 网络探测，§4.4.9） | 随 001 v15；第一版 nginx 上只托管 node 包 + manifest（deps 整包不做） | infra/design | [fastui-env-hosting.md](design/fastui-env-hosting.md) |
| 003 | fastui 管道要 UXAI 仓做的五件事（从 001 §8.6 拆出）—— **给 UXAI 仓 Design 模块的前端开发**：① 导出代码包按钮、② external URL tab 的编辑功能 gate、③ dev server 由宿主起并持有、④ 运行时错误 bridge 的监听端、⑤ 预览就绪前不要挂 iframe；每件含落点、判据、文件契约与改动清单，五件**均须增量式兼容改造，不得影响 Design 现有功能** | ③ 已合入（UXAI PR #801，内网实测过）；①⑤ 已实现待内网实测（PR #812）；② 查明不用改；④ 等第三层再做 | infra/design | [fastui-uxai-integration.md](design/fastui-uxai-integration.md) |
| 004 | fastui 预览：卡片不记端口，点击时当场取服务 —— 修「多对话时预览卡片串台」（前一个对话的卡片点进去显示后一个对话的页面）。根因是端口被写死进卡片、而端口会被回收复用。**v2 推翻 v1 的「端口治理」**（登记表 + 归属判定 + 自愈，补丁会制造新的错误显示），改为卡片只记产物（`fastui://<产物名>`），点击时由宿主按「会话目录 + 产物名」当场给地址：服务活着且应答就复用，否则当场挑端口起服务；端口在 spawn 那一刻由主进程挑，不写卡片、不写状态文件、不要登记表；去掉 `MAX_SERVERS` 淘汰；同对话多产物可同时预览；`verify` 在 Octo 里不自己起服务而是请求宿主；退出杀整棵进程树 + 崩溃后下次启动清理。含否决记录（反向代理、升级 webpack-dev-server v4、每次点击重启）与内网 N1–N10 验证清单 | v2 已实现待内网验证（2026-09-17） | infra/design | [fastui-preview-identity.md](design/fastui-preview-identity.md) |
| 005 | fastui 预览卡片独立 subtype，接上分辨率切换 —— 预览卡片原来是 `subtype: "url"`、与所有 http(s) 外链共用能力开关，分辨率切换是关的。注册独立 subtype **`fastui`**（`subtype-registry` + `SUBTYPE_CONFIG`），能力表 = url 原样 + 打开 viewport；「导出代码包」从通用外链 handler 搬进 fastui handler、只认 `fastui://`，外链 handler 回归干净。含逐项能力开关理由（归档对外部 URL 是响亮失败而非空图）、切换行为（CSS 缩放不改 src；自适应↔固定尺寸会重载，既有逻辑保留）与 Mac 上的 Electron 手工验证 | 已实现待验证（2026-09-18） | infra/design | [fastui-subtype.md](design/fastui-subtype.md) |
| 006 | 图表设计 skill 接入 fastui 编译交付管道 —— 把设计师团队维护的图表设计方法论（上游 [chart-design-advisor](https://github.com/peterbobidu/chart-design-advisor)）与 001 的「环境 → 编译门禁 → 预览 → 导出」管道组合成 skill `chart-vue-creator`，让图表原型产出**开发可直接跑的工程**而非自述"已验证"的源码。隔离边界：`SKILL.md` 两段式由我们全量维护（冲突以下半段为准）、`design/` 是上游实体内容我们不改、`template/` 仍为内网占位；技术栈裸 ECharts + element-plus，**不带 lake 组件文档**（实测会把模型带偏）；与 001 共用依赖池，两份 `yarn.lock` 必须逐字相同。含三种复用形态对比与四项否决记录、我们向上游提的四条建议（已全部采纳）及上游反向指出的两处修正 | 内网端到端已跑通（2026-10-13 柱状图）；上游同步至 v0.8.2（commit `6ba5113`）；**待效果基线盲评与复杂图表实测** | infra/design | [chart-vue-creator-integration.md](design/chart-vue-creator-integration.md) |
| 007 | fastui 产物对齐 Design 通用能力（局部修改 / 历史 / 标注 / 归档）—— 梳理结果面板全部功能并逐项判定 fastui 做 / 不做 / 延后；核心卡点是 bridge 进不了跨域 dev server 页面，选定**主进程 `webFrameMain.executeJavaScript` 注入子 frame**（否决反向代理与改脚手架），注入后局部修改与标注直接复用；局部修改用 Prompt 模式 + 即时预览，靠 Vue 3 开发构建的 `__file` **确定性判定元素属于哪个 `src/views/` 下的 `.vue`**（内网实测可用；脚手架框架区域不让选中）；历史用「锚点文件」把 `fastui://` 接入通用 history 层；归档复用选目录弹窗，经新增可选钩子 `archiveUpload` 只上传源码 zip（普通文件交付件）；画布编辑延后、WDS 连接不修（宿主已自动重载）；§13 记录与 `yarn build` 方案的关系。下载改走标准入口；含外网 S1–S12 与内网 N2–N5 | 草案 v4（2026-11-03，可交付实现；§10 拆为 T1–T6）；**待 Q2 历史同事确认 controller 映射** | infra/design | [fastui-design-capabilities.md](design/fastui-design-capabilities.md) |
| 008 | fastui 工程与会话目录解耦，兼容代码工作区 —— 修「新建工作区（默认代码工作区）里 verify 卡住、没有预览卡片」：代码工作区不注入 `[Artifact Folder]`，而 skill 脚本、宿主、前端都写死了「工程 = `.octo/<sid>/outputs/<产物名>`」。改为**工程根放标记文件 `.octo-fastui.json`**，建好后各环节只认工程目录；插件经 `shell.env` 注入根会话 ID 与工作区目录；代码工作区下工程在 `<工作区>/<产物名>`，宿主按（工作区, 会话, 产物名）先查会话范围再查工作区范围。`new-session` 的 `--list` / `--reuse` / `NAME_TAKEN` 与「工作区已有工程且需求模糊时用 question 问一次」防止改错工程；旧布局与老对话、老卡片全兼容。含业界做法对比、兼容矩阵、外网 A/V/E 自动化与**给测试同学的内网 C1–C11 / L1–L5 / R1–R3 用例** | v1 已合入（2026-10-21），内网 C1–C3 通过，C4 起待验证；skill fastui 1.1.0 / chart 1.2.0 | infra/design | [fastui-workspace-layout.md](design/fastui-workspace-layout.md) |
| 010 | Critic Agent（Design「评估」）现状梳理与演进记录 —— 宿主侧（UXAI make 页「评估」按钮 → @skill 发一句话 → 轮询读 `annotations.json` → 定位点 / 结果面板 / 采纳回发；Agent 侧零专属代码，靠路由派 `octo_design` 加载 skill）与设计同事维护的两个评审 skill（`dmg-review-v2` v2.4：27 条快检 + 14 类深评 + 任务流 + 权重，自出 HTML 报告；`gao-twin-prereview` 高老师分身：方向与价值层预审）的现状；**两个 skill 都不产出宿主期待的 `annotations.json`**（当时认为的「技能名对不上」已更正为不成立），列对接缺口 G1–G10；演进建议（先定评审结果契约、评审 agent 独立、确定性部分不经模型、宿主采集逐条采纳 / 驳回作飞轮原料、先定评测基线）**均未定案**；待核实 Q1–Q6 | 现状梳理（2026-12-08）；§4–§5 已由 011–014 承接，只聚焦 DMG | agents/design | [critic/baseline.md](design/critic/baseline.md) |
| 011 | Critic：Octo 宿主说明与通信协议 —— **给 DMG skill 作者及其 AI**，避免对方 AI 在不清楚宿主上下文时误判：skill 在 Octo 里怎么被触发（按钮直接建 `octo_critic` 评审会话、注入 SKILL.md，不经路由）、执行代理能看到什么（**宿主不给 skill 脚本传参，命令行都是模型照 SKILL.md 拼的**）、能做什么（Windows 上 `bash` 工具优先走 PowerShell；Node 不由 Octo 保证；`octo_critic` 只能派 `critic_batch`）、一次评审就是一轮回复（**不要让模型挂着等按钮**）、报告用 `<artifact type="text/link">` 声明；宿主能力一览（已有 / 计划中）；报告页与宿主的 `postMessage` 白名单；**未写明的能力视为不存在，不要猜接口，需要时提需求**；UXAI 代码位置索引。具体特性的输入输出格式放在各特性 spec | v1.5（2026-12-24） | agents/design | [critic/contract.md](design/critic/contract.md) |
| 012 | DMG 深评按批次派子代理 —— SKILL.md 第 3 步本就写「支持子代理时 4 批同时发出」，批次文件已自包含，只是执行代理 `task: deny` 让它逐批串行。新增子代理 `critic_batch`（只读批次文件和截图，`edit` 仅放行 `deep/deep-*.json`，禁 bash；**权限用黑名单写法**——白名单会连带关掉内网工具按需加载的 `search_tools` / `execute_tool` 与 `invalid`，子代理无工具可用）；`octo_design` 与 `octo_code` 的 `task` 都只放行它（路由在两者间不确定，内网都出现过）。**skill 不改逻辑**，但需 `fix1209g` 及以后（生成 `deep-batches/`），且快检摘要 `report.md` 把深评指向整包的旧措辞待修。手动验证只看回复结束后的卡片与 `deep-N.json` 修改时间；精确耗时 A/B 两版对比 | v1.8 已合入（UXAI PR #1248，`21a9f781a`，2026-12-15，内网版本 1.20.1 暂定）；版本日志见 [critic/CHANGELOG.md](design/critic/CHANGELOG.md) | agents/design | [critic/deep-review-subagent.md](design/critic/deep-review-subagent.md) |
| 013 | Critic Agent：「DMG预审」按钮直接触发、与对话并行 —— **skill 零改动**：注册 `octo_critic`（primary + hidden，提示词只写流程，`edit` 只放行 `.critic/`），按钮不再往主对话发提示词、不经路由。spike 定案**路径 A 独立子会话**（主对话 `session.command` 指定 agent 会把 SKILL.md 带进主上下文并多跑一轮；主对话 subtask 方案仍占用主对话）：点击时把页面及其相对资源拷成快照 `<页面目录>/.critic/<页面名>-<时间>/`，建 `parentID` 子会话执行 `/DMG预审`（文件夹名别名，服务端注入 SKILL.md，不靠 skill 工具）；make 页 critic 会话单独成集合、**不进 `childSessionIDs`**（否则忙碌 / 回退 / 归档等 14 处逻辑受影响），渲染层按会话创建时间合并成评审卡片（评审中 / 完成 / 未完成 + 「重新评审」，卡片上独立停止；发起失败也出卡片；中途退出判「评审已中断」）；**报告写进本次评审的 `report/`**，再评审不覆盖；评审期间主对话与「规范遵从性评估」照常可用，只禁「DMG预审」一项；服务端回退 / 清理 / 分支按 agent 名跳过评审会话；落地后 `critic_batch` 派发权限从 `octo_design` / `octo_code` 移到 `octo_critic` | v1.5 已合入 dev（2026-12-21，UXAI PR #1291，`9cd932c09`，内网版本 1.22.1 暂定）；v1.6 评审卡片加载状态修复已合入（UXAI PR #1313，`7edc3df71`，同为 1.22.1）；v1.7 快照与原页面同目录（PR #1319，`e60d723e7`）、v1.7.1 深评续派前先核对结果文件（PR #1329，`c4cedb8ab`）已合入（2026-12-22）；测试步骤见 §5.4 | agents/design | [critic/critic-agent.md](design/critic/critic-agent.md) |
| 014 | DMG 报告勾选问题、在修改稿上修改（Agent 侧）—— v1「把指令放进输入框」作废。报告（skill 侧，015）里逐条勾选、点「修改选中的 N 项」→ `postMessage` `od:critic-fix`（格式登记在 011 §4）→ 宿主由报告路径推出原页面（不信任消息里的路径）、判断能否修改（单页、内容都在 HTML 里、评审已结束），宿主确认面板按分组列出条目 → 拷贝**当前原页面**为同目录 `.critic-fix-<时间>-<文件名>` → **独立修改会话**（新代理 `octo_critic_fix`，与 013 同构，会话级权限只放行修改稿；否决「主对话发一轮」：经路由、要排队、只改副本只能靠提示词）→ 主对话「DMG 修改」卡片：待选择时可分别打开修改前 / 修改后，[采用] 先记历史版本再写回原页面（期间原页面被改过则再确认），[放弃] 删修改稿；未完成时修改稿保留，可重新修改。同一批一次改完，不逐条、不并行；左右并排对比、多页、「要你定」组、原型页 / 组件页不做。§8 为独立 review 结论。§10 为 v4：上一次修改没处理完时报告收起并提示、采用后请重新评审、确认面板选择做法 | v3.2 已合入 dev（2026-12-26），内网已走通；v4 已提 PR 待合入（2026-12-29） | agents/design | [critic/report-fix.md](design/critic/report-fix.md) |
| 015 | DMG 报告勾选问题、发起修改（skill 侧，给设计同事）—— 报告加载后用 `od:critic-hello` 询问 Octo，收到含 `fix` 的回复才显示勾选与按钮（不在 Octo 里与现在一致；能否修改全部由 Octo 判断）；勾选框按 skill 已有分组：可直接改、用示例数据补默认勾上，要你定、整页梳理不给勾选框；「修改选中的 N 项」发 `od:critic-fix`，`instructions` 用「复制全部」现有的 `assembleFixList` 只拼选中项（修改指令写法仍只由 skill 决定）；回执带 `message` 就直接显示，3 秒无回执提示改用复制；SKILL.md 产物声明一起改为 `text/link`。改动集中在 `scripts/report/`，可由宿主开发提 PR，力求一次定稿 | v2.1 已实现并合入 skill 仓库（2026-12-24）；v3（§7 带上做法选项，1.3.0）已提 PR 待合入 | skill/design | [critic/report-fix-skill.md](design/critic/report-fix-skill.md) |

---

## 未编号（历史遗留，非 insight 专属或早于编号习惯）

不属于 `SPEC-INS-NNN` 序列——要么不是 insight 专属（provider-config / task-card / multi-agent 等更早期的通用 octo-agent spec），要么是 insight 相关但建立于编号习惯之前，暂未回填。是否回填见 [ROADMAP.md](../../ROADMAP.md) 待办「ADR 体系梳理」项。

| 标题 | 状态 | 领域 | 文件 |
|---|---|---|---|
| chat 内网知识库检索工具（knowledge_search） | ⚠️ 被 SPEC-INS-030 supersede（chat 下线）；实现细节仍有效 | agents | [chat-knowledge-search.md](agents/chat-knowledge-search.md) |
| MCP 接口合同 — UXR 服务团队交付物 | 唯一接口真相源 | agents | [mcp-contract.md](agents/mcp-contract.md) |
| `question` 工具 — skill 作者须知 | 对外交付（发给 skill 开发者；刻意不写 schema，理由见 §0） | agents | [question-tool-for-skills.md](agents/question-tool-for-skills.md) |
| 产物落盘 — skill 作者须知 | 对外交付（发给 skill 开发者；三条规则 + 自查清单，宿主侧机制见 SPEC-INS-028） | agents | [artifact-output-for-skills.md](agents/artifact-output-for-skills.md) |
| 文档解析结果 — skill 作者须知 | 对外交付（发给 skill 开发者；不自己解析 / 路径当参数接 / 别把行当段 / 容错，宿主侧机制见 SPEC-INS-016） | agents | [extracted-documents-for-skills.md](agents/extracted-documents-for-skills.md) |
| `task` 子代理 — skill 作者须知 | 对外交付（发给 skill 开发者；insight 里能派的子代理只有 `insight_reader`、子代理拿不到 skill、结论只有一段文本，宿主侧机制见 SPEC-INS-032） | agents | [task-tool-for-skills.md](agents/task-tool-for-skills.md) |
| MCP 集成（重点：内网数据访问） | 草案 | agents | [mcp-integration.md](agents/mcp-integration.md) |
| 多 Agent 协作 | 草案 | agents | [multi-agent.md](agents/multi-agent.md) |
| Skill 系统 | 草案 | agents | [skill-system.md](agents/skill-system.md) |
| Agent 配置部署机制 | 实现真相源 | infra | [agent-config-deploy.md](infra/agent-config-deploy.md) |
| 构建与发布 | 待验收 | infra | [build-release.md](infra/build-release.md) |
| 开发环境搭建 | 已完成（Mode A ✅ / Mode B 🚧 待验收） | infra | [dev-environment.md](infra/dev-environment.md) |
| 文档视角迁移到 UXAI | 草案 | infra/docs | [docs-uxai-perspective-rewrite.md](infra/docs-uxai-perspective-rewrite.md) |
| 文件上传服务 | agent 项目自有上传能力 | infra | [file-upload.md](infra/file-upload.md) |
| 设计稿截图 → HTML 生成服务（内网 web + Java 后台） | 草案（待内网网关能力验证定 imageMode） | infra | [screenshot-to-html.md](infra/screenshot-to-html.md) |
| 仓库结构改造 — 转为文档主线 + 实现归档 | 草案 | infra/repo | [repo-restructure-to-docs-only.md](infra/repo-restructure-to-docs-only.md) |
| 会话 agent 归属字段化 | 草案 | infra/session | [session-agent-attribution.md](infra/session-agent-attribution.md) |
| 打点接入规范（Tracker SDK + Mock Server） | 已落地（P1 完成） | infra | [tracking.md](infra/tracking.md) |
| 设计素材替换清单 | 持续维护清单 | ui | [design-assets-needed.md](ui/design-assets-needed.md) |
| InsightPage 提示词模板选择器 | 依据 ADR-007 / ADR-012 | ui/insight | [insight-analysis-mode.md](ui/insight-analysis-mode.md) |
| insight 图片附件（粘贴 / 剪贴板交互补充） | 已实现（随 SPEC-INS-015 A1） | ui/insight | [insight-image-attachment.md](ui/insight-image-attachment.md) |
| Markdown 卡全文编辑器（Vditor 全屏分屏） | 已立，P1 已落 UXAI | ui/insight | [insight-markdown-editor.md](ui/insight-markdown-editor.md) |
| InsightPage v2 — Spec 总览 | v2 总览 | ui/insight | [insight-overview.md](ui/insight-overview.md) |
| UI 风格刷新与基础组件落地 | 可执行 brief | ui | [octo-ui-redesign-brief.md](ui/octo-ui-redesign-brief.md) |
| OutputCard 渲染器与分发 | 渲染器实现唯一真相源 | ui | [output-renderers.md](ui/output-renderers.md) |
| 设置页：Provider 配置 | 草案 | ui | [provider-config.md](ui/provider-config.md) |
| 长任务卡片（对话流内） | 草案 | ui | [task-card.md](ui/task-card.md) |
| 任务面板（右侧产出过程区） | 历史草案，部分落地为 ResultViewer，方向不再推进 | ui | [task-panel.md](ui/task-panel.md) |
