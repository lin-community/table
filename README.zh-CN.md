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
"lin-community/table" = "0.1.9"
```

```bash
lin fetch
```

## 性能基准

实测环境：Apple Silicon（`aarch64-macos`），[Lin](https://github.com/linlang-dev/lin) `0.22.0-rc.1`（`lin bench . --opt speed --samples 5 --time 200ms`，`0 unsafe`）：

| 基准项 | `0.1.8` 中位数 | `0.1.9` 中位数 | 加速比 | `0.1.9` 吞吐 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchTableRender100Rows` | 175.2 us | 69.4 us | 2.52× | 157.5 MB/s | 27.2 KB | 3 |
| `BenchTableRender100RowsInto` | - | 67.6 us | 2.59× | 161.7 MB/s | 0 B | 0 |
| `BenchDisplayWidthAsciiFastPath` | 75.7 ns | 25.7 ns | 2.95× | 2.07 GB/s | 0 B | 0 |
| `BenchDisplayWidthCjkAnsi` | 621.1 ns | 77.4 ns | 8.02× | 504.9 MB/s | 0 B | 0 |

`0.1.9` 引入可移植 `core.simd.U8x16` ASCII 前缀与 ESC 扫描、分层 CJK/东亚宽字符 `RuneWidth`（含 UTF-8 `U+4E00..=U+9FFF` 快速路径）、单遍融合 `ScanSimpleCellWidth`、批量制表符边框写入，以及面向 `<= 32` 列 / `<= 512` 单元格栈缓冲的零分配 `Table.RenderInto(var out: List[U8])`。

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
