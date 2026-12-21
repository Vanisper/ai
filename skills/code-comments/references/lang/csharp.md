# C#（XML 文档注释）

## 注释符号与格式

- 文档注释使用 `///` 配合 XML 标签；`<summary>` 用一句话精简交代核心定位，详细规则与边界展开归位到 `<remarks>`（规则较多时用 `<list type="bullet">` 结构化列项）。
- **XML 必须良构**：所有标签必须成对闭合（与 Javadoc 的宽松 HTML 不同），正文中的 `&`、`<`、`>` 需转义或包裹在 `<code>` / `<c>` 中。
- 编译器经 `GenerateDocumentationFile` 生成 XML 文档供 IntelliSense 与文档工具消费；公共成员缺少文档时可触发 `CS1591` 告警。

## 域模型映射

- **title 域** → `<summary>`（一句精简定位）
- **description 域** → `<remarks>`（分段用 `<para>`，分点用 `<list type="bullet">` 配合 `<item><description>...</description></item>`）
- **signature 域** → `<param name="...">`、`<returns>`、`<exception cref="...">`（仅在方法确有抛出异常时声明）
- **example 域** → `<example>` 与 `<code>`；交叉引用用 `<see cref="..."/>`，参数引用用 `<paramref name="..."/>`

## 规范示例

```csharp
/// <summary>按权重把 total 分配到 items。</summary>
/// <remarks>
/// <para>分配规则：</para>
/// <list type="bullet">
///   <item><description>权重为 0 的项自动跳过</description></item>
///   <item><description>末项承担余量，保证总量守恒</description></item>
///   <item><description>结果顺序与输入列表一致</description></item>
/// </list>
/// </remarks>
/// <param name="total">待分配总量</param>
/// <param name="items">目标项列表</param>
/// <returns>各目标项对应的分配结果</returns>
/// <exception cref="ArgumentException">当 items 为空时抛出</exception>
public List<int> Distribute(int total, List<Item> items)
{
    // ...
}
```

## 常见坑与收尾检查

- 泛型的 `cref` 必须使用花括号（如 `<see cref="List{T}"/>`），直接写尖括号会破坏 XML 解析。
- 把长篇规则塞进 `<summary>` 会导致 IntelliSense 悬浮提示臃肿，应将展开说明下沉至 `<remarks>`。
- 覆写基类或接口成员时优先使用 `<inheritdoc/>` 继承契约文档，避免复制粘贴造成过期分叉。

## 规范依据

- Microsoft Learn — XML Documentation Comments（C#）：<https://learn.microsoft.com/dotnet/csharp/language-reference/xmldoc/>
- 查证日期：2026-12
