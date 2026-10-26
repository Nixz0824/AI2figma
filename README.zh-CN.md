# AI2figma Web

[English](README.md) | 简体中文

> **v0.5.0-alpha.1 · 功能 Alpha**

<p align="center"><img src="./assets/readme/web-hero-zh.svg" width="100%" alt="AI2figma Web 将 Agent 与 Figma Web 工作流结合，支持有限修改并复核真实画布。"></p>

**把真实界面参考变成可编辑的 Figma 设计。** AI2figma Web 配合兼容的 Agent、ego lite 和你已登录的 Figma Web 会话使用。它帮助定位具体差异，在原生图层上执行范围明确的修改，再导出实际画布供复核。实际结果仍需由人检查。

本公开仓库是文档展示页，包含自有演示图片；它不是可安装的应用，也不含可运行源码包或 Skill。Skill 是供兼容 Agent 使用的仓库内指引，不是独立 Agent 应用，也不会全局安装。源码仓库需要访问权限。

## 查看复核流程

<p align="center"><img src="./assets/readme/web-evidence-loop-zh.svg" width="100%" alt="真实参考转为可编辑 Figma 图层；Agent 执行有界修改，再检查新的导出图。"></p>

浏览器路线使用 Agent、ego lite、Figma Web 和本地 capture/review 工具。Agent 在获得授权的 Figma 页面内工作；工具将最新原生导出与真实参考比较并记录具体差异。之后 Agent 可以进行已复核的修改并再次捕获。整个过程仍需人工复核。

## Alpha 已展示的结果

| 证据 | 观察结果 |
| --- | --- |
| 真实界面参考 | 两个不同的产品界面案例完成了有界的功能 Alpha 闭环。 |
| 声明修改区域 | 两个案例的导出图均未观察到声明区域以外的变化。 |
| 原生文字恢复 | 两个指定的文字修改与恢复检查中，Figma PNG 导出均与基线逐字节一致。 |
| Canonical 源码测试 | 3,622 项通过 · 1 项既有 skip · 0 失败（共 3,623 项 · 492 个套件）。 |

这些是固定范围内的案例，不代表总体成功率、保真百分比、benchmark，也不承诺任意设计都能达到相同结果。

## 一个自有最小演示

<p align="center">
  <a href="./assets/readme/web-canary-before.png"><img src="./assets/readme/web-canary-before.png" width="32%" alt="自有最小演示在文字修改前的 Figma 原生导出。"></a>
  <a href="./assets/readme/web-canary-edited.png"><img src="./assets/readme/web-canary-edited.png" width="32%" alt="同一演示文字小幅修改后的 Figma 原生导出。"></a>
  <a href="./assets/readme/web-canary-restored.png"><img src="./assets/readme/web-canary-restored.png" width="32%" alt="文字恢复后的 Figma 原生导出。"></a>
</p>

这些 Figma 直接导出图来自一个用于本次验证的自有 360 × 220 最小演示，不是客户设计或第三方截图。

## 如何体验

