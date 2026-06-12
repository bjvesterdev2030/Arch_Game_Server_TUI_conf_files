# Arch Linux Workspace Build Report

## Project Overview

A keyboard-only, portrait-monitor Arch Linux workstation built around a minimal Wayland compositor stack. The machine serves dual purpose — a developer workspace and a game server host running Minecraft and Arma 3 as systemd services. The aesthetic target throughout was a consistent **white / grey / cyan** colour scheme across every tool and UI surface.

---

## Key Objectives

- Launch directly into a configured workspace on login with no desktop environment overhead
- Build a two-tab Zellij layout optimised for a portrait monitor
- Wire all tools into a coherent, keyboard-driven workflow
- Apply a consistent white / grey / cyan theme to every tool
- Auto-detect the active game server and surface its logs in the monitoring tab
- Display a keybind reminder on login before the workspace launches

---

## System Context

| Property | Value |
|---|---|
| Display orientation | Portrait (vertical monitor) |
| Input | Keyboard only, no mouse |
| Compositor | Sway (Wayland) |
| Terminal | Kitty |
| Display manager | ly |
| Shell | zsh |
| Server services | Minecraft, Arma 3 (systemd, never both at once) |

---

## Technologies

| Tool | Role |
|---|---|
| Sway | Wayland compositor |
| Kitty | Terminal emulator |
| ly | Display manager |
| Zellij | Terminal multiplexer — primary workspace container |
| Zsh | Shell |
| Starship | Shell prompt |
| Yazi | Terminal file manager |
| btop | System resource monitor |
| lazygit | Terminal Git UI |
| lnav | Log file viewer |
| fzf | Fuzzy finder (wired to Ctrl+R for shell history) |
| zoxide | Smart cd replacement (`z`) |
| ncdu | Disk usage analyser |
| bandwhich | Network utilisation monitor |
| JetBrainsMono Nerd Font | Primary font throughout |

---

## Pre-Existing Work (Session 1)

The following was completed before this session and carried forward as-is.

### Display Foundation
- Sway running as a lightweight Wayland compositor with no desktop environment
- Kitty terminal configured to launch fullscreen in portrait orientation
- JetBrainsMono Nerd Font installed and rendering correctly
- ly display manager handling clean login and logout
- Sway logs redirected to `~/.config/sway/sway.log` via a wrapper script

### Shell Foundation
- Starship prompt configured: minimal, white/grey/cyan, format `user@host dir ❯`
- fzf wired into zsh — `Ctrl+R` for fuzzy shell history
- zoxide wired into zsh — `z` replaces `cd`
- btop — themed and configured for server monitoring
- Yazi — configured with nano as editor and kitty image protocol

### Alias
```bash
rldswy   # alias for: swaymsg reload
```

---

## This Session

### 1. lazygit Configuration

Configured lazygit with a minimal theme matching the workspace aesthetic and nano as the editor.

**File:** `~/.config/lazygit/config.yml`

```yaml
gui:
  nerdFontsVersion: "3"
  mouseFeatures: false
  border: single
  theme:
    activeBorderColor:
      - cyan
      - bold
    inactiveBorderColor:
      - white
    optionsTextColor:
      - cyan
    selectedLineBgColor:
      - default
    selectedRangeBgColor:
      - default
    cherryPickedCommitBgColor:
      - cyan
    cherryPickedCommitFgColor:
      - white
    unstagedChangesColor:
      - white
os:
  editPreset: nano
git:
  paging:
    colorArg: always
    pager: less -R
```

---

### 2. Server Log Detection Script

A script that detects which game server is currently active via systemd and opens its log with lnav. If neither server is running it polls every 5 seconds and waits. Since only one server runs at a time, this script drives the log pane in the monitoring tab dynamically.

**File:** `/usr/local/bin/server-log`

