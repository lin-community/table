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
"lin-community/table" = "0.1.7"
```

```bash
lin fetch
```

Recent `0.1.7` optimizations add a single-line cell fast path (skipping `PreparedRow`) and stream `Render()` into a single `StringBuilder`.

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
