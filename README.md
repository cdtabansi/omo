<div align="center">

![omo logo](assets/logo.png)

### omo

**One Mode Only**

[![crates.io](https://img.shields.io/crates/v/omo.svg?labelColor=080909&color=212121)](https://crates.io/crates/omo)
[![License](https://img.shields.io/crates/l/omo.svg?labelColor=080909&color=212121)](https://crates.io/crates/omo)

</div>

---

**omo** ("One Mode Only") is a lightweight, strictly unimodal terminal text editor written in Rust.

Unlike modal editors that split input across normal, insert, and visual states, `omo` drops you straight into text editing: printable keys immediately insert characters, and commands are triggered with standard modifier keys (`Ctrl` / `Alt`).

## Features

- **Strictly Unimodal:** Start typing immediately — no mode switching required.
- **Fast & Flicker-Free:** Hand-rolled batched ANSI rendering over `crossterm` with DEC Mode 2026 synchronized frame updates, input event coalescing, and zero TUI framework overhead.
- **Line-Level Gap Buffer & CoW Undo:** $O(1)$ amortized character insertions and deletions, structural-sharing (`Arc<Row>`) undo/redo snapshots, full multi-byte UTF-8 safety, and visual tab-stop expansion.
- **Adaptive Syntax Highlighting & Transparent Background:** Automatic 24-bit RGB syntax highlighting powered by `syntect` (`"auto"`, `"dark"`, `"light"`, `"contrast"`, or `"none"`), preserving the terminal's native or semi-transparent background by default and adapting UI and token colors to dark or light terminals.
- **Selection, Clipboard & Mouse Support:** 2D text selection (`Shift` + navigation or mouse click/drag), double/triple-click word & line selection, decoupled mouse-wheel viewport scrolling, bracketed paste, block indent/unindent, and a 4-tier clipboard (`arboard` native, WSL/Linux CLI tools, ANSI OSC 52, and internal register).
- **Smart Editing & Privileged Save:** Auto-closing brackets & quotes (`auto_pairs`) with smart overtype and backspace, line moving (`Alt+Up`/`Down`), incremental search, go-to-line, and interactive `sudo` save fallback when editing root-protected files.
- **Declarative Configuration:** Optional `~/.config/omo/config.toml` (or `$XDG_CONFIG_HOME/omo/config.toml` / `$OMO_CONFIG`) supporting per-filetype and glob settings, multi-action keybinding chains, and 24-bit RGB theme overrides.
- **Crash-Safe Terminal State:** RAII terminal guard cleanly restores raw mode, alternate screen, mouse capture, bracketed paste, cursor visibility, and colors on exit or panic.

## Installation

Install from [crates.io](https://crates.io/crates/omo):

```bash
cargo install omo
```

Or install a prebuilt binary via [`cargo-binstall`](https://github.com/cargo-bins/cargo-binstall):

```bash
cargo binstall omo
```

Or build and install from source:

```bash
git clone https://github.com/cdtabansi/omo.git
cd omo
cargo install --path .
```

## Usage

Open an existing file (or specify a new file path to create on save):

```bash
omo path/to/file.txt
```

Start with an empty buffer (displays the Quick Start welcome guide):

```bash
omo
```

Check version or usage help:

```bash
omo --version   # or: omo -v
omo --help      # or: omo -h
```

Manage configuration from the CLI:

```bash
omo --config                  # or: omo -c (opens config.toml in omo, creating it with defaults if missing)
omo --default                 # or: omo -d (restores default config.toml after confirmation)
omo --export [FILE.toml]      # or: omo -e (exports active config to FILE.toml or ./omo-config.toml)
omo --import <FILE.toml>      # or: omo -i (validates and imports FILE.toml after confirmation)
```

### Use as Default Git Editor

```bash
git config --global core.editor "omo"
```

### Use as Default System Editor

Add to your `~/.bashrc` or `~/.zshrc`:

```bash
export EDITOR="omo"
export VISUAL="omo"
```

## Default Keybindings

| Key | Action |
| :--- | :--- |
| `Up` / `Down` / `Left` / `Right` | Move cursor |
| `Shift` + `Up` / `Down` / `Left` / `Right` / `Home` / `End` / `PageUp` / `PageDown` | Select text |
| `Ctrl+Left` / `Ctrl+Right` (`Alt+Left` / `Alt+Right`) | Jump cursor by word (hold `Shift` to select) |
| `Home` / `End` | Smart jump to first non-whitespace / start / end of line |
| `PageUp` / `PageDown` | Scroll viewport up / down by page |
| `Enter` | Split line with smart auto-indentation |
| `Tab` / `Shift+Tab` | Indent / unindent current line or selected block |
| `Ctrl+C` / `Alt+C` | Copy active selection (or current line if none) |
| `Ctrl+X` / `Alt+X` | Cut active selection (or current line if none) |
| `Ctrl+V` / `Alt+V` | Paste from clipboard |
| `Ctrl+A` / `Alt+A` | Select entire buffer |
| `Ctrl+U` / `Alt+U` | Cycle selected text case (`lowercase` → `Title Case` → `UPPERCASE`) |
| `Ctrl+Backspace` / `Ctrl+Delete` (`Alt+Backspace` / `Alt+Delete` / `Ctrl+W` / `Ctrl+H`) | Delete previous / next word |
| `Ctrl+S` / `Alt+S` / `F2` | Save file (prompts for filename if unnamed, or `sudo` if protected) |
| `Ctrl+Shift+S` / `Alt+Shift+S` | Save file as a new path (`Save as:` prompt) |
| `Ctrl+Q` / `Alt+Q` | Quit (press twice to discard unsaved changes) |
| `Ctrl+Z` / `Alt+Z` | Undo |
| `Ctrl+Y` / `Alt+Y` / `Ctrl+Shift+Z` | Redo |
| `Ctrl+D` / `Alt+D` | Duplicate current line or selected block |
| `Ctrl+Shift+D` / `Alt+Shift+D` | Delete current line or selected block |
| `Alt+Up` / `Alt+Down` | Move current line or selected block up / down |
| `Alt+W` | Toggle soft line wrapping |
| `Shift+Enter` / `Alt+Enter` / `Ctrl+Enter` / `Ctrl+J` | Insert new line below at current indentation |
| `Ctrl+Shift+Enter` / `Ctrl+Alt+Enter` / `Alt+Shift+Enter` | Insert new line above at current indentation |
| `Ctrl+G` / `Alt+G` | Go to line number |
| `Ctrl+F` / `Alt+F` / `F3` | Incremental search (`Enter` accept, `Up`/`Down` prev/next, `Alt+C` toggle case, `Ctrl+U`/`Ctrl+Backspace` clear, `Esc`/`Ctrl+Q` close) |
| `F1` / `Alt+H` | Toggle interactive keybinding help overlay |

## Configuration

`omo` requires no configuration to run. To customize settings, run `omo --config` or create `~/.config/omo/config.toml` (or `$XDG_CONFIG_HOME/omo/config.toml`, or set `$OMO_CONFIG` to a custom file path):

```toml
tab_width = 4
expand_tabs = true
auto_indent = true
auto_pairs = true
soft_wrap = false
invert_horizontal_scroll = false
# Syntax theme: "auto" (default), "dark" (or "raven"), "light" (or "lite"), "contrast", or "none"
syntax_theme = "auto"
show_welcome = true
show_tab_line = true

[filetypes]
go       = { tab_width = 4, expand_tabs = false }
js       = { tab_width = 2, expand_tabs = true }
json     = { tab_width = 2, expand_tabs = true }
makefile = { tab_width = 4, expand_tabs = false }
md       = { tab_width = 2, expand_tabs = true, auto_pairs = false, soft_wrap = false }
py       = { tab_width = 4, expand_tabs = true }
rs       = { tab_width = 4, expand_tabs = true }
toml     = { tab_width = 2, expand_tabs = true }
ts       = { tab_width = 2, expand_tabs = true }
yaml     = { tab_width = 2, expand_tabs = true }
"*.conf" = { tab_width = 4, expand_tabs = true }
".env*"  = { tab_width = 2, expand_tabs = true }

[keys]
"ctrl+q"       = "quit"
"ctrl+s"       = "save"
"ctrl+shift+s" = "save_as"
"ctrl+shift+q" = ["save", "quit"]
"ctrl+z"       = "undo"
"ctrl+y"       = "redo"
"ctrl+c"       = "copy"
"ctrl+x"       = "cut"
"ctrl+v"       = "paste"
"ctrl+a"       = "select_all"
"ctrl+u"       = "cycle_case"
"ctrl+d"       = "duplicate_line"
"ctrl+shift+d" = "delete_line"
"alt+up"       = "move_line_up"
"alt+down"     = "move_line_down"
"shift+enter"  = "insert_line_below"
"ctrl+shift+enter" = "insert_line_above"
"shift+tab"    = "unindent"
"ctrl+left"    = "word_left"
"ctrl+right"   = "word_right"
"ctrl+backspace" = "delete_word_left"
"ctrl+delete"  = "delete_word_right"
"ctrl+g"       = "goto_line"
"ctrl+f"       = "find"
"f1"           = "toggle_help"
"alt+w"        = "toggle_wrap"

[theme]
# Optional 24-bit RGB overrides: [R, G, B]
# Leave background fields unset to match the terminal's native/transparent background.
# Unset UI colors automatically adapt to dark or light terminals.
# background   = [8, 9, 9]
# foreground   = [188, 190, 196]
# status_bg    = [8, 9, 9]
# status_fg    = [176, 177, 179]
# tab_bg       = [8, 9, 9]
# tab_fg       = [223, 225, 229]
# gutter_bg    = [8, 9, 9]
# gutter_fg    = [75, 80, 89]
# selection_bg = [33, 66, 131]
# selection_fg = [223, 225, 229]
```

### Supported Key Actions

Keybindings in `[keys]` accept either a single action string or an array of actions to execute in sequence (e.g., `["save", "quit"]`):

- `"quit"` — Exit the editor (with unsaved-change protection)
- `"save"` — Save the current buffer
- `"save_as"` — Prompt for a file path and save the buffer to that location
- `"undo"` — Undo the last edit
- `"redo"` — Redo the last undone edit
- `"copy"` — Copy the active selection or current line
- `"cut"` — Cut the active selection or current line
- `"paste"` — Paste from the clipboard
- `"select_all"` — Select the entire buffer
- `"cycle_case"` — Cycle selected text between lowercase, Title Case, and UPPERCASE
- `"duplicate_line"` — Duplicate the current line or selected block below
- `"delete_line"` — Delete the current line or selected block
- `"move_line_up"` — Move the current line or selected block up
- `"move_line_down"` — Move the current line or selected block down
- `"insert_line_below"` — Insert an indented new line below without splitting the current line
- `"insert_line_above"` — Insert an indented new line above without splitting the current line
- `"indent"` — Indent the current line or selected block by one tab stop
- `"unindent"` — Remove one tab stop of leading indentation from the current line or selected block
- `"word_left"` — Move the cursor to the previous word boundary
- `"word_right"` — Move the cursor to the next word boundary
- `"delete_word_left"` — Delete from the cursor to the previous word boundary
- `"delete_word_right"` — Delete from the cursor to the next word boundary
- `"goto_line"` — Open the interactive Go-to-Line prompt
- `"find"` — Open the interactive search prompt
- `"toggle_help"` — Toggle the keybinding reference overlay
- `"toggle_wrap"` — Toggle soft line wrapping on or off

## License

Licensed under either the MIT License or the Apache License, Version 2.0, at your option:

- [MIT License](LICENSE-MIT)
- [Apache License, Version 2.0](LICENSE-APACHE)