```bash
#!/bin/bash
MC_SERVICE="minecraft-server"
ARMA_SERVICE="arma-server"
MC_LOG="$HOME/minecraft-server/logs/latest.log"
ARMA_LOG="$HOME/arma-server/logs/latest.log"

open_log() {
    if [[ -f "$1" ]]; then
        exec lnav "$1"
    else
        echo "Log file not found: $1"
        exit 1
    fi
}

while true; do
    if systemctl is-active --quiet "$MC_SERVICE" 2>/dev/null; then
        open_log "$MC_LOG"
    elif systemctl is-active --quiet "$ARMA_SERVICE" 2>/dev/null; then
        open_log "$ARMA_LOG"
    else
        clear
        printf '\033[1;36m  ┌──────────────────────────┐\033[0m\n'
        printf '\033[1;36m  │\033[0m  no server running       \033[1;36m│\033[0m\n'
        printf '\033[1;36m  │\033[0m  polling every 5s...     \033[1;36m│\033[0m\n'
        printf '\033[1;36m  └──────────────────────────┘\033[0m\n'
        sleep 5
    fi
done
```

**Log paths:**
- Minecraft: `~/minecraft-server/logs/latest.log`
- Arma 3: `~/arma-server/logs/latest.log`

**Note:** Verify systemd unit names with:
```bash
systemctl list-units --type=service | grep -E 'mine|arma'
```

---

### 3. Zellij Layout

A two-tab portrait-optimised layout. All splits are horizontal (top/bottom) to make use of the tall portrait screen.

**Tab 1 — work**
```
┌─────────────────┐
│                 │
│  shell  (67%)   │
│                 │
├─────────────────┤
│  yazi   (33%)   │
└─────────────────┘
```

**Tab 2 — monitor**
```
┌─────────────────┐
│  btop   (50%)   │
├─────────────────┤
│  server log     │
│  (auto-detect)  │
└─────────────────┘
```

**File:** `~/.config/zellij/layouts/main.kdl`

```kdl
layout {
    tab name="work" focus=true {
        pane split_direction="horizontal" {
            pane size="67%" name="shell"
            pane size="33%" name="files" {
                command "yazi"
            }
        }
    }

    tab name="monitor" {
        pane split_direction="horizontal" {
            pane size="50%" name="system" {
                command "btop"
            }
            pane size="50%" name="logs" {
                command "bash"
                args "-c" "/usr/local/bin/server-log"
            }
        }
    }
}
```

---

### 4. Zellij Configuration

Main Zellij config with keybinds, custom theme, and layout reference.

**File:** `~/.config/zellij/config.kdl`

```kdl
default_layout "main"
default_shell "zsh"
theme "mono-cyan"
pane_frames true
copy_on_select true
scroll_buffer_size 10000

keybinds clear-defaults=false {
    normal {
        bind "Alt 1" { GoToTab 1; }
        bind "Alt 2" { GoToTab 2; }
        bind "Alt n"  { NewTab; }
        bind "Alt x"  { CloseFocus; }
        bind "Alt f"  { ToggleFocusFullscreen; }
        bind "Alt h"  { MoveFocusOrTab "Left"; }
        bind "Alt l"  { MoveFocusOrTab "Right"; }
        bind "Alt j"  { MoveFocus "Down"; }
        bind "Alt k"  { MoveFocus "Up"; }
        bind "Ctrl q" { Quit; }
    }
}

themes {
    mono-cyan {
        fg         "#d0d0d0"
        bg         "#0e0e0e"
        black      "#0e0e0e"
        red        "#d0d0d0"
        green      "#00cccc"
        yellow     "#d0d0d0"
        blue       "#00cccc"
        magenta    "#d0d0d0"
        cyan       "#00cccc"
        white      "#ffffff"
        orange     "#d0d0d0"
    }
}
```

**Keybind reference:**

| Bind | Action |
|---|---|
| `Alt+1` | Work tab |
| `Alt+2` | Monitor tab |
| `Alt+j / Alt+k` | Focus down / up |
| `Alt+f` | Toggle fullscreen on focused pane |
| `Alt+x` | Close focused pane |
| `Alt+n` | New tab |
| `Ctrl+q` | Quit Zellij |

---

### 5. Login Launch Sequence

A script that displays a centred keybind reminder on login, waits for a keypress, then launches Zellij. Centering is calculated at runtime from live terminal dimensions.

**File:** `/usr/local/bin/zj-start`

