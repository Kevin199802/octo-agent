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
| [report-to-composer.md](report-to-composer.md) | SPEC-DES-014 | 报告「一键修改」把修改指令放进对话输入框 |
| [CHANGELOG.md](CHANGELOG.md) | — | Agent 侧版本日志：每次改动的提交、对用户的变化、依赖的 skill 版本、内网版本 |

## 特性与分工

按顺序推进：先做 Agent 侧单方面能完成的，再做需要 skill 配合的。

| 顺序 | 特性 | 对用户的变化 | Agent 侧 | skill 侧 | 状态 |
|---|---|---|---|---|---|
| 1 | [SPEC-DES-012](deep-review-subagent.md) 深评派子代理 | 深评更快、更稳 | [S] | 需 `fix1209g` 及以后；`report.md` 一处措辞待修 | 已合入（PR #1248，1.20.1 暂定） |
| 2 | [SPEC-DES-013](critic-agent.md) Critic Agent 直接触发 | 点了必定开始评审；评审与对话并行；评审对象为快照、每次结果单独存放；不占生成上下文 | [M] | 无 | v1.5 已合入 dev（2026-12-21，UXAI PR #1291，`9cd932c09`，内网版本 1.22.1 暂定）；v1.6 评审卡片加载状态修复已合入（UXAI PR #1313，`7edc3df71`，同为 1.22.1）；v1.7 快照与原页面同目录（修复设计系统页面评审截图空白）已合入（UXAI PR #1319，`e60d723e7`）；v1.7.1 深评续派前先核对结果文件已合入（2026-12-22，UXAI PR #1329，`c4cedb8ab`），T13 观察结果待补 |
| 3 | [SPEC-DES-014](report-to-composer.md) 一键修改放进输入框 | 报告里点一下，修改指令进输入框，发送即改 | [S] | [S] | 草案 v1 |

## 后续需求（未排期）

| 需求 | 现状 | 做法 | 来源 |
|---|---|---|---|
| 点开深评子任务卡片，查看每批的具体思考和工具调用过程 | 卡片只显示标题和状态，点不开：深评子任务是评审会话（SPEC-DES-013 起为 `octo_critic` 独立子会话）派出的下一层，前端不加载其内容 | 前端在点开深评卡片时按需加载该子会话内容，渲染在评审卡片内（`critic-review-card.tsx` 的 `onChildSession` 目前为空操作）。SPEC-DES-013 没有改子会话白名单（critic 会话单独成集合），本需求单独做 | [SPEC-DES-012](deep-review-subagent.md) §3.3 内网验证结论（2026-12-15） |

## 外网验证环境（本机）

critic 各特性在外网（开发者 Mac）做界面验证时共用这套环境。2026-12-17 为 SPEC-DES-013 搭建；skill 升级或环境变化时更新本节。

**DMG skill**

| 项 | 现状 |
|---|---|
| 安装位置 | `~/.config/octo/skill/DMG预审`。文件夹名必须是 `DMG预审`（按钮按文件夹名找命令，见 [contract.md](contract.md) §2.1）。不在 `skill_config.json` 里登记的 skill 默认加载，不用改配置 |
| 来源与版本 | 从 `~/Downloads/dmg-skill-v2.4` 原样拷贝，为 **v2.4**。这个包没有 `VERSION` 文件，版本看 `SKILL.md` 标题和 `CHANGES-v2.4.md`；内网的 `fix1209g` 及以后有 `VERSION` 文件 |
| 依赖 | Node（本机 v22）；`playwright-core` 随包自带（`node_modules`），浏览器用本机 Chrome |
| 自检 | `cd ~/.config/octo/skill/DMG预审 && node scripts/selftest.mjs`，最后一行是「自检通过」即可 |
| 更新 | 拿到新包后整体替换这个文件夹（保持文件夹名不变），重跑自检。**应用运行中替换后要刷新技能列表**（技能管理页会触发 `POST /skill/refresh`）或重启应用，服务端对 skill 列表有缓存 |
| 移除 | 删掉 `~/.config/octo/skill/DMG预审`。注意这个目录正式版和开发版应用共用 |

**应用与模型**

- 用开发版应用：`cd packages/desktop && bun run dev`（UXAI 仓）。开发版的应用身份是 `ai.octo.desktop.dev`，数据与正式版分开（会话数据在 `~/.local/share/opencode/opencode-local.db`）。
- 启动时弹「选择项目 & 版本 / 关联本地文件夹」，沿用 `~/Downloads/agent-test`；评审相关文件都落在 `~/Downloads/agent-test/.octo/<会话 id>/outputs/` 下。
- 模型用本机配置的 DeepSeek（`~/.config/octo/octo.json`）。DeepSeek 不能看图，深评读截图那一步会退化为按文字摘要审查，能验证流程，不能验证深评质量；能看图的 Gemini 会被宿主拒掉（原因见 [SPEC-DES-012](deep-review-subagent.md) §5.2）。
- 本机开着工具按需加载（调用走 `search_tools` / `execute_tool`），和内网一致，可以顺带验证代理权限的黑名单写法。

**自动操作界面（可选）**

- 开发版启动时会打开 Chrome 远程调试端口 9222（`packages/desktop/src/main/index.ts`），可以用 Playwright 的 `chromium.connectOverCDP("http://127.0.0.1:9222")` 连上 Design 页，执行点击、截图、在页面里跑 JS。`playwright-core` 直接用 DMG skill 自带的那份，不用另装。
- 操作要点：「评估」在结果区较窄时只显示图标，用 `button.octo-action-btn` 加文字「评估」定位；隐藏 tab 的操作栏里也有同名按钮（宽度为 0），要取可见的那个；评审卡片带 `data-critic-session` 属性，可以直接读它的文字判断状态。
- 点「评估」前确认结果区当前激活的是被评审的页面 tab：评审报告本身也是 HTML tab，重启后恢复的激活 tab 可能就是报告。
- 切换结果区 tab 要用 Playwright 的真实点击（`locator.click()`），在页面里对 tab 文字元素调 `element.click()` 不会切换；按坐标筛选元素时注意截图是 2 倍像素，`boundingBox()` 返回的是 CSS 像素。
- 需要改 skill 文件夹名时（如测发起失败），驱动脚本里 `playwright-core` 的路径要跟着改（它取自 skill 文件夹）。
- 本机模型账号余额不足时，评审会中途以 `Insufficient Balance` 失败，回归前先确认余额。

## 工作方式

- 规划与 spec 在一个长期对话里维护；每个特性在新对话里实现；review 再开独立对话。
- 实现与 review 的结论回填到对应 spec 的状态和变更记录。
