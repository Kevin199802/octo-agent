# Critic（Design「评估」）文档

Critic 指 AI 评审 AI 生成页面的能力。当前只做 **DMG 评审**（skill 由设计同事维护：[rubyjing0829-gif/Octo-critic](https://github.com/rubyjing0829-gif/Octo-critic)）；「规范遵从性评估」由其他同事负责，不在本目录范围。

**分工**：Agent 侧（Octo 宿主，UXAI 实现）负责 skill 怎么被触发、在什么环境里跑、结果怎么呈现；skill 侧负责评什么、怎么评、报告长什么样。

## 文档

| 文档 | 编号 | 内容 |
|---|---|---|
| [baseline.md](baseline.md) | SPEC-DES-010 | 现状梳理（2026-12-08） |
| [contract.md](contract.md) | SPEC-DES-011 | Octo 宿主说明与通信协议，给 skill 作者及其 AI |
| [deep-review-subagent.md](deep-review-subagent.md) | SPEC-DES-012 | 深评按批次派子代理 |
| [critic-agent.md](critic-agent.md) | SPEC-DES-013 | 「DMG预审」按钮直接触发 Critic Agent |
| [report-fix.md](report-fix.md) | SPEC-DES-014 | 报告里勾选问题、在修改稿上修改（Agent 侧） |
| [report-fix-design.md](report-fix-design.md) | 014 / 015 附 | 勾选修改下一版的设计建议，讨论记录；结论见 014 §10 |
| [report-fix-skill.md](report-fix-skill.md) | SPEC-DES-015 | 报告里勾选问题、发起修改（skill 侧，给设计同事） |
| [CHANGELOG.md](CHANGELOG.md) | — | Agent 侧版本日志：每次改动的提交、对用户的变化、依赖的 skill 版本、内网版本；顶部「阶段总览」用于对外汇报 |

## 特性与分工

按顺序推进：先做 Agent 侧单方面能完成的，再做需要 skill 配合的。

| 顺序 | 特性 | 对用户的变化 | Agent 侧 | skill 侧 | 状态 |
|---|---|---|---|---|---|
| 1 | [SPEC-DES-012](deep-review-subagent.md) 深评派子代理 | 深评更快、更稳 | [S] | 需 `fix1209g` 及以后；`report.md` 一处措辞待修 | 已合入（PR #1248，1.20.1 暂定） |
| 2 | [SPEC-DES-013](critic-agent.md) Critic Agent 直接触发 | 点了必定开始评审；评审与对话并行；评审对象为快照、每次结果单独存放；不占生成上下文 | [M] | 无 | v1.5 已合入 dev（2026-12-21，UXAI PR #1291，`9cd932c09`，内网版本 1.22.1 暂定）；v1.6 评审卡片加载状态修复已合入（UXAI PR #1313，`7edc3df71`，同为 1.22.1）；v1.7 快照与原页面同目录（修复设计系统页面评审截图空白）已合入（UXAI PR #1319，`e60d723e7`）；v1.7.1 深评续派前先核对结果文件已合入（2026-12-22，UXAI PR #1329，`c4cedb8ab`），T13 观察结果待补 |
| 3 | [SPEC-DES-014](report-fix.md) / [SPEC-DES-015](report-fix-skill.md) 勾选问题、在修改稿上修改 | 报告里勾选要改的问题，确认后 AI 在修改稿上一次改完；对照修改前后，由用户选择采用或放弃 | [M] | [S] | 已实现（014 v3.2 / 015 v2.1，2026-12-24）：Agent 侧 UXAI PR [#1349](https://github.com/MyHeavenDyf/UXAI/pull/1349) 已合入 dev（2026-12-26，`c2d706492`），内网已走通（2026-12-28 确认）；**014 v4（§10）、015 v3（§7，skill 1.3.0）已合入**（UXAI [#1377](https://github.com/MyHeavenDyf/UXAI/pull/1377)、[#1378](https://github.com/MyHeavenDyf/UXAI/pull/1378)，skill [#24](https://github.com/rubyjing0829-gif/Octo-critic/pull/24)），外网已验证；v4.1 第 1 轮联调修正已合入（2026-12-31，UXAI [#1397](https://github.com/MyHeavenDyf/UXAI/pull/1397)）；skill 侧 PR [#9](https://github.com/rubyjing0829-gif/Octo-critic/pull/9) 已合入（2026-12-24，当前 1.1.1） |

## 后续需求（未排期）

这里只记「要解决什么、大致怎么做、已知的坑」，做的时候再按当时的代码起 spec。

| 需求 | 现状 | 做法 | 来源 |
|---|---|---|---|
| **评审进行中就能打开初版报告** | skill 快检后会先出一版初版报告（标称单页 1–2 分钟），深评完成后覆盖为完整版；但评审进行中，报告在卡片里只是「生成中」的占位，点不开（`insight-turn.tsx` 的 `stableStreamingCards`），用户要等深评全部结束（内网单批可达 1 小时以上） | [S]，只改 Agent 侧，不依赖 skill 发版：评审卡片在进行中也能打开已声明的报告，标明「初版，深评进行中」；`octo_critic` 提示词写明快检后先交付初版。做之前核实：报告由脚本经 `bash` 覆盖后，已打开的 tab 会不会刷新到完整版（与 SPEC-DES-014 §4.1 第 3 条是同一处）；评审被停止或中断时，初版是否仍可打开（现在中止后不出报告卡片） | 设计同事 known-gaps §1.4；2026-12-24 规划 |
| **「始终允许」不再放开明确禁止的操作** | 2026-12-24 实现 SPEC-DES-014 时在界面上复现：点过之后修改会话能直接改掉原页面。主对话每次修改已有页面都会弹这个询问，「始终允许」是常见操作。2026-12-24 复议后仍决定先不改上游代码：第一版在修改代理的提示词里写明绝不能改原页面，有真实反馈再加硬性限制。用户在任一写文件询问上点过「始终允许」后，到服务重启前，这条允许会盖过本工作区其他会话里明确写的「拒绝」。`octo_critic`、`critic_batch`、`octo_critic_fix`（SPEC-DES-014）的写文件限制随之失效，原页面只靠提示词保护 | 看用户反馈再做。改 `packages/opencode/src/permission/index.ts` 的 `ask`：先只用代理和会话自己的规则判断，结果是「拒绝」就直接拒绝；原本会询问的操作不受影响。改的是上游核心文件，单独提 PR；代码和单测要点见 [report-fix-review.md](report-fix-review.md) §1.2 | SPEC-DES-014 独立 review（2026-12-24）；决定暂缓 |
| **勾选修改支持原型页、组件页** | 这类页面的内容在 `data.js` / `a2ui-data` 里，第一版只拷 HTML，改不到（SPEC-DES-014 §4.2） | 把关联文件一起做成修改稿；只改 Agent 侧，skill 不用改 | SPEC-DES-014 独立 review（2026-12-24） |
| 点开深评子任务卡片，查看每批的具体思考和工具调用过程 | 卡片只显示标题和状态，点不开：深评子任务是评审会话（SPEC-DES-013 起为 `octo_critic` 独立子会话）派出的下一层，前端不加载其内容 | 前端在点开深评卡片时按需加载该子会话内容，渲染在评审卡片内（`critic-review-card.tsx` 的 `onChildSession` 目前为空操作）。SPEC-DES-013 没有改子会话白名单（critic 会话单独成集合），本需求单独做 | [SPEC-DES-012](deep-review-subagent.md) §3.3 内网验证结论（2026-12-15） |

## 外网验证环境（本机）

critic 各特性在外网（开发者 Mac）做界面验证时共用这套环境。2026-12-17 为 SPEC-DES-013 搭建；skill 升级或环境变化时更新本节。

**DMG skill**

| 项 | 现状 |
|---|---|
| 安装位置 | `~/.config/octo/skill/DMG预审`。文件夹名必须是 `DMG预审`（按钮按文件夹名找命令，见 [contract.md](contract.md) §2.1）。不在 `skill_config.json` 里登记的 skill 默认加载，不用改配置 |
| 来源与版本 | 2026-12-29 起为 **1.3.0**（SPEC-DES-015 v3，取自 `~/projects/Octo-critic` 的 `feat/fix-choices` 分支），版本看 `SKILL.md` 开头的 `version`（1.2.1 起没有 `VERSION` 文件）。上一版备份在 `~/.config/octo/DMG预审-backup-1.1.0-20261229`。换下来的旧包（v2.4，无版本号）备份在 `~/.config/octo/DMG预审-backup-v2.4-20261224` |
| 依赖 | Node（本机 v22）；`playwright-core` 随包自带（`node_modules`），浏览器用本机 Chrome |
| 自检 | `cd ~/.config/octo/skill/DMG预审 && node scripts/selftest.mjs`，最后一行是「自检通过」即可 |
| 更新 | 拿到新包后整体替换这个文件夹（保持文件夹名不变），重跑自检。**应用运行中替换后要刷新技能列表**（技能管理页会触发 `POST /skill/refresh`）或重启应用，服务端对 skill 列表有缓存 |
| 移除 | 删掉 `~/.config/octo/skill/DMG预审`。注意这个目录正式版和开发版应用共用 |

**应用与模型**

- 用开发版应用：`cd packages/desktop && bun run dev`（UXAI 仓）。开发版的应用身份是 `ai.octo.desktop.dev`，数据与正式版分开（会话数据在 `~/.local/share/opencode/opencode-local.db`）。
- 启动时弹「选择项目 & 版本 / 关联本地文件夹」，沿用 `~/Downloads/agent-test`；评审相关文件都落在 `~/Downloads/agent-test/.octo/<会话 id>/outputs/` 下。
- 模型用本机配置的 DeepSeek（`~/.config/octo/octo.json`）。**自动化测试、界面回归一律选 DeepSeek V4 Flash**（`deepseek-v4-flash`），Pro 较贵；应用默认可能是 Pro，跑之前先在输入框的模型选择里切换。DeepSeek 不能看图，深评读截图那一步会退化为按文字摘要审查，能验证流程，不能验证深评质量；能看图的 Gemini 会被宿主拒掉（原因见 [SPEC-DES-012](deep-review-subagent.md) §5.2）。
- 本机开着工具按需加载（调用走 `search_tools` / `execute_tool`），和内网一致，可以顺带验证代理权限的黑名单写法。

**自动操作界面（可选）**

- 开发版启动时会打开 Chrome 远程调试端口 9222（`packages/desktop/src/main/index.ts`），可以用 Playwright 的 `chromium.connectOverCDP("http://127.0.0.1:9222")` 连上 Design 页，执行点击、截图、在页面里跑 JS。`playwright-core` 直接用 DMG skill 自带的那份，不用另装。
- 操作要点：「评估」在结果区较窄时只显示图标，用 `button.octo-action-btn` 加文字「评估」定位；隐藏 tab 的操作栏里也有同名按钮（宽度为 0），要取可见的那个；评审卡片带 `data-critic-session` 属性，可以直接读它的文字判断状态。
- 点「评估」前确认结果区当前激活的是被评审的页面 tab：评审报告本身也是 HTML tab，重启后恢复的激活 tab 可能就是报告。
- 切换结果区 tab 要用 Playwright 的真实点击（`locator.click()`），在页面里对 tab 文字元素调 `element.click()` 不会切换；按坐标筛选元素时注意截图是 2 倍像素，`boundingBox()` 返回的是 CSS 像素。
- 需要改 skill 文件夹名时（如测发起失败），驱动脚本里 `playwright-core` 的路径要跟着改（它取自 skill 文件夹）。
- 本机模型账号余额不足时，评审会中途以 `Insufficient Balance` 失败，回归前先确认余额。
- 需要控制时机的场景（停止、并发、中断），可以让应用连本地假模型：起一个 OpenAI 兼容的本地服务，按系统提示词返回固定的工具调用，再用环境变量启动开发版，不用改配置文件：`OPENCODE_CONFIG_CONTENT='{"provider":{"deepseek":{"options":{"baseURL":"http://127.0.0.1:<端口>/v1"}}}}' bun run dev`。工具开着按需加载，调用要包成 `execute_tool`，参数为 `{tool_name, params}`。

## 工作方式

- 规划与 spec 在一个长期对话里维护；每个特性在新对话里实现；review 再开独立对话。
- 实现与 review 的结论回填到对应 spec 的状态和变更记录。
- 需求立项、合入、发布或拿到效果数据后，更新 [CHANGELOG.md](CHANGELOG.md) 顶部的「阶段总览」，对外汇报统一从那里取，不管改动是在哪个对话里做的。
