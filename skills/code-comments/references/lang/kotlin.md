# Kotlin（KDoc）

## 注释符号与格式

- KDoc 使用 `/** */`，但**原生按 Markdown 渲染**：相邻行折成同一段、空行分段，标题、列表与代码块直接使用 Markdown 语法（与 Javadoc 的 HTML 语法完全不同）。
- 首段作为 Dokka 文档列表页的摘要，应精简到一句话交代核心定位；规则或边界较多时在空行后用 Markdown 列表结构化展开。
- 文档生成工具为 Dokka。

## 标签与语言特性

- `@param`、`@return`、`@throws` / `@exception`（仅在确需声明抛错契约时使用）、`@see`、`@since` 常规使用。
- `@property`：主构造器属性的说明写在**类的 KDoc** 中（主构造器参数位置不宜单独挂冗长块注释）；类体内部声明的属性则直接把 KDoc 下沉到属性本身。
- `@constructor`：说明主构造器契约；`@receiver`：说明扩展函数的接收者。
- `@sample`：引用真实可编译函数作为示例，由工具校验符号存在性、防止示例过期，优先于大段内联代码。
- **无 `@deprecated` 文档标签**：弃用一律使用 `@Deprecated` 注解表达（可附带 `ReplaceWith` 支持自动迁移）。

## 域模型映射

- **title 域** → 首行精简摘要
- **description 域** → 空行后的简短说明，或导语配合 Markdown 分点列表
- **signature 域** → `@param` / `@return` / `@throws`；主构造器属性通过 `@property` 登记
- **example 域** → `@sample`（优先）或 Markdown 围栏代码块

## 规范示例

```kotlin
/**
 * 按权重把 [total] 分配到 [items]
 *
 * 分配规则：
 * - 权重为 0 的项自动跳过
 * - 末项承担余量，保证总量守恒
 * - 结果顺序与输入列表一致
 *
 * @param total 待分配总量
 * @param items 目标项列表
 * @return 各目标项对应的分配结果
 * @throws IllegalArgumentException 当 [items] 为空时
 * @sample com.example.samples.distributeSample
 */
fun distribute(total: Int, items: List<Item>): List<Int> {
    // ...
}
```

## 常见坑与收尾检查

- **严禁混入 Javadoc HTML 标签**：不要在 `.kt` 的 KDoc 中写 `<p>`、`<ul>` 或 `{@code}`，应直接使用空行、Markdown 列表与反引号。
- 在 KDoc 中误写 `@deprecated` 标签不会被 Dokka 或 IDE 识别为弃用，必须使用 `@Deprecated` 注解。
- `[identifier]` 方括号在 KDoc 中表示符号交叉引用，不要与普通 Markdown 链接语法混用导致断链。

## 规范依据

- Document Kotlin code: KDoc：<https://kotlinlang.org/docs/kotlin-doc.html>
- Dokka：<https://kotlinlang.org/docs/dokka-introduction.html>
- 查证日期：2026-12
