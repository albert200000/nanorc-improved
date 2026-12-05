# nanorc-improved

A personal [nano](https://www.nano-editor.org/) configuration (`.nanorc`) with quality-of-life settings and convenient keybindings.

## Editor Settings

| Setting | Description |
|---|---|
| `unset linenumbers` | Disable line numbers in the left margin. |
| `constantshow` | Display line, column number at bottom. |
| `autoindent` | Automatically indent a new line to match the previous line. |
| `trimblanks` | Remove trailing whitespace from lines. |
| `mouse` | Enable mouse support (click to place cursor, select text, etc.). |
| `historylog` | Save and restore command history between sessions. |
| `positionlog` | Remember cursor line position between sessions. |
| `tabsize 4` | Display tabs as 4 spaces wide. |
| `tabstospaces` | Insert spaces instead of tab characters. |
| `nohelp` | Hide the keybinding help bar at the bottom of the screen. |
| `minibar` | Show a minimal status bar (file name, line/col, etc.). |
| `zap` | Delete the character under the cursor instead of inserting a newline. |
| `smarthome` | Pressing Home first jumps to the first non-whitespace character, then to column 1. |
| `newbuffer` | Start with a new empty buffer instead of the last edited file. |
| `colonparsing` | Enable `:` command parsing (e.g. `:w`, `:q`, `:s/old/new/`). |

> Note: `numbercolor grey` was removed along with `linenumbers`; with numbers unset, rendering them is unnecessary.

## Keybindings

| Key | Action | Scope |
|---|---|---|
| `^q` | Exit all buffers | all |
| `^x` | Cut (delete) all text | all |
| `^v` | Paste all text | all |
| `^c` | Copy all text | all |
| `^z` | Undo | all |
| `^y` | Redo | all |
| `^g` | Go to line | all |
| `^h` | Replace (search & replace) | all |
| `^/` | Toggle comment | all |
| `^SPACE` | Auto-complete | all |
| `^q` | Cancel yes/no prompt | yesno |
| `M-Left` | Scroll left margin | all |
| `M-Right` | Scroll right margin | all |

> Note: `^q` is bound to both *exit all* (global) and *cancel yes/no prompt* (yesno scope). The yesno binding takes precedence when a confirmation prompt is active.

## Installation

Copy or symlink this file to your user's nano config:

```sh
cp .nanorc ~/.nanorc
```

Make sure the included system syntax files exist at `/usr/share/nanorc/*.nanorc` (provided by the `nano` package on most distributions).
