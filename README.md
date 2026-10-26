# AI2figma Web

English | [简体中文](README.zh-CN.md)

> **v0.5.0-alpha.1 · Functional alpha**

<p align="center"><img src="./assets/readme/web-hero-en.svg" width="100%" alt="AI2figma Web pairs an Agent with Figma Web to guide a focused edit and review the actual canvas."></p>

**Turn a real interface reference into editable Figma work.** AI2figma Web works with a compatible Agent, ego lite, and the Figma Web session you already use. It helps locate concrete differences, make a scoped change to native layers, and export the actual canvas for review. A person still reviews the Figma result.

This public repository is a documentation showcase with self-owned demo images; it is not an installable application and does not contain the runnable source package or Skill. The Skill is repository-local guidance for a compatible Agent, not a separate Agent app or a globally installed package. The source repository requires access.

## See the review loop

<p align="center"><img src="./assets/readme/web-evidence-loop-en.svg" width="100%" alt="A real reference becomes editable Figma layers; an Agent makes a scoped change and checks a fresh export."></p>

The browser route uses an Agent, ego lite, Figma Web, and local capture/review tools. The Agent works in an authorized Figma page. The tools compare a fresh native export with the supplied reference and record concrete findings; the Agent can make a reviewed correction and capture again. Human review remains part of the process.

## What the alpha has shown

| Evidence | Observed result |
| --- | --- |
| Real interface references | Two separate product-interface examples completed bounded functional-alpha loops. |
| Declared edit areas | Both examples recorded zero observed export changes outside their predeclared edit areas. |
| Native text restoration | Two specified text edit-and-restore checks produced Figma PNG exports byte-for-byte identical to their baselines. |
| Canonical source tests | 3,622 passed · 1 existing skip · 0 failed (3,623 total · 492 suites). |

These are scoped examples, not a success rate, fidelity percentage, benchmark, or promise about arbitrary designs.

## A small, self-owned example

<p align="center">
  <a href="./assets/readme/web-canary-before.png"><img src="./assets/readme/web-canary-before.png" width="32%" alt="Native Figma export of a self-owned minimal demo before a text edit."></a>
  <a href="./assets/readme/web-canary-edited.png"><img src="./assets/readme/web-canary-edited.png" width="32%" alt="Native Figma export of the same demo after a small text edit."></a>
  <a href="./assets/readme/web-canary-restored.png"><img src="./assets/readme/web-canary-restored.png" width="32%" alt="Native Figma export after restoring the original text."></a>
</p>

These direct Figma exports come from a 360 × 220 minimal demo made for this check. They are not a customer design or a third-party screenshot.

## How to try it

Request access to the [private source repository](https://github.com/Nixz0824/AI2figma-source) and use Node.js 24 or newer. In that checkout, follow the [AI2figma Web Skill](https://github.com/Nixz0824/AI2figma-source/blob/v0.5.0-alpha.1/skills/ai2figma-web/SKILL.md) and [quickstart](https://github.com/Nixz0824/AI2figma-source/blob/v0.5.0-alpha.1/skills/ai2figma-web/references/quickstart.md). For live work, sign in to Figma Web through ego lite and use a real reference with an authorized target page or root. The browser route does not need the older Desktop plugin or Bridge.

Offline review can inspect local images and receipts without a browser session, but it cannot prove image source, native editability, or human acceptance.

## Current limits

- The evidence covers two bounded product-interface examples and one self-owned minimal demo. It does not establish a general success rate or production reliability.
- The demonstrated edits are small, scoped changes to native layers, including text and shape edits with restoration. Layout resilience as content changes (L2), reusable components and design tokens (L3), and arbitrary screenshot fidelity have not been established.
- A substitute font family or equivalent icon may be used when needed; copy, numbers, visible states, and main layout still need to be preserved, and unresolved differences disclosed.
- Small text, soft shadows, and long embedded base64 content remain unresolved or unverified in the examples. A low pixel-error score cannot override a content mismatch.
- Some review results still need a person's check. A diagnostic state is not source verification or human acceptance; review the actual Figma document before accepting it.
- The evidence does not establish speedup, production stability, or a general claim that every layer, font, shadow, or layout matches its reference.

<details>
<summary>Expanded measurements, review states, and setup evidence</summary>

### Product-interface examples

- Jeecg: 3,197 changed pixels were inside four predeclared regions; zero were outside.
- Hoppscotch: 44,110 exact RGBA changes were inside the predeclared QA, title, and gutter masks; zero were outside, and alpha was unchanged.
- These observations describe the declared scopes only. The Jeecg and Hoppscotch screenshots are not published here.

### Self-owned minimal demo

- The 360 × 220 demo is a direct 1× Figma PNG export. Its text changed from `Editable text` to `Editable text!`. After one Backspace, Figma Find read back `Editable text`.
- Baseline and restored PNGs are 4,296 bytes and byte-identical, SHA-256 `826a788391e5ce165ccee6a51e0072431beaa19295bd65167f3d09b08d42d1e2`. The edited PNG is 4,399 bytes, SHA-256 `48375b6e6c9af1b29232a7a50a3de3c140032585069d5e23689f3bdde164161c`.
- The edited-state review reported one observed `CONTENT_MISMATCH` and `WAITING_FOR_REPAIR` despite pixel V1 being `MATCH`. After restoration it returned `WAITING_FOR_USER_CHECK` with zero findings, content `OBSERVED_MATCH`, and V1 `MATCH`; glyph measurement remained `NOT_COMPARABLE`. This is diagnostic evidence, not user acceptance or a general fidelity score.
- The source SVG's `font-weight=600` versus Figma's Text UI `Bold` mapping difference is recorded; full source-style fidelity is not claimed.

### Review status and verification

- B1 reviews for the two product examples remain `WAITING_FOR_USER_CHECK`. One reports 15 of 16 caller-observed copy matches; the remaining long response payload is `UNVERIFIED`, and earlier text reconstructions were disqualified. Several small labels remain readable and unobstructed but look smaller or lighter than their references; one source shadow was not reproduced.
- The canonical Node 24 `npm run verify` gate passed before this documentation-only update: 3,623 tests, 3,622 passed, 1 existing skip, 0 failed, across 492 suites. The test-runner phase took 113,689 ms; that is test time, not design-generation time. This is local source verification, not GitHub CI or a design-fidelity result.
- The repo-local Skill passed `quick_validate`, its affected documentation tests (8/8), and the `STATIC_UI_SVG` profile. An isolated `npm ci` installed 28 locked packages without changing the lockfile; the first build succeeded.

</details>

## Earlier route and records

The Figma Desktop plugin and MCP route remains available as a separate path. The previous public README snapshots remain byte-for-byte preserved in [English](README-legacy.md) (SHA-256: `CEBC6B3D0555D36262FBA7C85B36BCFFC134C66BFB0A294B2794A92A0D7625FB`) and [中文](README.zh-CN-legacy.md) (SHA-256: `4C4FA678AA35FC351CE210C8D3EEBA8BE66B86625A1AAD37404F0F2F3C4CF951`). These v0.4.10-era docs predate the Web alpha and are not claimed to be the exact README files from that release tag. Existing historical metrics and charts are retained.

See the [alpha evidence and historical metrics](METRICS.md#ai2figma-web-alpha-evidence-2026-10-26), the [current roadmap](ROADMAP.md), and the [evaluation license](LICENSE).
