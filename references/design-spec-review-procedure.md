# 跨端设计规范季度复核流程（/design-spec-review 派发细则）

> 由 `/design-spec-review` command 模板引用；复核对象路径清单与只读约束以命令模板为准，本文件承载步骤、镜像对账清单、报告格式与禁止项。

## 说明

一致性校验（`design-spec/scripts/check-design-spec.py`）由实施会话按哲学层 §维护说明 执行；本复核**只读**，不执行脚本，不得声称跑过校验。
**复核轮只读**：子代理复核轮禁止调用 edit/write/shell，只输出报告。

## 步骤

1. 读哲学层「维护说明 · 变更日志」，确定上次复核日期与本次复核类型（季度 / 半年 / 触发式）
2. 联网核查 Apple HIG（developer.apple.com/design）与 Material 3（m3.material.io）自上次复核后的设计语言变更；同时复核 §自适应布局 的断点 / 尺寸类 / 浏览器基线（MDN Baseline + developer.android.com/develop/ui/compose/layouts/adaptive）；并复核 §形态与共存 的键盘避让 / 折叠姿态 / hover 基线（依据源：Android insets+foldables、Apple keyboard layout guide、MDN Baseline）；并复核 §国际化与 RTL 的基线（逻辑属性与方向选择器、方向 API（supportsRtl / semanticContentAttribute / Directionality / EdgeInsetsDirectional）、双向文本与本地化格式（bdi / Intl.PluralRules），依据源：MDN Baseline、developer.android.com、developer.apple.com、api.flutter.dev）；并复核 §交互规范 · 性能预算 的基线（CWV 三指标阈值与 field/lab 口径，依据源：web.dev/articles/vitals、Chrome CrUX）；并复核 §交互规范 · 表单与校验 的基线（WCAG Understanding 3.3.1–3.3.4，依据源：W3C WCAG 2.2 Quick Reference、HIG text fields）
3. 联网核查当年新增流行 UI 风格，判断是否应入俗套表
4. 对照现有条目，输出差异清单；**镜像对账（必做）**——以台账「机械守护 = 无 / 仅 info」的语义面为准，逐条读 `app-design` / `frontend-design` 的镜像小节与自检行：§加载分层 L1（#7）、skills 内 §章节引用（#9）、§无障碍基线 逐平台落点（#12）、生成式 AI 基线（#15）、§自适应布局（#16）、§形态与共存（#17）、§国际化与 RTL（#18）；并核 `constants.js` 的 `DEVICES` / `SIZE_CLASSES` / `resolveSizeClass` 与哲学层 §自适应布局 的断点、尺寸类归并口径（XL 并入 large）、折叠尺寸是否一致（`references/adaptive-layout.md` 只写类名不复制断点，故数值比对一律以 `constants.js` ↔ 哲学层为准）。**不得只 grep L1 路由**（2026-10-26 审计已证「L1 有路由 ≠ 镜像有条」；见 `docs/review/design-spec-mirror-audit-20261026.md`）
5. **不直接修改任何文件**，输出复核报告交人工终审

## 报告格式（固定六段）

一致性校验：<由实施会话按哲学层 §维护说明 回填 rc 与失败项>；镜像对账：<逐面结论，面清单见步骤 4>
平台规则变更：<有/无，逐条列>
俗套表建议新增：<条目 + 理由>
俗套表建议移除：<条目 + 理由>
建议版本号：<x.y.z + 兼容性标注>
无障碍基线：<哲学层全部登记 SC 号（以哲学层 §无障碍基线 表的登记数为准）的平台落点是否齐全 / 有无该升 AA 的 AAA 项 / WCAG 版本号是否与基线一致>

报告须附「上一轮报告路径 + 已核销/未处理项」。

## 禁止

不改任何文件；不自动应用建议；复核结论须人工终审后另行实施。