申请访问[私有源码仓库](https://github.com/Nixz0824/AI2figma-source)，并使用 Node.js 24 或更新版本。在该 checkout 中阅读 [AI2figma Web Skill](https://github.com/Nixz0824/AI2figma-source/blob/v0.5.0-alpha.1/skills/ai2figma-web/SKILL.md) 与 [quickstart](https://github.com/Nixz0824/AI2figma-source/blob/v0.5.0-alpha.1/skills/ai2figma-web/references/quickstart.md)。进行实时操作时，通过 ego lite 登录 Figma Web，并使用真实参考与已授权的目标页面或根节点。这条浏览器路线不需要旧版桌面插件或 Bridge。

离线 review 可以在没有浏览器会话时检查本地图片和 receipt，但不能证明图片来源、原生可编辑性或人类接受。

## 当前边界

- 证据覆盖两个有界产品界面案例和一个自有最小演示，不代表整体成功率或生产稳定性。
- 当前证据包括原生图层上的有界文字/形状修改与恢复。内容变化时的布局适配（L2）、可复用组件与设计 token（L3）以及任意截图保真均未得到证明。
- 必要时可以替代字体族或使用等义图标；仍需保留文案、数字、可见状态和主要布局，并披露未解决差异。
- 当前案例中的小号文字、柔和阴影和长 base64 内容仍未解决或核验。像素误差低不能推翻内容不匹配。
- 部分复核结果仍需人工检查。诊断状态不等于来源验证或人类接受；接受前请复核实际 Figma 文档。
- 当前证据不能证明提速、生产稳定性，也不能说明所有图层、字体、阴影或布局都与参考一致。

<details>
<summary>测量细节、复核状态与安装验证</summary>

### 两个产品界面案例

- Jeecg：3,197 个变化像素位于 4 个预先声明的区域内，区域外为 0。
- Hoppscotch：44,110 个精确 RGBA 变化位于预先声明的 QA、标题和边距 mask 内，区域外为 0，alpha 未变。
- 这些观察仅描述声明的范围。此处不公开 Jeecg 和 Hoppscotch 截图。

### 自有最小演示

- 360 × 220 演示是直接导出的 1× Figma PNG。节点文字从 `Editable text` 改为 `Editable text!`。派发一次 Backspace 后，Figma Find 再次读到了 `Editable text`。
- 基线与恢复 PNG 均为 4,296 字节且逐字节一致，SHA-256 为 `826a788391e5ce165ccee6a51e0072431beaa19295bd65167f3d09b08d42d1e2`。修改后 PNG 为 4,399 字节，SHA-256 为 `48375b6e6c9af1b29232a7a50a3de3c140032585069d5e23689f3bdde164161c`。
- 修改态 review 报告一条观察到的 `CONTENT_MISMATCH`，状态为 `WAITING_FOR_REPAIR`，即使像素 V1 为 `MATCH`。恢复态返回 `WAITING_FOR_USER_CHECK`，0 findings、内容 `OBSERVED_MATCH`、V1 `MATCH`；glyph 测量仍为 `NOT_COMPARABLE`。这属于诊断证据，不代表用户接受或通用保真分数。
- 来源 SVG 的 `font-weight=600` 与 Figma 文字属性面板中的 `Bold` 映射差异仍有记录；不声称完整复现来源样式。

### 复核状态与验证

- 两个产品案例的 B1 review 仍是 `WAITING_FOR_USER_CHECK`。其中一例有 15/16 项 caller-observed 文案匹配；剩余长响应 payload 仍为 `UNVERIFIED`，早期文字重建已被否决。部分小字号标签仍清晰且无遮挡，但看起来略小或偏淡；一个来源阴影尚未复现。
- 本次纯文档更新前，Node 24 下的 canonical `npm run verify` 门禁通过：3,623 项测试中 3,622 通过、1 项既有 skip、0 失败，共 492 个套件。测试运行器阶段耗时 113,689 毫秒；这不是设计生成耗时。这是本地源码验证，不是 GitHub CI，也不是设计保真结果。
- 仓库内 Skill 通过 `quick_validate`、受影响的 Skill 文档测试（8/8）和 `STATIC_UI_SVG` profile。隔离 `npm ci` 安装 28 个锁定依赖且未改变 lockfile；首次 build 成功。

</details>

## 原有路线与记录

Figma Desktop 插件 + MCP 路线作为独立路径保留。此前公开 README 快照逐字节保存在[英文版](README-legacy.md)（SHA-256：`CEBC6B3D0555D36262FBA7C85B36BCFFC134C66BFB0A294B2794A92A0D7625FB`）和[中文版](README.zh-CN-legacy.md)（SHA-256：`4C4FA678AA35FC351CE210C8D3EEBA8BE66B86625A1AAD37404F0F2F3C4CF951`）。这些 v0.4.10 时期的文档早于 Web Alpha，不声称是该 release tag 上的精确 README。本仓库原有的历史指标与图表也继续保留。

参阅[Alpha 证据与历史指标](METRICS.zh-CN.md#ai2figma-web-alpha-evidence-2026-10-26)、[当前路线图](ROADMAP.md)和[评估许可](LICENSE)。
