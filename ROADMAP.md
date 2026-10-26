# Product direction and roadmap · 2026-10-26

English | [简体中文](#中文路线)

This public roadmap describes the AI2figma Web pre-release track `v0.5.0-alpha.1`. It is a direction, not a date or compatibility promise. Runnable code and the `ai2figma-web` Skill are in the [private source repository](https://github.com/Nixz0824/AI2figma-source/tree/v0.5.0-alpha.1).

## Current product route

AI2figma Web is a browser workflow for working from a real reference in Figma Web. An Agent uses ego lite to work within an authorized Figma page or root; local capture and review tools check fresh native exports and record specific findings. A correction is made in the actual Figma document, followed by another capture and review.

The Web route needs an Agent, ego lite, a signed-in Figma Web session, and Node.js 24 or newer for the local tools. It does not use the Figma Desktop plugin or Bridge. The earlier Desktop plugin + MCP route remains a separate, preserved path; see the [v0.4.10 legacy README](README-legacy.md).

## Near-term product work

1. Define how a task’s quality goal and allowed substitutions are recorded, how findings become proposed bounded corrections, and how the user makes the final decision.
2. Close the review loop with a clear delivery summary that separates what changed, what was checked, unresolved differences, and what still needs human review.
3. Improve whole-page reference quality across text, type size, icons, spacing, section placement, and visual effects. Icon centering is one example of a broader quality problem, not the entire scope.
4. Validate the policy and workflow on additional authorized references while reporting adaptation, strict source fidelity, native editability, and human acceptance separately.
5. Expand input and browser-environment coverage after the quality and decision path is clear.

There is no published completion date. A bounded native edit or a clean pixel comparison on one example does not establish overall design quality.

## Outcome boundaries

- A canary that can be edited and restored supports only that bounded L1 probe. It does not establish L2 content-responsive Auto Layout or L3 reusable components and design tokens.
- A review state such as `WAITING_FOR_USER_CHECK` means that a person still needs to review the actual Figma result. It is not a human acceptance record.
- A receipt can establish the identity of captured PNG bytes. It does not, by itself, establish source provenance, editable structure, visual fidelity, or user acceptance.
- Allowed font-family substitutions and equivalent icons do not waive visible text, numbers, states, layout, or disclosure of unresolved differences.

The latest scoped numbers and current verification are in [METRICS](METRICS.md#ai2figma-web-alpha-evidence-2026-10-26). Complete v0.4.10 and earlier roadmap text is preserved byte-for-byte in the [legacy roadmap archive](ROADMAP-legacy-2026-10-21.md) (SHA-256: `D6920E808CD806A14F22E57086330581EA37D61D27B7C2028418C61DA3A04C05`).

## Release and source access

`v0.5.0-alpha.1` is a pre-release track for functional-alpha evaluation. The public `AI2figma` repository contains documentation and self-owned showcase assets only. Access to the private source repository is required to use the package and Skill.

---

## 中文路线

本公开路线图描述 AI2figma Web `v0.5.0-alpha.1` 预发布路线，是方向说明，不承诺日期或兼容性。可运行代码和 `ai2figma-web` Skill 位于[私有源码仓库](https://github.com/Nixz0824/AI2figma-source/tree/v0.5.0-alpha.1)。

### 当前产品路线

AI2figma Web 是基于真实参考、在 Figma Web 中操作的浏览器工作流。Agent 通过 ego lite 在已授权的 Figma 页面或根节点上工作；本地 capture 和 review 工具检查最新的原生导出并记录具体差异。修改在实际 Figma 文档中完成，之后重新捕获和复核。

Web 路线需要 Agent、ego lite、已登录的 Figma Web，以及运行本地工具的 Node.js 24 或更新版本。不使用 Figma Desktop 插件或 Bridge。旧版 Desktop 插件 + MCP 路线作为独立路径保留，详见 [v0.4.10 历史 README](README.zh-CN-legacy.md)。

### 近期产品工作

1. 明确记录任务的质量目标和允许替代项、如何将 findings 转为有界修改建议，以及用户如何做最终决定。
2. 补齐复核闭环，以简短交付摘要分别说明修改内容、已检查证据、未解决差异和仍需人工复核的部分。
3. 提升整页参考还原质量，覆盖文字、字号、图标、间距、分区位置和视觉效果。图标居中只是更广泛质量问题的一个例子，并非全部范围。
4. 在更多获授权的参考输入上验证政策与流程，并分别报告适配结果、严格源码保真、原生可编辑性和人类接受。
5. 质量标准与决策流程清楚后，再扩大输入和浏览器环境覆盖。

目前没有发布日期承诺。单个样例可编辑并恢复，或像素比较干净，都不能证明整体设计质量。

### 结果边界

- Canary 可编辑并恢复只支持这一有界 L1 探针，不证明 L2 内容变化时 Auto Layout 仍能适配，也不证明 L3 可复用组件和设计 token。
- `WAITING_FOR_USER_CHECK` 等 review 状态表示仍需有人复核实际 Figma 结果，不代表人类验收记录。
- Receipt 可以证明捕获 PNG 字节身份；单靠它不能证明来源身份、可编辑结构、视觉保真或用户接受。
- 允许字体族替代和等义图标，不代表可以改变可见文案、数字、状态和布局，也不能省略未解决差异的说明。

最新有界数据和当前验证见[指标](METRICS.zh-CN.md#ai2figma-web-alpha-evidence-2026-10-26)。v0.4.10 及更早的完整旧版路线图逐字节保存在[路线图历史归档](ROADMAP-legacy-2026-10-21.md)（SHA-256：`D6920E808CD806A14F22E57086330581EA37D61D27B7C2028418C61DA3A04C05`）。

### 发布与源码访问

`v0.5.0-alpha.1` 是用于功能 Alpha 评估的预发布路线。公开 `AI2figma` 仓库只包含文档和自有展示素材。使用可执行包和 Skill 需要访问私有源码仓库。