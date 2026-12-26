# SPEC-DES-015 — DMG 报告勾选问题、发起修改（skill 侧）

> 状态：v2.1 已实现（2026-12-24，skill 仓库分支 `feat/octo-report-fix`，提交 `2002a3c`，版本 1.1.0，PR [#9](https://github.com/rubyjing0829-gif/Octo-critic/pull/9)，2026-12-24 已合入，当前 1.1.1），设计同事已检视 · 规模 [S] · 领域 skill/design
>
> 读者：DMG skill 作者（设计同事）及其 AI
>
> 配套：Agent 侧 [SPEC-DES-014](report-fix.md)；消息格式以 [SPEC-DES-011 §4](contract.md) 为准
>
> 实施：改动集中在报告页面（`scripts/report/`），可由宿主开发在 skill 仓库开分支提 PR（附交接说明），也可由设计同事自己做；合入时间与设计同事约定。**本 spec 力求一次定清楚，之后 skill 侧不再为这个功能反复改动。**

---

## 1. 对用户的变化

- 在 Octo 里打开 DMG 报告时，每条问题前面多一个勾选框，清单上方多一个「修改选中的 N 项」按钮。勾选要改的问题、点按钮，Octo 会弹出确认，确认后 AI 在页面的修改稿上按这些意见修改，改完由用户选择是否采用（Octo 侧的流程见 SPEC-DES-014 §3）。
- 不在 Octo 里打开报告（如直接用浏览器打开文件）时，报告与现在完全一致。
- 在 Octo 里但这份报告暂不能修改时（如多页报告、评审还没结束），不显示勾选，显示 Octo 给的一句说明。
- 「复制全部待改问题的修改指令」保持不变。

## 2. 报告要做的事

### 2.1 打开时先问 Octo 能不能修改

同一份报告可能在 Octo 里打开，也可能直接用浏览器打开，报告自己分不清。所以打开时先发一条消息问 Octo，Octo 回复可以，才显示勾选。

- 报告加载后，如果在 iframe 里（`window.parent !== window`），向父窗口发一条 `od:critic-hello`，带上是不是多页报告（`multiPage`）。
- 收到 `od:critic-hello-ack`：
  - `features` 含 `"fix"`：显示 §2.2 的勾选和 §2.3 的按钮；
  - 不含 `"fix"`：不显示；`message` 有内容时，在「复制全部待改问题的修改指令」旁边显示这句话。
- **回复可能晚到，也可能多次，以最后一次为准**（例如评审刚结束时，Octo 会再发一次）。已经显示勾选后再次收到 `fix`，不要重置用户的勾选。
- 收不到回复时什么都不显示，与现在一致，不需要提示。
- 只处理来自父窗口的消息（`event.source === window.parent`）；不认识的字段忽略；`message` 按纯文本显示（`textContent`）。

**能不能修改全部由 Octo 判断，报告不自己判断**（包括多页、「补充中」、页面类型）。以后 Octo 放开范围，报告的显示逻辑不用改。

### 2.2 勾选

- 有勾选框的条件：没有被剔除（`status` 不是 `dismissed`），且修改分组是 `direct` 或 `mock`。分组取 `window.REPORT.issues[].fg`，与卡片上的分组标签一致：

  | 分组 | 勾选框 |
  |---|---|
  | 可直接改（`direct`） | 有，默认勾上 |
  | 用示例数据补（`mock`） | 有，默认勾上 |
  | 要你定（不改）（`decide`） | 没有 |
  | 整页梳理（不进一键修复）（`skip`） | 没有 |
  | 没有分组信息（旧数据）、已剔除的误报 | 没有 |

- 清单上方提供「全选」「全不选」，显示「已选 N 项」。一条可勾选的都没有时，这些和「修改选中的 N 项」都不显示。
- 勾选框要阻止点击冒泡：点卡片会触发截图聚焦放大。
- 勾选状态只在本次打开期间有效，不需要保存。

### 2.3 「修改选中的 N 项」

- 放在「复制全部待改问题的修改指令」旁边。N 为 0 时不可点。
- 点击后发 `od:critic-fix`，内容：
  - `items`：选中的每一条 `{ id, no, severity, group, title }`（`group` 取 `fg` 的值），Octo 用来在确认面板和卡片里列出；
  - `instructions`：**用「复制全部」现有的拼装函数（`assembleFixList`）、只拼选中的条目**得到的修改指令全文。修改指令怎么写仍然只由 skill 决定；
  - `requestId`：本次请求的随机串。
- 页面路径不用放进消息：Octo 按报告文件的位置自己找原页面。
- 发送后按钮不可点；收到 `received` 以外的回执，或 3 秒内一条回执都没有时，恢复可点。勾选不变。

### 2.4 回执

Octo 对一次请求可能回执两次（`requestId` 与请求一致，不一致的忽略）：

| 收到 | 报告的处理 |
|---|---|
| `message` 有内容 | 直接显示 `message`，**不管 `status` 和 `reason` 是什么** |
| `received`，没有 `message` | 「请在 Octo 中确认修改」 |
| `started`，没有 `message` | 「已发起修改，请在 Octo 对话中查看进度」 |
| `cancelled`，没有 `message` | 「已取消」 |
| 其他 `status`，没有 `message` | 「未能发起修改」 |
| 3 秒内一条回执都没有 | 「未能连接 Octo，可以使用『复制全部待改问题的修改指令』」 |

`received` 之后用户可能要几秒到几十秒才做决定，报告不用再计时，等下一条回执即可。这样以后 Octo 增加拒绝原因、改措辞，都不用改 skill。

### 2.5 SKILL.md 的产物声明一起改

第 5 步「报告文件与最终回复」现在写的是占位写法 `<artifact type="text/html" … path="…">…</artifact>`，并要求不在已登记列表时输出完整 HTML。改为只用一行声明，删掉「输出完整 HTML」那一条，`README.md` 里同样的说法一起改：

```
<artifact type="text/link"><报告文件的绝对路径></artifact>
```

第 5 步 A 里「`--out-dir` 指向会话的 `outputs/` 目录」与后文的 `[Artifact Folder]` 矛盾，一起改为 `[Artifact Folder]`（没给时才用 `outputs/`）：报告不在评审目录里，Octo 同样找不到原页面。

**这是本功能的前提**：Octo 按报告文件的位置找原页面，照现在的写法输出整份 HTML 时，打开的不是评审目录里的那个文件，勾选不会出现。Octo 的评审代理提示词已经要求用 `text/link`，SKILL.md 不改就是两份互相矛盾的要求。

## 3. 涉及文件（`dmg-skill-v2.4/`）

| 文件 | 改动 | 约行数 |
|---|---|---|
| `scripts/report/octo-fix.js`（新增） | 询问 Octo、勾选、发送、回执，全部放这里 | 90 |
| `scripts/report/render.mjs` | 内联上面的文件 | 5 |
| `scripts/report/report.js` | `allCmdText` 支持只拼选中的条目，经 `window.__dmgReport` 给新文件用 | 3 |
| `scripts/report/report.css` | 勾选框、按钮样式 | 12 |
| `scripts/report/qa-report.mjs` | 补检查（§5） | 50 |
| `SKILL.md`、`README.md` | 产物声明（§2.5） | 5 |
| `VERSION`、`CHANGES-v2.4.md` | 涨一个次版本号（新增功能），写变更 | 10 |
| `report-template.html`、`MANIFEST.json` | 用 `make-template.mjs`、`make-manifest.mjs` 重新生成，不手改 | — |
| `dmg-review-docs/` | 按该目录的约定：`CHANGELOG.md` 加一条、单独写一份本次 spec，同步 `README.md`、`report-page.md`、`report-schema.md`、`known-gaps-with-octo.md` | — |

- **单独放新文件**：与设计同事对 `report.js` 的修改基本不重叠。每次都会冲突的只有 `VERSION` 和 `MANIFEST.json`，重新生成即可。
- **`MANIFEST.json` 最后生成**：它记录每个文件的校验值，漏了这一步，自检会报文件不符。
- **交接说明要写明**：skill 是整包发布的，请先拉取合入后的版本再继续改，避免用本地旧包覆盖。

## 4. 不做

- 报告里不改动修改指令的写法、分组规则和严重度口径。
- 报告里不显示修改进度或修改结果（在 Octo 的修改卡片里看）。
- 不保存勾选状态。

## 5. 验证

| # | 判据 |
|---|---|
| S1 | 直接用浏览器打开报告：没有勾选框、按钮和说明，其余与现在一致 |
| S2 | 在 Octo 里从评审卡片打开报告：出现勾选框和按钮；「可直接改」「用示例数据补」默认勾上，「要你定」「整页梳理」和已剔除的条目没有勾选框 |
| S3 | 点勾选框不触发截图聚焦；「全选」「全不选」后「已选 N 项」与按钮上的 N 一致 |
| S4 | 默认全部勾选时，`instructions` 与对同一批条目调用 `assembleFixList` 的结果一致；取消几项后，只少了这几项 |
| S5 | 模拟 §2.4 各种回执：提示与表格一致；带 `message` 的未知 `status` 也直接显示 `message`；按钮的可点状态正确 |
| S6 | 模拟 `od:critic-hello-ack`：先回空 `features` + `message`，显示说明；再回 `fix`，出现勾选；改几处勾选后再回一次 `fix`，勾选不变 |
| S7 | 多页报告：`od:critic-hello` 带 `multiPage: true`；报告标「补充中」时照常发 `od:critic-hello` |
| S8 | `node scripts/selftest.mjs --integrity` 显示文件齐全；`qa-report.mjs` 全部通过 |

S1、S3–S8 可以在 skill 仓库内完成，不依赖 Octo。

结果（2026-12-24，1.1.0）：S1–S8 通过。`qa-report.mjs` 在单页样例报告上 67/67（改动前 56 项，新增 11 项），`selftest.mjs` 通过，文字对比度检查 0 处不达标；S7 的多页报告单独用假宿主页面核对，因为 `qa-report.mjs` 在两页的合并报告上会报错退出，改动前的版本也一样，不是本次引入的。S2 在开发版应用里验证，见 SPEC-DES-014 §7。

## 6. 变更记录

| 日期 | 变更 |
|---|---|
| 2026-12-22 | 草案 v1 |
| 2026-12-24 | v2：合入独立 review 意见——能否修改全部由 Octo 判断，报告只按回复显示；回执带 `message` 时直接显示；删去「筛选范围」（筛选条已去掉）；写全勾选条件与字段名；代码集中到新文件 `octo-fix.js`；补 SKILL.md 产物声明（§2.5）与发版步骤 |
| 2026-12-24 | v2.1：已实现。补「没有可勾选的问题时不显示」（§2.2）、`--out-dir` 说法统一（§2.5）、同步的文档（§3）；补验证结果（§5） |
