# C / C++（Doxygen）

## 注释符号与格式

- Doxygen 支持多种块形态（`/** */`、`/*! */`、`///`、`//!`）及两种命令前缀（`@` 与 `\`），**同一项目内只选一种组合并保持一致**。
- **API 文档写在头文件中**：调用方直接面对头文件声明，实现细节与局部陷阱注释留在 `.c` / `.cpp` 源文件。
- 首行摘要使用显式 `@brief`，或按项目 `Doxyfile` 的 `JAVADOC_AUTOBRIEF` 约定以首句作为 brief；详细规则较多时在空行后使用 Markdown `- ` 列表结构化展开。

## 域模型映射

- **title 域** → `@brief`（或开启 autobrief 时的首句精简定位）
- **description 域** → brief 后空一行另起的简短说明或 `- ` 分点列表
- **signature 域** → `@param[in]` / `@param[out]` / `@param[in,out]`、`@return`、`@retval`（逐个枚举返回码）、`@throws`（仅用于可能抛异常的 C++ 接口）
- **example 域** → `@code ... @endcode`；关联引用使用 `@see`，风险提示使用 `@note` / `@warning`

## 规范示例

```cpp
/**
 * @brief 按权重把 total 分配到 items
 *
 * 分配规则：
 * - 权重为 0 的项自动跳过
 * - 末项承担余量，保证总量守恒
 * - 结果顺序与输入列表一致
 *
 * @param[in]  total  待分配总量
 * @param[in]  items  目标项数组，不可为 nullptr
 * @param[out] out    分配结果缓冲区，长度须与 items 一致
 * @retval 0   分配成功
 * @retval -1  参数非法或 items 为空
 */
int distribute(int total, const Item* items, int* out);
```

## 常见坑与收尾检查

- 指针参数漏标 `[in]` / `[out]` / `[in,out]` 方向与内存所有权，导致调用方无从判断谁分配、谁写入、谁释放。
- 同一仓库混用 `/*!` 与 `/**` 或混用 `@` 与 `\`，造成文档生成正常但风格漂移。
- 复杂宏或条件编译包裹的声明可能被 Doxygen 跳过，重要接口文档应挂在稳定声明或配合 `Doxyfile` 预处理配置核验。

## 规范依据

- Doxygen Manual — Documenting the Code：<https://www.doxygen.nl/manual/docblocks.html>
- Doxygen Manual — Special Commands：<https://www.doxygen.nl/manual/commands.html>
- 查证日期：2026-12
