# SPEC-DES-013 — Critic Agent：「DMG预审」按钮直接触发评审

> 状态：草案 v1（2026-12-10）；第 3.2 节需先做 spike 选定路径 · 规模 [M] · 领域 agents/design
>
> 分工：**Agent 侧全部；skill 侧零改动**
>
> 上游已实现：部分 ✓ —— `session.command` 可指定 `agent`、子会话（`parentID`）为上游现成；`octo_critic` 与 make 页接线为 octo 自建
>
> 前置：[SPEC-DES-012](deep-review-subagent.md)（本 spec 落地后，派发 `critic_batch` 的权限从 `octo_design` 移到 `octo_critic`）

---

## 1. 对用户的变化

- **点了就一定开始评审**：不再经过路由代理判断意图，不会被当成聊天直接回一段文字，也不会派错代理。
- **评审不占用生成页面的那个对话上下文**：评审过程（SKILL.md、快检输出、批次文件）不再堆进生成代理的上下文，之后继续修改页面时更干净。
- **开始得更快**：少一轮路由模型调用，SKILL.md 也不再注入两遍。

## 2. 现状

点「评估 → DMG预审」时，前端往主对话发一句「@DMG预审 评估下这个页面: <路径>, 评估结果保存到目录: <目录>」，之后：

1. `/DMG预审` 命中命令 → `session.command` 把 SKILL.md 全文注入给路由代理 `octo_make`；
2. 路由按提示词判断后，派给 `octo_design` 或 `octo_code`，并要求它「先调用 skill 工具加载」；
3. 被派到的代理加载 skill 并执行。

这里有两个问题：第 2 步取决于模型判断。路由的分类规则里没有「评审已有产物」这一类，内网实测派给 `octo_design` 和 `octo_code` 的情况都出现过（SPEC-DES-012 因此两边都放开了 `critic_batch`）。另外，评审由生成代理执行，评审过程也进了它的上下文。

## 3. 做法

### 3.1 注册 `octo_critic`

在 `agent.ts` 注册，不出现在用户可选的 agent 列表里。

- **权限**：**用黑名单写法**（在 defaults 上只关不该用的），不要先 `"*": "deny"` 再逐项放行。原因见 SPEC-DES-012 §3.1：白名单会连带关掉内网工具按需加载用的 `search_tools` / `execute_tool` 和兜底的 `invalid`，代理会一个工具都用不了。
  - 需要可用：`read` / `glob` / `grep` / `bash` / `skill` / `edit`（skill 的脚本和合并步骤要写评审目录）；
  - `task`：`{"*": "deny", "critic_batch": "allow"}`；
  - 关掉：`question`、`todowrite`、`webfetch`、`websearch`、生图工具；
  - `hidden: true`；defaults 的 `task` 里加 `octo_critic: "deny"`，不让其他代理把它当派发候选（同 `critic_batch`）。
- **提示词**只写流程，不写评审知识：加载并执行用户指定的评审 skill；skill 要求分批交给子代理时派 `critic_batch`；按 skill 要求交付报告，报告文件用 `<artifact type="text/link">` 声明。

### 3.2 触发路径（先 spike）

| 路径 | 做法 | 需要核实 |
|---|---|---|
| A 子会话 | 以当前对话为父建子会话（`agent: "octo_critic"`），对子会话执行 `session.command`（命令 = skill 名） | make 页对子会话是按 agent 名显式接线的：`ensureChildSession` 的可见清单、`VISIBLE_CHILD_AGENTS`、跨重启恢复 `detectChildPlanSession` 的 agent 过滤，三处都要加上 `octo_critic`；报告卡片能否出现在主对话 |
| B 主会话指定 agent | 对主对话执行 `session.command`，带 `agent: "octo_critic"` | `octo_critic` 若为 subagent 模式，服务端会生成 subtask，走现有 task 子会话的展示链路；但用户消息的 agent 归属（`prompt.ts` 中 `userAgent` 的取值）会影响主对话后续消息由谁处理 |

spike 判据（选满足全部的那条）：

1. 报告卡片出现在主对话里，点开能看；
2. 刷新页面、重启应用后，卡片和评审记录仍在；
3. 评审结束后，在主对话里发一条普通消息，仍由 `octo_make` 处理；
4. 主对话的模型上下文里没有 SKILL.md 和批次内容。

### 3.3 技能名改为读配置

「DMG预审」按钮对应的 skill 名从 `skill_config.json` 读取（新增一个「评审类型 → skill 名」的字段），读不到时回退到现在的 `DMG预审`，保证现有配置不受影响。

### 3.4 主对话里的呈现

不再往主对话发那句提示词。评审进行中，「评估」按钮显示进行中状态；主对话里是否保留一条「已发起 DMG 预审」的提示，由设计确认（不影响功能，可后补）。

### 3.5 收尾

`octo_design` 和 `octo_code` 的 `task` 权限都恢复为 `"deny"`，`octo_design.txt`、`octo_code.txt` 里 SPEC-DES-012 加的那一句都删除；相应更新 `agent.test.ts` 里 SPEC-DES-012 的用例。

## 4. 不做

- 不改「规范遵从性评估」那条链路（`presetSkills`、`annotations.json` 采集、评估面板）。
- 不改 skill。

## 5. 验证

外网：

| # | 判据 |
|---|---|
| V1 | 点「DMG预审」后，路由代理 `octo_make` 没有参与；评审由 `octo_critic` 执行 |
| V2 | 报告卡片出现在主对话，点开正常 |
| V3 | 刷新页面、重启应用后，卡片仍在 |
| V4 | 评审结束后，主对话发普通消息，由 `octo_make` 正常处理；其上下文里没有 SKILL.md |
| V5 | 评审进行中，在主对话发消息不报错；评审继续完成 |
| V6 | 深评仍派出 4 个 `critic_batch`（SPEC-DES-012 的 V1–V3 在 `octo_critic` 下复跑） |
| V7 | 普通生成任务里，`octo_design`、`octo_code` 都不再能派 `critic_batch` |
| V8 | 配置里改掉 skill 名后，按钮跟着调用新名字；删掉该配置时回退到 `DMG预审` |

内网：

| # | 验证 |
|---|---|
| N1 | 内网全流程跑通，从点击到出报告的耗时与改动前对比 |

## 6. 变更记录

| 日期 | 变更 |
|---|---|
| 2026-12-10 | 草案 v1 |
| 2026-12-11 | v1.1：吸收 SPEC-DES-012 内网验证的结论——路由会派给 `octo_design` 或 `octo_code`（§2）；`octo_critic` 权限必须用黑名单写法，并 `hidden`、不进其他代理的派发候选（§3.1）；收尾两个代理都恢复（§3.5、V7） |
