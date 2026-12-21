# TypeScript / JavaScript（JSDoc / TSDoc）

## 块注释与域布局

- 块注释使用 `/** */`；文件首个导出符号需单独编写 JSDoc，避免文件头说明被工具误挂到第一个导出。
- 按 [structure-and-style.md](../structure-and-style.md) 的域模型组织（首行精简定位 → 详情克制或分点分项 → 签名契约区 → 按需示例），**域之间空一行**。
- VS Code hover 与 TypeDoc 按 Markdown 渲染块注释，相邻行会被折成同一段落、空行分段：
  - 首行定位与后续正文、分点列表、签名标签区之间必须保留空行；
  - 若项目偏好用 Markdown 标题语法（如顶层符号 `#`、成员 `##` / `###`）强化层级，属可选视觉强化，项目内一致即可；
  - constructor parameter properties 与 `interface` / `type` 字段的注释直接下沉到对应成员上，不堆在类或接口主注释中。

## 规范示例

标准形态（首行精简、详情分点、签名清晰、按需示例）：

```ts
/**
 * 按权重分配数量到目标项
 *
 * 分配规则：
 * - 权重为 0 的项自动跳过
 * - 末项承担余量，保证总量守恒
 * - 结果顺序与输入列表一致
 *
 * @param total 待分配总量
 * @param items 目标项数组
 * @returns 各目标项对应的分配结果
 *
 * @example
 * ```ts
 * distribute(100, [
 *   { id: 'A', weight: 3 },
 *   { id: 'B', weight: 7 },
 * ])
 * ```
 */
export function distribute(total: number, items: Item[]): number[] {
  // ...
}
```

面向使用者的公共组件或外部库 API，可按需使用链接、`***` 分隔线等 Markdown 元素增强 hover 可读性。

## 标签选择（按四层裁决）

1. **规范依据**：
   - JSDoc 与 TSDoc 是两套独立标准：`@description`、`@default`、`@fires` 属 JSDoc；`@remarks`、`@defaultValue` 属 TSDoc（TSDoc 将标签分为 core / extended / discretionary 三级）。
   - `@param`、`@returns`、`@example`、`@throws`、`@see`、`@deprecated` 在两套标准中通用（仅在确需声明对应契约时按需使用，不强凑空标签）。
2. **工具链实际行为**：
   - 经典 `jsdoc` CLI 无独立 summary 字段，会把 `@description` 内容整体赋给 doclet 的 `description` 字段，**覆盖首行摘要与前置正文**；VS Code hover 与 TypeDoc 则同时渲染两者。
   - `@default` 按代码字面量处理（`jsdoc` 可自动探测简单字面量）；`@defaultValue` 按 Markdown 渲染（TypeDoc 首选）。
3. **项目现状**：
   - `@description` 与 `@remarks` 同属补充说明，同一仓库只选一套，不混用；
   - 使用 TypeDoc / API Extractor 的项目优先 TSDoc 标签；使用经典 `jsdoc` CLI 生成站点的项目避开 `@description` 覆盖陷阱并使用 `@default`。
4. **默认偏好（项目无既定约定时）**：
   - 详情可直接写在空行后的正文或分点列表，或在纯 VS Code hover 场景按项目习惯统一选用 `@description` / `@remarks`；默认值以代码签名为准，仅在不直观时补标签。

## Vue / React 差异

- **Vue**：模板中悬停组件标签显示的组件级说明属于 `vue-language-tools` 的实验特性（`vue.hover.rich`），不宜将文档可读性绑死在该开关上。面向调用方的可靠契约载体是写在 `defineProps` 接口成员上的属性级 JSDoc；`<script setup>` 顶部可用多行 `//` 局域头面向维护者说明组件职责。
- **React**：Props 约束下沉到 `interface` / `type` 成员注释，回调写明触发时机与参数含义，自定义 Hook 的块注释写清输入约束、返回值与副作用生命周期。

## 常见坑与收尾检查

- 首导出符号未独立写 JSDoc，导致文件顶部说明误挂到导出函数或组件上。
- 同一项目混用 `@description` 与 `@remarks`，或在使用经典 `jsdoc` CLI 时因 `@description` 吞掉首行摘要。
- TypeScript 构造器参数属性说明全部堆在类顶层主注释，而非下沉到对应参数属性。

## 规范依据

- JSDoc 标签参考：<https://jsdoc.app>
- TSDoc 标准：<https://tsdoc.org>
- `vue-language-tools` rich hover：<https://github.com/vuejs/language-tools/pull/5881>
- 实测说明：`jsdoc` 4.0.5 中带 `@description` 的 doclet 会仅保留该标签内容并覆盖首行与正文；若与新版本行为有异，以项目实测为准。
- 查证日期：2026-12
