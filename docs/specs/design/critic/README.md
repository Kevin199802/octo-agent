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
| 2 | [SPEC-DES-013](critic-agent.md) Critic Agent 直接触发 | 点了必定开始评审；评审与对话并行；评审对象为快照；不占生成上下文 | [M] | 无 | v1.4 已实现（分支 `feat/critic-agent`，Draft PR 待提） |
| 3 | [SPEC-DES-014](report-to-composer.md) 一键修改放进输入框 | 报告里点一下，修改指令进输入框，发送即改 | [S] | [S] | 草案 v1 |

## 后续需求（未排期）

| 需求 | 现状 | 做法 | 来源 |
|---|---|---|---|
| 点开深评子任务卡片，查看每批的具体思考和工具调用过程 | 卡片只显示标题和状态，点不开：深评子任务是评审会话（SPEC-DES-013 起为 `octo_critic` 独立子会话）派出的下一层，前端不加载其内容 | 前端在点开深评卡片时按需加载该子会话内容，渲染在评审卡片内（`critic-review-card.tsx` 的 `onChildSession` 目前为空操作）。SPEC-DES-013 没有改子会话白名单（critic 会话单独成集合），本需求单独做 | [SPEC-DES-012](deep-review-subagent.md) §3.3 内网验证结论（2026-12-15） |

## 工作方式

- 规划与 spec 在一个长期对话里维护；每个特性在新对话里实现；review 再开独立对话。
- 实现与 review 的结论回填到对应 spec 的状态和变更记录。