```bash
#!/bin/bash

CYAN='\033[1;36m'
WHITE='\033[1;37m'
GREY='\033[0;37m'
DIM='\033[2;37m'
RESET='\033[0m'

clear

COLS=$(tput cols | tr -dc '0-9')
TERM_LINES=$(tput lines | tr -dc '0-9')
COLS=${COLS:-80}
TERM_LINES=${TERM_LINES:-24}

BOX_WIDTH=44
CONTENT_LINES=18

H_PAD=$(( (COLS - BOX_WIDTH) / 2 ))
V_PAD=$(( (TERM_LINES - CONTENT_LINES) / 2 ))
[[ $H_PAD -lt 0 ]] && H_PAD=0
[[ $V_PAD -lt 0 ]] && V_PAD=0

P=""
for ((i=0; i<H_PAD; i++)); do P+=" "; done

{
    for ((i=0; i<V_PAD; i++)); do printf '\n'; done

    printf "${P}${CYAN}╭─────────────────────────────────────────╮${RESET}\n"
    printf "${P}${CYAN}│${WHITE}           zellij keybinds               ${CYAN}│${RESET}\n"
    printf "${P}${CYAN}├────────────────────────┬────────────────┤${RESET}\n"
    printf "${P}${CYAN}│${WHITE}  navigation            ${CYAN}│${RESET}                ${CYAN}│${RESET}\n"
    printf "${P}${CYAN}│${GREY}  alt+1                 ${CYAN}│${DIM}  work tab      ${CYAN}│${RESET}\n"
    printf "${P}${CYAN}│${GREY}  alt+2                 ${CYAN}│${DIM}  monitor tab   ${CYAN}│${RESET}\n"
    printf "${P}${CYAN}│${GREY}  alt+j / alt+k         ${CYAN}│${DIM}  focus down/up ${CYAN}│${RESET}\n"
    printf "${P}${CYAN}├────────────────────────┼────────────────┤${RESET}\n"
    printf "${P}${CYAN}│${WHITE}  panes                 ${CYAN}│${RESET}                ${CYAN}│${RESET}\n"
    printf "${P}${CYAN}│${GREY}  alt+f                 ${CYAN}│${DIM}  fullscreen    ${CYAN}│${RESET}\n"
    printf "${P}${CYAN}│${GREY}  alt+x                 ${CYAN}│${DIM}  close pane    ${CYAN}│${RESET}\n"
    printf "${P}${CYAN}│${GREY}  alt+n                 ${CYAN}│${DIM}  new tab       ${CYAN}│${RESET}\n"
    printf "${P}${CYAN}├────────────────────────┼────────────────┤${RESET}\n"
    printf "${P}${CYAN}│${WHITE}  session               ${CYAN}│${RESET}                ${CYAN}│${RESET}\n"
    printf "${P}${CYAN}│${GREY}  ctrl+q                ${CYAN}│${DIM}  quit          ${CYAN}│${RESET}\n"
    printf "${P}${CYAN}╰────────────────────────┴────────────────╯${RESET}\n"
    printf "\n"
    printf "${P}${DIM}    press any key to launch...${RESET}\n"

    read -n 1 -s -t 30
} 2>/dev/null

exec zellij --layout main
```

**Shell alias** (in `~/.zshrc`):
```bash
alias zj="/usr/local/bin/zj-start"
```

---

### 6. Sway Autolaunch Integration

The Sway config was updated to launch Kitty with the `zj-start` script on login. The original command structure was preserved so that Sway exits cleanly when Kitty closes.

**File:** `~/.config/sway/config`

**Line to find and replace:**
```
exec sh -c 'kitty; swaymsg exit'
```

**Replaced with:**
```
exec sh -c 'kitty bash /usr/local/bin/zj-start; swaymsg exit'
```

Note: `bash` is passed explicitly to bypass any potential shebang parsing issues.

---

### 7. lnav Theme

Custom lnav theme matching the workspace colour scheme. Status bars pull cyan, log levels are differentiated across white/grey/cyan, and the cursor/selection use a dark cyan background.

**File:** `~/.config/lnav/config.json`

