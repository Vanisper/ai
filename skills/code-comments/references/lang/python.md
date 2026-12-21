# Python（docstring / PEP 257）

## 注释符号与强约定

- API 文档使用三引号 docstring（`"""..."""`），且必须是模块、类或函数体的**第一条语句**才会绑定到 `__doc__`；`#` 仅用于实现内的流程导航与行内陷阱注释。
- **PEP 257 结构与语境边界**：多行 docstring 由「单行摘要 + 空一行 + 详细说明」组成，结尾 `"""` 独占一行，单行 docstring 首尾引号同行。PEP 257 面向英文语境规定摘要行使用祈使语气并以英文句点 `.` 结尾（如 `"Distribute total across items by weight."`）；英文 docstring 或项目启用 `ruff` / `pydocstyle` 标点规则（`D400` / `D415`）时应遵守。由于这两条规则默认只识别 ASCII 句点 `.`、不识别中文 `。`，中文项目通常忽略 `D400` / `D415` 并按通用中文卡片惯例省略首行句末 `。`。
- **风格三选一（项目内统一，不混用）**：
  - **Google 风格**：`Args:` / `Returns:` / `Raises:` 小节，可读性高、最常见；
  - **NumPy 风格**：`Parameters` 加下划线分隔，科学计算生态惯用；
  - **reST（Sphinx）风格**：`:param x:` / `:returns:` 字段，经典 Sphinx 项目惯用。
- **类型交给 type hints**：现代 Python 以函数签名中的类型标注为准，docstring 不重复纯类型信息，仅在无类型标注的存量代码中按所选风格补齐。

## 域模型映射

- **title 域** → 首行精简摘要（PEP 257 summary line）
- **description 域** → 摘要行空一行后的简短说明或结构化分点列表
- **signature 域** → `Args:` / `Returns:` / `Raises:`（按所选风格填写，仅在存在对应契约时列出）
- **example 域** → `Examples:` 小节（`>>>` doctest 格式可被工具直接运行验证）

## 规范示例（Google 风格）

```python
def distribute(total: int, items: list[Item]) -> list[int]:
    """按权重把 total 分配到 items

    分配规则：
    - 权重为 0 的项自动跳过
    - 末项承担余量，保证总量守恒
    - 结果顺序与输入列表一致

    Args:
        total: 待分配总量
        items: 目标项列表

    Returns:
        各目标项对应的分配结果

    Raises:
        ValueError: 当 items 为空时
    """
```

## 常见坑与收尾检查

- 将三引号写在装饰器与 `def` 之间或函数体首条语句之后，Python 不会将其识别为 docstring。
- 摘要行与后续正文之间漏掉空行，导致文档工具把多行内容合并成摘要。
- 同一仓库混用 Google、NumPy 与 reST 三种风格，或与 Sphinx（需 `napoleon` 扩展）等文档构建器配置不匹配。

## 规范依据

- PEP 257 Docstring Conventions：<https://peps.python.org/pep-0257/>
- Google Python Style Guide 3.8：<https://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings>
- NumPy Docstring Standard：<https://numpydoc.readthedocs.io/en/latest/format.html>
- 查证日期：2026-12
