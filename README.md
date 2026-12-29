# table

English | [简体中文](README.zh-CN.md)

Zero-dependency terminal table formatter with ANSI-aware CJK visual width alignment and multiple border styles for the [Lin](https://github.com/linlang-dev/lin) programming language (`>=0.22.0`).

## Features

- **ANSI-aware & East Asian Wide CJK visual width**: `StripAnsi` and `DisplayWidth` accurately measure UTF-8 strings containing ANSI CSI/OSC escape sequences, Chinese/Japanese/Korean ideographs, fullwidth punctuation, Hangul, Emoji, and zero-width combining marks.
- **Consistent tab expansion**: literal `\t` characters in headers, cells, `Pad`, and `Truncate` expand to the next 4-column tab stop based on visual column width (ANSI escapes are ignored, CJK wide characters advance by 2 columns). Rendered tables therefore never emit raw tabs and stay aligned.
- **Safe padding & truncation**: `Pad` (`Left`, `Center`, `Right`) and `Truncate` cap visual column widths with `"..."` without splitting multi-byte UTF-8 codepoints or leaking unclosed ANSI SGR color sequences onto borders.
- **Six built-in border & layout presets (`Style`)**: `Ascii` (`+---+`), `Rounded` (`╭───┬───╮`), `Sharp` (`┌───┬───┐`), `Heavy` (`┏━━━┳━━━┓`), `Markdown` (GitHub Flavored Markdown with `:---`, `:---:`, `---:` alignment markers), and `Compact` (borderless padded columns).
- **Rich `Table` builder**: headers, body rows, summary footers, per-column alignment, per-column max-width truncation, multi-line cells (`\n`), optional inter-row separators, configurable cell padding, and quick `Format(headers, rows)` helper.

## Installation

```toml
[dependencies]
"lin-community/table" = "0.1.9"
```

```bash
lin fetch
```

## Performance

Measured on Apple Silicon (`aarch64-macos`) with [Lin](https://github.com/linlang-dev/lin) `0.22.0-rc.1` (`lin bench . --opt speed --samples 5 --time 200ms`, `0 unsafe`):

| Benchmark | `0.1.8` Median | `0.1.9` Median | Speedup | `0.1.9` Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchTableRender100Rows` | 175.2 us | 69.4 us | 2.52× | 157.5 MB/s | 27.2 KB | 3 |
| `BenchTableRender100RowsInto` | - | 67.6 us | 2.59× | 161.7 MB/s | 0 B | 0 |
| `BenchDisplayWidthAsciiFastPath` | 75.7 ns | 25.7 ns | 2.95× | 2.07 GB/s | 0 B | 0 |
| `BenchDisplayWidthCjkAnsi` | 621.1 ns | 77.4 ns | 8.02× | 504.9 MB/s | 0 B | 0 |

`0.1.9` adds portable `core.simd.U8x16` ASCII prefix & ESC scanning, hierarchical CJK/East Asian `RuneWidth` with a UTF-8 `U+4E00..=U+9FFF` fast path, fused single-pass `ScanSimpleCellWidth`, bulk box-drawing border runs, and zero-allocation `Table.RenderInto(var out: List[U8])` with stack-backed width arrays for tables up to 32 columns / 512 cells.

## Usage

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

## License

Apache-2.0
