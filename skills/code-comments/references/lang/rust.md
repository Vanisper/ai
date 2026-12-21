# Rust（rustdoc）

## 注释符号与格式

- 条目级文档注释使用 `///`（不使用 `//`）；模块与 crate 级文档注释使用 `//!`。
- rustdoc 原生按 **Markdown** 渲染：相邻行折为同一段，空行分段，多条规则与约束直接用 Markdown 列表结构化展示。
- 文档中的代码示例会被 `cargo test` 作为 **doctest** 编译并执行，写出来的示例必须真实可跑通（纯伪代码或仅编译检查需显式标 `ignore` / `no_run`）。

## 域模型映射与标准小节

rustdoc 惯例用「首段摘要 + 结构化说明 + 标准 `#` 小节」组织文档，不再额外用 `#` 给首行标题加标题语法：

- **title 域** → 首段精简一句话摘要（rustdoc 以首段作为文档索引页概要）
- **description 域** → 摘要后空行另起的简短说明或分点列表
- **signature 域** → 标准小节说明契约与安全边界（参数与返回值惯例融入正文，不使用 `@tag`）：
  - `# Errors`：返回 `Result` 时哪些场景返回 `Err`
  - `# Panics`：哪些输入或状态会触发 panic
  - `# Safety`：`unsafe` 函数或 trait 的调用方安全前提
- **example 域** → `# Examples` 小节（可附加 `# Note` / `# Warning`）

## 规范示例

```rust
/// 按权重把 `total` 分配到 `items`
///
/// 分配规则：
/// - 权重为 0 的项自动跳过
/// - 末项承担余量，保证总量守恒
/// - 结果顺序与输入列表一致
///
/// # Panics
///
/// 当 `items` 为空时触发 panic。
///
/// # Examples
///
/// ```
/// let items = vec![Item { weight: 3 }, Item { weight: 7 }];
/// let result = distribute(100, &items);
/// assert_eq!(result, vec![30, 70]);
/// ```
pub fn distribute(total: u32, items: &[Item]) -> Vec<u32> {
    // ...
}
```

## 常见坑与收尾检查

- 条目文档误写为 `//`，或模块文档误写为 `///` 而非 `//!`。
- 返回 `Result`、可能 panic 或标记 `unsafe` 的公开 API 漏写 `# Errors` / `# Panics` / `# Safety` 小节，或误套 `@param` / `@throws` 等非 rustdoc 标签。
- `# Examples` 中的代码块未随签名变更同步更新，导致 `cargo test --doc` 失败。

## 规范依据

- The rustdoc Book：<https://doc.rust-lang.org/rustdoc/how-to-write-documentation.html>
- RFC 1574 API Documentation Conventions：<https://rust-lang.github.io/rfcs/1574-more-api-documentation-conventions.html>
- 查证日期：2026-12