```json
{
    "$schema": "https://lnav.org/schemas/config-v1.schema.json",
    "ui": {
        "theme": "mono-cyan",
        "theme-defs": {
            "mono-cyan": {
                "status-bar": {
                    "style": {
                        "color": "#0e0e0e",
                        "background-color": "#00cccc"
                    },
                    "alert-style": {
                        "color": "#0e0e0e",
                        "background-color": "#00cccc"
                    },
                    "warn-style": {
                        "color": "#0e0e0e",
                        "background-color": "#00cccc"
                    }
                },
                "log-level-styles": {
                    "error":   { "color": "#ffffff", "bold": true },
                    "warning": { "color": "#d0d0d0" },
                    "info":    { "color": "#00cccc" },
                    "debug":   { "color": "#888888" },
                    "trace":   { "color": "#666666" }
                },
                "styles": {
                    "text":             { "color": "#d0d0d0", "background-color": "#0e0e0e" },
                    "alt-text":         { "color": "#aaaaaa", "background-color": "#0e0e0e" },
                    "header":           { "color": "#00cccc", "bold": true },
                    "h1":               { "color": "#00cccc", "bold": true },
                    "h2":               { "color": "#00cccc" },
                    "identifier":       { "color": "#00cccc" },
                    "cursor-line":      { "color": "#ffffff", "background-color": "#0a2a2a" },
                    "selected-text":    { "color": "#0e0e0e", "background-color": "#00cccc" },
                    "highlighted-line": { "background-color": "#0a2a2a" },
                    "ok":               { "color": "#00cccc", "bold": true },
                    "error":            { "color": "#ffffff", "bold": true },
                    "hidden":           { "color": "#555555" },
                    "hyperlink":        { "color": "#00cccc", "underline": true }
                }
            }
        }
    }
}
```

---

### 8. btop Theme

Custom btop theme. All box borders pull cyan, graphs use a dark-to-cyan gradient, used memory is grey-scale to visually distinguish it from free/cached.

**File:** `~/.config/btop/themes/mono-cyan.theme`

```bash
theme[main_bg]="#0e0e0e"
theme[main_fg]="#d0d0d0"
theme[title]="#00cccc"
theme[hi_bg]="#0a2a2a"
theme[selected_bg]="#0a2a2a"
theme[selected_fg]="#ffffff"
theme[inactive_fg]="#555555"
theme[graph_text]="#d0d0d0"
theme[proc_misc]="#00cccc"
theme[cpu_box]="#00cccc"
theme[mem_box]="#00cccc"
theme[net_box]="#00cccc"
theme[proc_box]="#00cccc"
theme[div_line]="#2a2a2a"
theme[cpu_start]="#003333"
theme[cpu_mid]="#006666"
theme[cpu_end]="#00cccc"
theme[temp_start]="#555555"
theme[temp_mid]="#888888"
theme[temp_end]="#00cccc"
theme[free_start]="#004444"
theme[free_mid]="#007777"
theme[free_end]="#00aaaa"
theme[used_start]="#2a2a2a"
theme[used_mid]="#555555"
theme[used_end]="#888888"
theme[cached_start]="#002a2a"
theme[cached_mid]="#004444"
theme[cached_end]="#006666"
theme[upload_start]="#003333"
theme[upload_mid]="#006666"
theme[upload_end]="#00cccc"
theme[download_start]="#002222"
theme[download_mid]="#004a4a"
theme[download_end]="#008888"
theme[process_start]="#003333"
theme[process_mid]="#006666"
theme[process_end]="#00cccc"
```

Activate in `~/.config/btop/btop.conf`:
```
color_theme = "mono-cyan"
```

---

### 9. Yazi Theme

Custom Yazi theme. Directories and executable files are cyan, archives are dimmed, media files are mid-grey. All UI chrome (borders, status bar, mode indicators, input prompts) follows the cyan accent.

**File:** `~/.config/yazi/theme.toml`

