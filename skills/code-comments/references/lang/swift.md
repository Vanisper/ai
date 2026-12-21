# Swift（DocC）

## 注释符号与格式

- 文档注释优先使用三斜杠 `///`（也支持 `/** */` 块注释，项目内统一为 `///` 更符合 Swift 社区惯例）。
- DocC 原生支持 **Markdown 方言**：首段（第一段非空行）自动作为符号摘要（Abstract），空行后的后续段落与列表进入 Discussion 区域。
- 符号交叉引用使用双反引号 `` ``SymbolName`` ``；普通代码片段与标识符使用单反引号。

## 域模型映射

- **title 域** → 首段精简摘要（Abstract）
- **description 域** → 空行后的简短说明，或导语配合 Markdown 分点列表 / Callout（如 `- Note:`、`- Important:`、`- Warning:`、`- Precondition:`、`- Complexity:`）
- **signature 域** → DocC 列表字段：
  - 多参数使用 `- Parameters:` 配合缩进子项 `- name: 描述`；单参数可直接写 `- Parameter name: 描述`；
  - 返回值使用 `- Returns:`（每个符号最多写一条）；
  - 抛出错误使用 `- Throws:`（仅用于 `throws` 函数，每个符号最多写一条）。
- **example 域** → Discussion 中的 Markdown 围栏代码块（```` ```swift ````）

## 规范示例

```swift
/// 按权重将总量分配到目标项。
///
/// 分配规则：
/// - 权重为 0 的项自动跳过
/// - 末项承担余量，保证总量守恒
/// - 结果顺序与输入列表一致
///
/// - Parameters:
///   - total: 待分配总量，须大于或等于 0。
///   - items: 目标项列表，不能为空。
/// - Returns: 各目标项对应的分配结果。
/// - Throws: 当 `items` 为空或 `total < 0` 时抛出 ``DistributionError/invalidInput``。
public func distribute(total: Int, items: [Item]) throws -> [Int] {
    // ...
}
```

## 常见坑与收尾检查

- 在同一个符号注释中写多个 `- Returns:` 或多个 `- Throws:` 属于未定义行为，应合并为单条说明。
- 多参数块 `- Parameters:` 下的子项缩进不正确，会导致 Xcode Quick Help 与 DocC 无法识别参数列表。
- 误用 JSDoc / Javadoc 的 `@param` / `@return` / `@throws` 标签不会被 DocC 解析，必须使用 `- Parameter` / `- Parameters:` / `- Returns:` / `- Throws:`。
- 符号链接需用双反引号 `` ``MyType/method(_:)`` ``，单反引号仅渲染为等宽字体、不会生成跳转链接。

## 规范依据

- Swift.org — Writing Symbol Documentation in Your Source Files：<https://www.swift.org/documentation/docc/writing-symbol-documentation-in-your-source-files>
- Swift.org — Formatting Your Documentation Content：<https://www.swift.org/documentation/docc/formatting-your-documentation-content>
- 查证日期：2026-12
