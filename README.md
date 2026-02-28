# komorebi config

My personal config for [komorebi](https://github.com/LGUG2Z/komorebi) — a tiling window manager for Windows.

## What's in here

| File | Description |
|------|-------------|
| `komorebi.json` | Main komorebi config — workspaces, layouts, border, animations, etc. |
| `komorebi.bar.json` | Komobar config — the status bar with widgets (CPU, memory, network, workspaces) |
| `whkdrc` | Hotkey config via [whkd](https://github.com/LGUG2Z/whkd) — all keybindings using `Alt` as the main modifier |

## Dependencies

| Tool | Install |
|------|---------|
| [komorebi](https://github.com/LGUG2Z/komorebi) | `winget install LGUG2Z.komorebi` |
| [whkd](https://github.com/LGUG2Z/whkd) | `winget install LGUG2Z.whkd` |
| [masir](https://github.com/LGUG2Z/masir) | `winget install LGUG2Z.masir` |

> whkd and masir need to be installed separately — they don't come bundled with komorebi.

## Setup on a new machine

1. Install all dependencies above

2. Follow the [official quickstart](https://lgug2z.github.io/komorebi/quickstart.html) for initial setup

3. Copy the config files to the right locations:
```powershell
# All three files go to the user profile root
Copy-Item komorebi.json $env:USERPROFILE\
Copy-Item komorebi.bar.json $env:USERPROFILE\
Copy-Item whkdrc $env:USERPROFILE\.config\whkd\
```

4. Start komorebi:
```powershell
komorebic start --whkd --bar --masir
```

5. (Optional) Enable autostart on Windows login:
```powershell
komorebic enable-autostart --whkd --bar --masir
```
> To disable autostart later: `komorebic disable-autostart`

## Workspaces

> Apps listed below are configured to open in their assigned workspace on initial launch — purely personal preference and will likely change over time.

| # | Name | Assigned Apps |
|---|------|---------------|
| 1 | INET | Chrome, Edge, Comet |
| 2 | COMM | Outlook, WhatsApp |
| 3 | OFFC | Excel, Word |
| 4 | PRDCTVTY | Notion, Perplexity |
| 5 | RSCH | Zotero |
| 6 | DEV | VS Code, Termius |
| 7 | FILES | Explorer |
| 8 | SYS | Terminal, Settings |
| 9 | MISC | Everything else |

## Key bindings (custom only)

These are the bindings I modified or added on top of the [default whkd example config](https://github.com/LGUG2Z/komorebi/blob/master/whkdrc.sample). Full list is in `whkdrc`.

### Modified

| Shortcut | Command | Description |
|----------|---------|-------------|
| `Alt + O` | `komorebic stop --whkd --bar --masir; komorebic start --whkd --bar --masir` | Restart komorebi (with bar, whkd, and masir) |

### Custom additions

| Shortcut | Command | Description |
|----------|---------|-------------|
| `Alt + ,` | `komorebic cycle-workspace previous` | Cycle to previous workspace |
| `Alt + .` | `komorebic cycle-workspace next` | Cycle to next workspace |
| `Alt + Shift + ,` | `komorebic cycle-move-to-workspace previous` | Move focused window to previous workspace |
| `Alt + Shift + .` | `komorebic cycle-move-to-workspace next` | Move focused window to next workspace |

> The cycle workspace and move focused window bindings are also mapped to Windows trackpad gestures:
> - **4-finger swipe left/right** → cycle workspace previous/next
> - **3-finger swipe left/right** → move focused window to previous/next workspace