```toml
[manager]
cwd                     = { fg = "#00cccc" }
hovered                 = { fg = "#0e0e0e", bg = "#00cccc" }
preview_hovered         = { underline = true }
find_keyword            = { fg = "#00cccc", bold = true }
find_position           = { fg = "#0e0e0e", bg = "#00cccc" }
marker_selected         = { fg = "#00cccc", bg = "#00cccc" }
marker_copied           = { fg = "#888888", bg = "#888888" }
marker_cut              = { fg = "#ffffff", bg = "#ffffff" }
tab_active              = { fg = "#0e0e0e", bg = "#00cccc" }
tab_inactive            = { fg = "#888888", bg = "#1a1a1a" }
tab_width               = 1
count_copied            = { fg = "#0e0e0e", bg = "#888888" }
count_cut               = { fg = "#0e0e0e", bg = "#ffffff" }
border_symbol           = "│"
border_style            = { fg = "#00cccc" }

[status]
separator_open          = ""
separator_close         = ""
separator_style         = { fg = "#1a1a1a", bg = "#1a1a1a" }
mode_normal             = { fg = "#0e0e0e", bg = "#00cccc", bold = true }
mode_select             = { fg = "#0e0e0e", bg = "#888888", bold = true }
mode_unset              = { fg = "#0e0e0e", bg = "#555555", bold = true }
progress_label          = { fg = "#ffffff", bold = true }
progress_normal         = { fg = "#00cccc", bg = "#1a1a1a" }
progress_error          = { fg = "#ffffff", bg = "#1a1a1a" }
perm_type               = { fg = "#00cccc" }
perm_read               = { fg = "#d0d0d0" }
perm_write              = { fg = "#888888" }
perm_exec               = { fg = "#00cccc", bold = true }
perm_sep                = { fg = "#333333" }

[input]
border                  = { fg = "#00cccc" }
title                   = { fg = "#00cccc" }
value                   = { fg = "#d0d0d0" }
selected                = { reversed = true }

[select]
border                  = { fg = "#00cccc" }
active                  = { fg = "#00cccc", bold = true }
inactive                = { fg = "#888888" }

[tasks]
border                  = { fg = "#00cccc" }
title                   = { fg = "#00cccc" }
hovered                 = { underline = true }

[which]
mask                    = { bg = "#0e0e0e" }
cand                    = { fg = "#00cccc" }
rest                    = { fg = "#555555" }
desc                    = { fg = "#d0d0d0" }
separator               = "  "
separator_style         = { fg = "#333333" }

[notify]
title_info              = { fg = "#00cccc" }
title_warn              = { fg = "#d0d0d0" }
title_error             = { fg = "#ffffff", bold = true }

[help]
on                      = { fg = "#00cccc" }
exec                    = { fg = "#d0d0d0" }
desc                    = { fg = "#888888" }
hovered                 = { bg = "#0a2a2a", bold = true }
footer                  = { fg = "#0e0e0e", bg = "#00cccc" }

[filetype]
rules = [
  { mime = "inode/directory",             fg = "#00cccc", bold = true },
  { name = "*.sh",                        fg = "#00cccc" },
  { name = "*.bash",                      fg = "#00cccc" },
  { name = "*.py",                        fg = "#00cccc" },
  { mime = "application/zip",             fg = "#666666" },
  { mime = "application/x-tar",          fg = "#666666" },
  { mime = "application/x-bzip2",        fg = "#666666" },
  { mime = "application/x-7z-compressed",fg = "#666666" },
  { mime = "application/gzip",           fg = "#666666" },
  { mime = "image/*",                    fg = "#aaaaaa" },
  { mime = "video/*",                    fg = "#aaaaaa" },
  { mime = "audio/*",                    fg = "#aaaaaa" },
  { mime = "text/*",                     fg = "#d0d0d0" },
]
```

---

### 10. ly Display Manager

Colour values in ly are defined as hex. The config was updated manually by the user to pull the UI into the cyan palette.

**File:** `/etc/ly/config.ini`

---

## Errors and Resolutions

### Error 1 — zj-start: No such file or directory
**Message:** `failed to launch child "/usr/local/bin/zj-start" with error: no such file or directory`

**Cause:** The file was not created before the sway config was updated to reference it.

**Resolution:** Created the file with `sudo nano /usr/local/bin/zj-start` and set executable bit with `sudo chmod +x /usr/local/bin/zj-start`.

---

### Error 2 — Sway exec format broke launch
**Cause:** The original Sway exec line was `exec sh -c 'kitty; swaymsg exit'`. Replacing it with a bare `exec kitty /usr/local/bin/zj-start` dropped the `swaymsg exit` chain, breaking automatic logout on close and also breaking the script path resolution.

