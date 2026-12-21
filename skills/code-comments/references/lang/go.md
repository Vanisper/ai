# Go（godoc）

## 注释符号与强约定

Go 的 doc comment 属于**成文强约定，整体覆盖通用卡片基线**（详见 [structure-and-style.md](../structure-and-style.md)「强语言惯例优先」）：

- `//` 注释紧贴声明上方，**中间不能有空行**，否则不被工具识别为 doc comment。
- 文档注释必须是**完整句子、以被声明的标识符名开头、句号结尾**（如 `// Distribute 按权重把 total 分配到 items。`）；`go doc`、pkg.go.dev 与 `staticcheck` 均依赖首词与标识符名的对应关系。
- **无标签体系**：不存在 `@param` / `@returns` / `@throws`，参数语义、错误条件、并发安全与零值行为全部融入自然句或列表描述。
- 每个导出标识符均应具备 doc comment，这是 Go 生态的成文惯例。

## 常用形态

- **包注释**：`// Package foo 提供……` 写在 `package` 子句上方；大型包可集中放在 `doc.go`。
- **弃用标记**：`// Deprecated: 改用 XxxV2。` 独立成段，文档工具与 IDE 会据此自动标注。
- **Go 1.19+ 文档语法**：`[Name]` 链接到标识符，`# ` 开头行作为小节标题，缩进两空格的 `- ` 作为无序列表，缩进块作为代码块，`gofmt` 会自动规范化格式。

## 域模型映射

- **title 域** → 首句精简定位（以标识符名开头的整句，pkg.go.dev 用首句作列表摘要）
- **description 域** → 空行后的简短说明，或导语配合 Go 1.19+ 缩进 `- ` 分点列表
- **signature 域** → 融入正文句子或分点（说明错误语义、并发安全与零值行为）
- **example 域** → 写成 `ExampleXxx` 测试函数，由 `go test` 编译运行并展示在文档页

## 规范示例

```go
// Distribute 按权重把 total 分配到 items。
//
// 分配规则：
//   - 权重为 0 的项自动跳过
//   - 末项承担余量，保证总量守恒
//   - 结果顺序与输入列表一致；当 items 为空时返回 nil
func Distribute(total int, items []Item) []int {
    // ...
}
```

## 常见坑与收尾检查

- doc comment 与声明之间隔了空行，注释会静默降级为普通注释、不进入生成文档。
- 首词不是被声明的标识符名，会触发 `staticcheck`（如 `ST1020`）告警。
- 在注释里误套 `@param` / `@return` / `@throws` 标签，或手写易过时的注释代码块而非 `ExampleXxx` 测试函数。

## 规范依据

- Go Doc Comments（官方成文规范）：<https://go.dev/doc/comment>
- Effective Go — Commentary：<https://go.dev/doc/effective_go#commentary>
- 查证日期：2026-12
