# table

[English](README.md) | **简体中文**

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言（`>=0.22.0`）的零依赖终端表格格式化库，支持 ANSI 感知的 CJK 视觉宽度对齐与多种边框样式。

## 功能特性

- **ANSI 感知与东亚宽字符 CJK 视觉宽度**：`StripAnsi` 与 `DisplayWidth` 精确测量包含 ANSI CSI/OSC 转义序列、中日韩表意文字、全角标点、韩文、Emoji 以及零宽组合标记的 UTF-8 字符串。
- **一致的制表符展开**：表头、单元格、`Pad` 与 `Truncate` 中的字面量 `\t` 会基于视觉列宽展开到下一个 4 列制表位（忽略 ANSI 转义，CJK 宽字符占 2 列）。因此渲染出的表格不会包含原始制表符并保持严格对齐。
- **安全的填充与截断**：`Pad`（`Left`、`Center`、`Right`）与 `Truncate` 使用 `"..."` 限制视觉列宽，不会截断多字节 UTF-8 码点，也不会将未闭合的 ANSI SGR 颜色序列泄漏到边框上。
- **六种内置边框与布局预设（`Style`）**：`Ascii`（`+---+`）、`Rounded`（`╭───┬───╮`）、`Sharp`（`┌───┬───┐`）、`Heavy`（`┏━━━┳━━━┓`）、`Markdown`（带 `:---`、`:---:`、`---:` 对齐标记的 GitHub Flavored Markdown）与 `Compact`（无边框填充列）。
- **丰富的 `Table` 构建器**：支持表头、数据行、汇总表尾、按列对齐、按列最大宽度截断、多行单元格（`\n`）、可选行间分隔线、可配置单元格内边距以及快捷函数 `Format(headers, rows)`。

## 安装

请通过 `lin add lin-community/table` 添加至 `lin.toml`：

```toml
[dependencies]
"lin-community/table" = "0.1.7"
```

```bash
lin fetch
```

`0.1.7` 新增单行单元格快速路径（跳过 `PreparedRow`），并将 `Render()` 优化为流式写入单个 `StringBuilder`。

## 使用示例

```lin
import table

pub fun Main() -> I64 {
	var tbl = table.Table.New()
	tbl.SetStyle(.Rounded)
	tbl.SetHeaders(["Package", "功能描述", "Status", "Size"])
	tbl.SetColumnAlign(2, .Center)
	tbl.SetColumnAlign(3, .Right)

	tbl.AddRow(["lin-community/table", "终端表格与宽字符对齐", "\u{1B}[32mPASS\u{1B}[0m", "14.2 KiB"])
	tbl.AddRow(["lin-community/url", "RFC 3986 URL 解析\nQuery 表单编解码", "\u{1B}[32mPASS\u{1B}[0m", "18.6 KiB"])
	tbl.SetFooter(["Total", "2 packages", "100%", "32.8 KiB"])

	Println(tbl.Render())
	0
}
```

## 许可证

Apache-2.0
