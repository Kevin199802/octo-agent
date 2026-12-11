# SPEC-DES-014 — DMG 报告「一键修改」：把修改指令放进对话输入框

> 状态：草案 v1（2026-12-10）· 规模 Agent 侧 [S] / skill 侧 [S] · 领域 agents/design
>
> 分工：**Agent 侧**：接收报告页面发出的消息，放进输入框，回执；**skill 侧**：报告里的「一键修改」按钮改发这条消息并处理回执，重新启用
>
> 上游已实现：✗ —— 预览页面与宿主之间的消息通道是 octo 自建（make 页已有多种 `od:*` 消息）；放入输入框复用现有的 `appendToMainComposer`（`pages/make/utils/agent-events.ts`）

---

## 1. 对用户的变化

在 DMG 报告里点「一键修改」，所有待改问题的修改指令直接出现在对话输入框里，用户确认后按发送，AI 就开始按报告修改。不用再复制、切换、粘贴。

## 2. 现状

设计同事做过「一键修改」，在 `fix1209g` 暂停了（CHANGES-v2.4 §9.11）。原因是宿主没有对应的通道，她只能：

- 在报告里猜宿主的接口：`scripts/report/bridge-config.json` 依次尝试 `postMessage` 的 `octo-chat-send`（标着 `proposed`）、`sendPrompt` 等多种写法，都没法确认送达；
- 或者让 AI 交付报告后在后台跑 `scripts/await-fix.mjs`：在本机起一个 HTTP 服务等按钮点击，也就是让这一轮回复一直挂着等。按钮旁还要显示「AI 在不在等」。

**她缺的是「把消息送进对话」的通道，不是 AI 状态的钩子。**之所以需要知道「AI 在不在等」，是因为她把「一键修改」设计成了同一轮回复的延续。改成「放进输入框、由用户发送」以后，点击只是准备一条新消息，AI 不需要等，也不需要知道 AI 当时在做什么；AI 正忙时，输入框按平常的规则处理。

## 3. 协议 v1

报告页面 → 宿主：

```js
window.parent.postMessage({
  type: "od:critic-compose",
  version: 1,
  requestId: "<报告生成的随机串>",
  text: "<修改指令全文>"
}, "*")
```

宿主 → 报告页面（回执）：

```js
{ type: "od:critic-compose-ack", requestId: "<原样带回>", ok: true }
{ type: "od:critic-compose-ack", requestId: "<原样带回>", ok: false, reason: "no-session" }
```

- `text` 建议用与「复制全部待改问题的修改指令」相同的内容，让对话里的 AI 不打开报告也知道改什么。
- 报告在约 1 秒内没收到回执，说明不在 Octo 里（或宿主版本较旧），按现有逻辑退回到复制。

## 4. Agent 侧做法

在 `html-renderer.tsx` 现有的 `message` 监听里处理 `od:critic-compose`：

1. 只接收当前预览 iframe 发来的消息（`event.source === iframeRef.contentWindow`），`text` 为非空字符串；
2. 调用 `appendToMainComposer` 把 `text` 放进主对话输入框，**不自动发送**；
3. 回执 `ok: true`；没有可用的会话或输入框时回执 `ok: false` 并说明原因。

不自动发送的原因：任何在预览里打开的 HTML 都能发这条消息，放进输入框由用户确认，是最小且足够的保护。

## 5. skill 侧需要的改动

1. `bridge-config.json` 的 `methods` 加一项：向 `parent` 发 `od:critic-compose`（字段见 §3），文本用「修改指令全文」；
2. `bridge.js` 监听 `od:critic-compose-ack`：`ok: true` 时提示「已放入输入框，确认后发送」，按「已送达」处理；收不到回执时走复制兜底；
3. 重新启用「一键修改」按钮；`localAwait`（`await-fix.mjs`）和「AI 在不在等」状态行不再需要。

## 6. 验证

外网：

| # | 判据 |
|---|---|
| V1 | 在 Octo 里打开一份 DMG 报告，点「一键修改」：输入框出现修改指令全文，不会自动发送；报告提示已放入 |
| V2 | 按发送后，AI 开始按指令修改页面 |
| V3 | 输入框里已有内容时点击：原内容保留，修改指令追加在后 |
| V4 | 在普通浏览器里直接打开报告文件点击：退回复制，行为与现在一致 |
| V5 | 用浏览器控制台从非预览 iframe 的窗口发同样的消息：宿主不处理 |

内网：

| # | 验证 |
|---|---|
| N1 | 内网 Octo 中 V1、V2 走通 |

## 7. 变更记录

| 日期 | 变更 |
|---|---|
| 2026-12-10 | 草案 v1：协议 `od:critic-compose` / `od:critic-compose-ack` |
