# 提交信息规范

编写 commit message 时查阅本文件。核心原则是**把通用基线与项目特化配置严格分层**，不把特定工具链的局部约束误当作放之四海而皆准的铁律。

## 一、通用基线（默认按此执行）

提交头遵循 Conventional Commits 基本结构：

```text
<type>[optional scope]: <subject>
```

破坏性变更可在冒号前附加 `!`：

```text
<type>[optional scope]!: <subject>
```

基线要求：

- **`type` 与可选 `scope` 一律使用英文**：二者常参与自动化检索、Changelog 生成或 lint 校验，使用英文可保持枚举稳定，避免近义中文词漂移。
- **常用 `type`**：`feat`、`fix`、`docs`、`style`、`refactor`、`perf`、`test`、`build`、`ci`、`chore`。
- **`subject` 语言跟随项目**：遵循项目既定约定；无明确约定时，跟随仓库主要文档、注释与既有提交历史的主流语言（中文仓库用简体中文，英文仓库用英文）。
- **准确表达意图**：一次提交表达一个清晰变更意图，用具体动词（如 `新增`、`修复`、`重构`、`移除`、`校准`）避免 `更新代码`、`调整一下` 等空洞表述；跨模块无准确 `scope` 时直接省略括号。
- **尊重用户原文**：用户已提供完整提交信息时，直接按原文提交，不擅自二次改写。
- **严禁 AI 联合署名**：绝不追加 `Co-authored-by`、`Signed-off-by` 等任何 AI 工具或模型署名尾注。

## 二、项目配置覆盖（先查配置，无配置则止步于基线）

72 字符长度限制、emoji 前缀以及 `init`、`types`、`examples` 等扩展 `type` **不属于通用基线**。动手前先核查仓库根部是否存在 `commitlint` / `cz-git` 配置或 git hook（如 husky、lefthook）：

- **存在项目配置时**：以项目配置的 `type` 白名单、长度限制与格式为准。
- **关于 emoji**：项目未使用 emoji 风格则保持无 emoji；若项目已采用，先检查 git hook 是否会在提交阶段自动按 `type` 补挂——**查不清就不要手动添加**，避免出现双 emoji 或与项目映射冲突。

## 三、Body 与 Footer

简单、标题已说透的提交无需强加正文；需要补充背景、权衡或关联追踪时再写 Body 与 Footer：

- Header 与 Body 之间空一行。
- **Body** 写“为什么这样改”和“关键影响”，不逐行复述 Diff；可用 `-` 分点保持易读。
- **Footer** 常见写法：
  - `BREAKING CHANGE: <影响说明与迁移指引>`
  - `Closes #123` / `Fixes #123`
  - `Refs: <关联文档或提交>`

### `!` 与 `BREAKING CHANGE:` 的选择

- 破坏点能在标题一句话说清时，用 `<type>(<scope>)!: <subject>`；
- 需要展开影响范围或迁移步骤时，在 Footer 写 `BREAKING CHANGE:`；
- 二者也可组合使用。
