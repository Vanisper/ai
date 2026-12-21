# PHP（PHPDoc）

## 注释符号与标准现状

- docblock 使用 `/** */`，摘要行与后续说明之间空一行（渲染折叠机制同 JSDoc）；规则或边界较多时用 `- ` 列表结构化展开。
- **标准现状**：PSR-5（PHPDoc）与 PSR-19（标签目录）始终停留在草案阶段、未正式通过；生态事实标准为 **phpDocumentor** 的实现以及 **PHPStan / Psalm** 对泛型与窄化类型语法的扩展。
- **现代 PHP（7.4+ / 8.x）不重复纯原生类型**：函数签名已清楚声明的标量或类类型无需在 docblock 中无意义复述；PHPDoc 的当代核心价值在于补充原生类型表达不了的契约（如泛型集合 `array<int, Item>` / `list<int>`、更窄的字面量联合类型、抛错清单与业务边界）。

## 域模型映射

- **title 域** → 首行精简一句话摘要
- **description 域** → 空行后的简短说明或 `- ` 分点列表
- **signature 域** → `@param`、`@return`、`@throws`（仅在方法确有抛出异常时列出）；属性与行内窄化用 `@var`；按需用 `@deprecated`、`@see`、`@since`、`{@inheritDoc}`
- **example 域** → 不同工具对 `@example` 支持参差，示例通常直接写在说明区的代码块中

## 规范示例

```php
/**
 * 按权重把 total 分配到 items
 *
 * 分配规则：
 * - 权重为 0 的项自动跳过
 * - 末项承担余量，保证总量守恒
 * - 结果顺序与输入列表一致
 *
 * @param int $total 待分配总量
 * @param array<int, Item> $items 目标项列表
 * @return list<int> 各目标项对应的分配结果
 * @throws InvalidArgumentException 当 items 为空时
 */
function distribute(int $total, array $items): array
{
    // ...
}
```

## 常见坑与收尾检查

- 原生签名已有 `int $total` 时还写出毫无补充描述的 `@param int $total`，属于纯噪音。
- 对 `array` 集合漏写泛型元素类型，或混用 PHPStan 与 Psalm 的专有前缀标签（如 `@psalm-`）而未对齐项目所用的静态分析器。
- 遗漏可能抛出的关键异常 `@throws` 说明。

## 规范依据

- phpDocumentor DocBlock Guide：<https://docs.phpdoc.org/guide/getting-started/what-is-a-docblock.html>
- PSR-5 Draft（未正式通过，仅作背景参考）：<https://github.com/php-fig/fig-standards/blob/master/proposed/phpdoc.md>
- PHPStan PHPDoc Types：<https://phpstan.org/writing-php-code/phpdoc-types>
- 查证日期：2026-12
