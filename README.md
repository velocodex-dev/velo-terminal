# terminal

Rich-style terminal output for Velocodex: markup, width-aware wrapping,
box-drawn tables, panels, Markdown, JSON/source highlighting, progress bars,
and status spinners.

## Installation

```sh
velocodex add terminal
```

or:

```toml
[dependencies]
terminal = "github:ZFOURTYONE2716/velo-terminal"
```

## Usage

```velo
import "pkg:terminal" as term

println(term.render_markup("[bold magenta]Hello[/] [cyan]world[/]"))

let c = term.console_new(80)
term.console_println(c, "This long line wraps to the console width [green]nicely[/].")

let t = term.table_new(["Name", "Score", "Note"])
term.table_add(t, ["Ada", "42", "first"])
term.table_add(t, ["Lin", "7", "second longer"])
term.table_align(t, 1, 1)
term.print_table(t)

term.print_panel("Notice", "A bordered callout that wraps its body neatly.", 40)

term.print_markdown("# Docs\n\n- item one\n- item two")
term.print_code("dfn f(x: Int) -> Int:\n    return x + 1", "velo")
term.print_json("{\"ok\": true, \"n\": 1}")

let p = term.progress_new(100, "sync", 30)
term.progress_set(p, 50)
term.progress_done(p, "[green]done[/]")
term.status_print("[cyan]working[/]", 2)
```

## API

- **Markup:** `render_markup`, `strip_markup`
- **Console:** `console_new`, `console_auto`, `console_println`, `console_print`, `console_rule`, `console_header`
- **Panels / Tables:** `panel`, `print_panel`, `table_new`, `table_add`, `table_align`, `table_render`, `print_table`
- **Markdown / Syntax:** `render_markdown`, `print_markdown`, `highlight_code`, `print_code`, `render_json`, `print_json`
- **Progress / Spinner:** `progress_new`, `progress_set`, `progress_advance`, `progress_draw`, `progress_done`, `spinner_frame`, `status_line`, `status_print`

Markup tags: `[bold]`, `[dim]`, `[italic]`, `[underline]`, `[red]`, `[green]`,
`[yellow]`, `[blue]`, `[magenta]`, `[cyan]`, `[white]`, bright variants, and
`[/]` to reset.