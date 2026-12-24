# tui

Full-screen terminal UI toolkit for Velocodex, built on `pkg:terminal`.
Useful for terminal apps, dashboards, and AI agent harnesses.

## Installation

```sh
velocodex add tui
```

or:

```toml
[dependencies]
tui = "github:ZFOURTYONE2716/velo-tui"
terminal = "github:ZFOURTYONE2716/velo-terminal"
```

## Usage

```velo
import "pkg:tui" as tui

let app = tui.app_new(80, 24)
tui.app_enter(app)

tui.clear_screen()
tui.draw_at(1, 1, "[bold magenta]My TUI[/]")
tui.draw_at(3, 2, "Press q to quit")
tui.draw_status(app, "ready")

while tui.is_running(app):
    let key = tui.read_key(app, 100)
    if key == "q" or key == "ctrl-c":
        tui.app_quit(app)
    elif key == "up":
        tui.draw_at(3, 2, "up pressed")
    elif key == "down":
        tui.draw_at(3, 2, "down pressed")

tui.app_leave(app)
```

## API

| Function | Description |
|---|---|
| `app_new(width, height) -> App` | Create an app/session |
| `app_enter(app)` | Enter alternate screen + raw input |
| `app_leave(app)` | Restore console state |
| `is_running(app) / app_quit(app)` | Run loop control |
| `read_key(app, timeout_ms) -> Str` | Read a key; returns `""` on timeout |
| `clear_screen()` | Clear screen and home cursor |
| `draw_at(row, col, text)` | Draw markup at 1-based position |
| `draw_block(row, col, block)` | Draw multi-line block |
| `draw_rule(app, row, title)` | Draw a title |
| `draw_status(app, text)` | Draw reverse-video status bar at bottom |

Keys: `up`, `down`, `left`, `right`, `enter`, `esc`, `tab`, `backspace`,
`space`, `ctrl-c`, and printable single characters.

## Notes

- Uses `pkg:terminal` for markup, color, panels, tables, and width helpers.
- Windows x64 raw input uses `kernel32` console mode APIs.