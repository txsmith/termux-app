# Termux Properties Settings Reference

Settings are configured in `~/.termux/termux.properties` (or `~/.config/termux/termux.properties`).

## Boolean (default: false)

| Key | Values | Description |
|-----|--------|-------------|
| `disable-hardware-keyboard-shortcuts` | true/false | Disable hardware keyboard shortcuts |
| `disable-terminal-session-change-toast` | true/false | Hide toast on session switch |
| `enforce-char-based-input` | true/false | Fix for Samsung devices where letters don't appear until enter |
| `hide-soft-keyboard-on-startup` | true/false | Hide keyboard when app starts |
| `terminal-onclick-url-open` | true/false | Auto-open URLs when tapped |
| `ctrl-space-workaround` | true/false | Fix ctrl+space on some ROMs |
| `fullscreen` | true/false | Fullscreen mode |
| `use-fullscreen-workaround` | true/false | Fix extra keys visibility in fullscreen (requires `fullscreen=true`) |
| `allow-external-apps` | true/false | Allow plugin apps to run commands |

## Boolean (default: true)

| Key | Values | Description |
|-----|--------|-------------|
| `extra-keys-text-all-caps` | true/false | Capitalize extra key labels |

## String

| Key | Values | Default | Description |
|-----|--------|---------|-------------|
| `back-key` | `back`, `escape` | `back` | Back button behaviour |
| `soft-keyboard-toggle-behaviour` | `show/hide`, `enable/disable` | `show/hide` | What the keyboard toggle does |
| `volume-keys` | `virtual`, `volume` | `virtual` | Volume buttons as Ctrl/Alt or actual volume |
| `default-working-directory` | any path | `~` | Default shell working directory |
| `extra-keys` | JSON layout | 2-row layout | Extra keys button layout |
| `extra-keys-style` | style name | `default` | Extra keys display style |

## Numeric

| Key | Range | Default | Description |
|-----|-------|---------|-------------|
| `bell-character` | `vibrate`, `beep`, `ignore` | `vibrate` | Bell behaviour |
| `terminal-cursor-blink-rate` | 100-2000 (ms) | 0 (off) | Cursor blink rate |
| `terminal-cursor-style` | `block`, `underline`, `bar` | block | Cursor shape |
| `terminal-margin-horizontal` | 0-100 (dp) | 3 | Left/right margin |
| `terminal-margin-vertical` | 0-100 (dp) | 0 | Top/bottom margin |
| `terminal-transcript-rows` | varies | 2000 | Scrollback buffer size |
| `terminal-toolbar-height` | 0.4-3.0 (scale) | 1.0 | Extra keys bar height |

## Keyboard Shortcuts

| Key | Value | Description |
|-----|-------|-------------|
| `shortcut.create-session` | key combo | Create new session |
| `shortcut.next-session` | key combo | Switch to next session |
| `shortcut.previous-session` | key combo | Switch to previous session |
| `shortcut.rename-session` | key combo | Rename current session |
