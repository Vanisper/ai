# Java（Javadoc）

## 块注释与渲染机制

- 经典文档注释使用 `/** */` 并按 **HTML 语义**渲染：源码中的空行会被折叠，分段必须显式使用 `<p>`，列要点使用 `<ul>` / `<li>`（`<li>` 允许省略闭合标签，但 `<ul>` / `<ol>` 应完整闭合）。
- Javadoc 提取第一句作为类/方法索引表的概要（summary），首行应精简到一句话只说一件事，不把定位与多条例外挤在同一行；详情偏长或含多条规则时用 `<p>` 导语配 `<ul>` / `<li>` 分点展开。
- 涉及空引用契约时显式写 `{@code null}`，避免与空字符串或自然语言“空”混淆。
- **示例块选型**：
  - **JDK 18+**（JEP 413）：优先使用官方 `{@snippet}`（无需手动转义 `<`、`>`、`&`）；Java 调用代码标 `lang="java"`，纯输入输出映射或文本示意标 `lang="text"`；复杂示例可外置到 `snippet-files/` 实现编译校验。
  - **JDK 17 及以下**：使用 `<pre>{@code ...}</pre>` 呈现多行示例。
- **JDK 23+ Markdown 文档注释**（JEP 467）：支持以 `///` 编写 Markdown 风格 Javadoc，空行与标题规则同 Markdown；存量主流仍是 `/** */` + HTML，按项目 JDK 基线与既有风格统一，不混写。

## 域模型映射

- **title 域** → 首行精简概要句
- **description 域** → `<p>` 开启的简短说明，或 `<p>` 导语配合 `<ul>` / `<li>` 结构化分点
- **example / notes 域** → 经典 Javadoc 要求正文与内联示例位于块标签之前，使用 `{@snippet ...}`（JDK 18+）或 `<pre>{@code ...}</pre>`；需醒目区分示例与边界提示时可用 `<p><b>Examples:</b>` / `<p><b>Notes:</b>`
- **signature 域** → `@param`、`@return`、`@throws`（仅在方法确有显式或契约异常时按需声明）；辅以内联 `{@code ...}` 与交叉引用 `{@link ClassName#methodName}`

## 规范示例（JDK 18+）

```java
/**
 * 按权重把总量分配到目标项
 *
 * <p>分配规则：
 * <ul>
 *   <li>权重为 0 的项自动跳过</li>
 *   <li>末项承担余量，保证总量守恒</li>
 *   <li>结果顺序与输入列表一致</li>
 * </ul>
 *
 * <p><b>Examples:</b>
 * {@snippet lang="java" :
 * List<Integer> result = distribute(100, List.of(itemA, itemB));
 * }
 *
 * @param total 待分配总量，须为非负整数
 * @param items 目标项列表，不可为 {@code null} 或空列表
 * @return 各目标项对应的分配结果
 * @throws IllegalArgumentException 当 {@code items} 为 {@code null}、为空列表或 {@code total < 0} 时
 */
public List<Integer> distribute(int total, List<Item> items) {
    // ...
}
```

## 常见坑与工具链实测提示

- **中文无句号首行的摘要吞并坑**：Javadoc 标准 doclet 依赖句末句点切分首句摘要；当中文首行按精炼风格未加句号且紧跟 `<ul>` 或 `{@snippet}` 时，解析器可能把后续列表或代码片段一并吞进摘要表。应在首行与块级元素之间先用 `<p>` 导语分段。
- **空行折叠与列表失配**：仅靠空行或 `- ` 不会在经典 `/** */` 中生成段落与列表，必须使用 `<p>` 与 `<ul>` / `<li>`。
- **内联 `{@snippet}` 的闭合 `}` 缩进基准（JEP 413）**：标准 `javadoc` 以闭合 `}` 所在列作为基准剥离多行片段的公共前导缩进，**多行带缩进代码应让 `}` 独占一行并与期望左边界对齐**。
- **IDE 与格式化器提示（按所用工具链取舍，非语言硬性标准）**：
  - 在 JetBrains 系列 IDE 中，`<p><b>Examples:</b>` 换行后不留空行直接接 `{@snippet`（如上方示例），可避免 `JavadocBlankLines` 误报；对无额外缩进的单行短片段，若想消除部分 IDE 预览底部的多余空行，可将闭合 `}` 紧贴末行末尾，但须以项目实际 `javadoc` 渲染结果为准；
  - 若项目启用了 `google-java-format` 等会强制重排 Javadoc HTML 或插入空行的格式化器，可按项目约定仅关闭 Javadoc 自动重排，避免格式器与文档结构拉锯。

## 收尾检查

- 经典 `/** */` 分段是否使用 `<p>`、要点是否使用闭合的 `<ul>` / `<li>`，中文无句号首行后是否避免直接裸接 `<ul>` 或 `{@snippet}`？
- 空引用语义是否在正文与签名标签中均用 `{@code null}` 明确标示，示例代码是否按项目 JDK 版本选用 `{@snippet}` 或 `<pre>{@code ...}</pre>`？
- 枚举常量与复杂字段需要说明规则或示例时，是否已换行结构化展开而非挤在单行内？

## 规范依据

- Documentation Comment Specification for the Standard Doclet（Java 21）：<https://docs.oracle.com/en/java/javase/21/docs/specs/javadoc/doc-comment-spec.html>
- How to Write Doc Comments（Oracle 风格指南）：<https://www.oracle.com/technical-resources/articles/java/javadoc-tool.html>
- JEP 413 Code Snippets in Java API Documentation：<https://openjdk.org/jeps/413>
- JEP 467 Markdown Documentation Comments：<https://openjdk.org/jeps/467>
- 查证日期：2026-12