**Resolution:** Preserved the original `sh -c` wrapper:
```
exec sh -c 'kitty bash /usr/local/bin/zj-start; swaymsg exit'
```
`bash` is passed explicitly to bypass shebang parsing entirely.

---

### Error 3 — H_PAD invalid number (tput hidden characters)
**Message:** `invalid number` on the `H_PAD=$(( ... ))` arithmetic line.

**Cause:** `tput cols` was returning the terminal width with a hidden carriage return character appended, making the value non-numeric for arithmetic expansion.

**Resolution:** Strip non-digit characters at source:
```bash
COLS=$(tput cols | tr -dc '0-9')
TERM_LINES=$(tput lines | tr -dc '0-9')
```
Fallback defaults added in case tput returns empty:
```bash
COLS=${COLS:-80}
TERM_LINES=${TERM_LINES:-24}
```

---

### Error 4 — printf '%*s' invalid number
**Message:** `invalid number` on `P=$(printf '%*s' "$H_PAD" '')`

**Cause:** The `%*s` dynamic width specifier in printf was incompatible with how the variable was being passed in this shell context.

**Resolution:** Replaced with a direct bash loop:
```bash
P=""
for ((i=0; i<H_PAD; i++)); do P+=" "; done
```

---

### Error 5 — Python3 SyntaxError
**Message:** `SyntaxError: invalid syntax` on `printf(' ' * )`

**Cause:** An intermediate attempt used `python3 -c "print(' ' * $H_PAD)"` to generate the padding string. When `H_PAD` was empty, the substitution produced malformed Python.

**Resolution:** Removed python3 entirely. Replaced with the pure bash loop (see Error 4 resolution).

---

### Error 6 — Script blocked login
**Cause:** Combined errors in the centering logic caused the script to crash before reaching `exec zellij`. Since Kitty exited immediately, `swaymsg exit` fired, logging the user out instantly.

**Resolution:**
- Wrapped the entire display block in `{ } 2>/dev/null` so any error is silently swallowed
- Added a 30-second timeout to the `read` call: `read -n 1 -s -t 30`
- Moved `exec zellij --layout main` outside the block so it always runs regardless of display errors
- Accessed recovery via TTY: `Ctrl+Alt+F2`

---

### Error 7 — H_pad vs H_PAD (variable case mismatch)
**Cause:** Bash variable names are case-sensitive. The variable was defined as `H_PAD` but referenced in one location as `H_pad`, causing an empty value to be used in arithmetic.

**Resolution:** Corrected to `H_PAD` throughout. No other changes required.

---

### Known Issue — lnav empty boxes in header
**Cause:** lnav renders certain Unicode characters in its header UI that fall outside the coverage of JetBrainsMono Nerd Font. This was present before any custom theming was applied.

**Status:** Not resolved. The issue is cosmetic and does not affect log viewing functionality. lnav does not expose a configuration option to replace these characters without recompiling. An alternative is to replace lnav with `tail -f` in the server-log script, which produces clean output with no UI chrome.

---

## Key File Paths

| File | Purpose |
|---|---|
| `~/.config/sway/config` | Sway compositor config — autolaunch line lives here |
| `/usr/local/bin/sway-session` | Sway wrapper script (pre-existing, redirects logs) |
| `/usr/local/bin/zj-start` | Login launch script — keybind display + zellij launch |
| `/usr/local/bin/server-log` | Game server log auto-detection script |
| `~/.config/zellij/config.kdl` | Zellij main config — keybinds, theme, defaults |
| `~/.config/zellij/layouts/main.kdl` | Zellij two-tab layout definition |
| `~/.config/lazygit/config.yml` | lazygit theme and editor config |
| `~/.config/lnav/config.json` | lnav custom colour theme |
| `~/.config/btop/themes/mono-cyan.theme` | btop custom colour theme |
| `~/.config/btop/btop.conf` | btop config — references active theme |
| `~/.config/yazi/theme.toml` | Yazi custom colour theme |
| `/etc/ly/config.ini` | ly display manager config |
| `~/minecraft-server/logs/latest.log` | Minecraft server log |
| `~/arma-server/logs/latest.log` | Arma 3 server log |
| `~/.zshrc` | Shell config — aliases and environment variables |
| `~/.config/sway/sway.log` | Sway runtime log output |
