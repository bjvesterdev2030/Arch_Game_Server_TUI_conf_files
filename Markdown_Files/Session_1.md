# Arch Linux TUI Build — Session Report

**Date:** 2026-05-19  
**Machine:** Arch Linux server (Lenovo), portrait monitor, keyboard-only operation  
**Session Goal:** Replace bare zsh/tmux setup with a full TUI environment

---

## 1. Objectives

- Replace tmux with zellij as the terminal multiplexer
- Install and configure a curated set of TUI tools for server management
- Establish a lightweight display layer (Wayland) to unlock full TUI capabilities including Nerd Font icons and image previews
- Maintain a minimal, non-bloated system footprint
- Design everything around a portrait monitor and keyboard-only workflow
- Adopt a consistent minimal white/grey/cyan visual aesthetic across all tools

---

## 2. System Context

| Property | Detail |
|---|---|
| OS | Arch Linux |
| Shell | zsh |
| Previous multiplexer | tmux (auto-launched from `.zshrc`) |
| Monitor | Portrait orientation, connected directly (no remote) |
| Display manager | ly |
| Input | Keyboard only, no mouse |
| AUR helper | yay (pre-installed) |
| Editor preference | nano (vim-familiar) |
| Game servers | Minecraft (Java), Arma 3 — run as systemd services |

---

## 3. Technologies Installed

### Display Layer
| Package | Purpose |
|---|---|
| `sway` | Lightweight Wayland compositor |
| `swaybg` | Background color/image handler for sway |
| `kitty` | GPU-accelerated terminal emulator with Kitty graphics protocol |
| `ttf-jetbrains-mono-nerd` | Nerd Font for icon rendering across TUI tools |

### TUI Tools
| Package | Purpose |
|---|---|
| `zellij` | Tmux replacement, terminal multiplexer with plugin support |
| `btop` | System monitor (CPU, memory, network, processes) |
| `yazi` | Terminal file manager with preview support |
| `lazygit` | Git TUI |
| `fzf` | Fuzzy finder, integrates with zsh history and other tools |
| `zoxide` | Smart `cd` replacement, learns frequently visited dirs |
| `ncdu` | Disk usage visualizer |
| `starship` | Cross-shell prompt |
| `lnav` | Log file viewer/navigator |
| `bandwhich` | Per-process network usage monitor |

### Preview Dependencies (for yazi)
| Package | Purpose |
|---|---|
| `unar` | Archive previews |
| `jq` | JSON previews |
| `fd` | Fast file finder |
| `ripgrep` | Fast content search |

---

## 4. Key File Paths

| File | Purpose |
|---|---|
| `~/.zshrc` | Zsh config — fzf, zoxide, starship init lines |
| `~/.zprofile` | Login shell config — TTY cleanup on session end |
| `~/.config/sway/config` | Sway compositor configuration |
| `~/.config/sway/sway.log` | Sway runtime log (redirected from stdout/stderr) |
| `~/.config/kitty/kitty.conf` | Kitty terminal configuration |
| `~/.config/starship.toml` | Starship prompt configuration |
| `~/.config/yazi/yazi.toml` | Yazi file manager configuration |
| `/usr/local/bin/sway-session` | Sway wrapper script (called by ly, redirects logs) |
| `/usr/share/wayland-sessions/sway.desktop` | Ly session entry — modified to call wrapper |
| `/etc/systemd/journald.conf` | Journald config — ForwardToConsole=no |
| `/etc/sysctl.d/99-quiet.conf` | Kernel printk suppression (applied, partial effect) |

---

## 5. Phase 1 — Display Foundation

### Objective
Install a minimal Wayland display layer so that Nerd Font icons and Kitty image previews function correctly. The machine had no display server — only zsh and tmux.

### Approach
- Install sway as a minimal Wayland compositor (no desktop environment)
- Install kitty as the terminal emulator (required for Kitty graphics protocol image previews in yazi)
- Configure sway to launch kitty fullscreen automatically on login
- Configure ly to auto-start sway as a Wayland session
- Handle portrait monitor rotation in sway config

### Configurations Applied

**`~/.config/sway/config` key entries:**
```
output * bg #000000 solid_color
output * transform 90
set $term kitty
exec sh -c 'kitty; swaymsg exit'
for_window [app_id="kitty"] fullscreen enable
```
Bar block commented out entirely (not needed with fullscreen kitty).

**`~/.config/kitty/kitty.conf`:**
```
font_family     JetBrainsMono Nerd Font
font_size       13.0
```

**`~/.zprofile`:**
```bash
if [ -z "$WAYLAND_DISPLAY" ] && [ "$XDG_VTNR" -eq 1 ]; then
  clear
  exit
fi
```

**`/usr/local/bin/sway-session`:**
```bash
#!/bin/bash
exec sway > $HOME/.config/sway/sway.log 2>&1
```

**`/usr/share/wayland-sessions/sway.desktop`:**
```
Exec=/usr/local/bin/sway-session
```

**`/etc/systemd/journald.conf`:**
```
[Journal]
ForwardToConsole=no
```

**`/etc/sysctl.d/99-quiet.conf`:**
```
kernel.printk = 3 3 3 3
```

### Custom Aliases
```bash
alias rldswy='swaymsg reload'   # added to ~/.zshrc
```

---

## 6. Errors Encountered — Phase 1

### E1 — Exit drops to sway desktop, no escape without mouse
**Symptom:** Typing `exit` in kitty closed the terminal but left the user stranded in sway with no way to proceed without a mouse.  
**Cause:** `exec $term` in sway config launched kitty but took no action on close.  
**Fix:** Changed exec line to chain commands:
```
exec sh -c 'kitty; swaymsg exit'
```
Also simplified `$mod+Shift+e` to `exec swaymsg exit` directly, removing the default confirmation dialog that required mouse interaction.

---

### E2 — Sway desktop briefly visible on login before kitty loads
**Symptom:** A flash of the sway taskbar/desktop visible for a fraction of a second before kitty appeared.  
**Cause (partial):** Default sway bar block still active. Background not set to black.  
**Fix 1:** Added `output * bg #000000 solid_color` to sway config.  
**Fix 2:** Commented out the entire `bar { ... }` block in sway config.  
**Note:** `swaybg` was not installed initially, causing the background line to silently fail. Installed separately with `sudo pacman -S swaybg`.

---

### E3 — Wayland/sway logs visible on logout before ly reappears
**Symptom:** A screen full of red/white log output visible for approximately one second after exiting kitty, before ly's login screen appeared.  
**Root cause investigation (multi-step):**

**Attempt 1:** Added sway log redirect in `.zprofile`:
```bash
exec sway > ~/.config/sway/sway.log 2>&1
```
Failed — `~/.config/sway/sway.log` was never created.

**Attempt 2:** Diagnosed that `.zprofile` was not being sourced because ly starts sway directly as a Wayland session via the `.desktop` file, bypassing the login shell entirely.  
Confirmed: `.zprofile` auto-start block was effectively dormant.

**Attempt 3:** Applied `ForwardToConsole=no` to journald config and `kernel.printk = 3 3 3 3` via sysctl. Neither resolved the issue — logs were sway's own stdout/stderr, not kernel or journal messages.

**Attempt 4:** Created wrapper script `/usr/local/bin/sway-session` and updated `/usr/share/wayland-sessions/sway.desktop` to call it. Log file still not created.

**Attempt 5:** Discovered `swaybg` was missing (fixed separately). Confirmed `.desktop` `Exec=` line was not using full path. Updated to `Exec=/usr/local/bin/sway-session`.

**Attempt 6:** Script still not executing. Error from `/etc/ly/setup.sh:107`: `no such file or directory: /usr/local/bin/sway-session`.  
**Cause:** Script had been created with nano and contained formatting issues (likely CRLF or bad shebang). The file appeared to exist but the kernel could not execute it due to the malformed interpreter line.  
**Fix:** Recreated script using heredoc to guarantee clean line endings:
```bash
sudo bash -c 'cat > /usr/local/bin/sway-session << '"'"'EOF'"'"'
#!/bin/bash
exec sway > $HOME/.config/sway/sway.log 2>&1
EOF'
sudo chmod +x /usr/local/bin/sway-session
```
This resolved the issue. Logs now redirect to `~/.config/sway/sway.log` and the TTY is clean on logout.

**Additional finding during E3:** `.zprofile` had been created with `rw-r--r--` permissions (no execute). Ran `chmod +x ~/.zprofile`. Note: execute permission is not actually required for a sourced zsh file, but it is not harmful.

---

### E4 — Xwayland and swayidle errors in sway.log
**Symptom:** Log entries showing:
```
Cannot find Xwayland binary "/usr/bin/Xwayland"
swayidle: command not found
```
**Cause:** Default sway config references both. Neither is installed.  
**Fix:** Commented out Xwayland and swayidle lines in `~/.config/sway/config`. Neither is needed for this use case (no X11 apps, no idle management required).

---

### E5 — `.zprofile` conditional had `$` instead of `&`
**Symptom:** Sway auto-start/cleanup block in `.zprofile` not functioning.  
**Cause:** Typo — `$` used instead of `&&` in the conditional.  
**Fix:** Corrected to:
```bash
if [ -z "$WAYLAND_DISPLAY" ] && [ "$XDG_VTNR" -eq 1 ]; then
```

---

## 7. Phase 2 — Tool Installation

All tools installed in a single pacman command:
```bash
sudo pacman -S zellij btop yazi lazygit fzf zoxide ncdu starship lnav bandwhich
```
Additional yazi preview dependencies:
```bash
sudo pacman -S unar jq fd ripgrep
```

---

## 8. Phase 3 — Shell Foundation

### zsh integrations added to `~/.zshrc`
```bash
# Starship prompt
eval "$(starship init zsh)"

# fzf
source /usr/share/fzf/key-bindings.zsh
source /usr/share/fzf/completion.zsh

# zoxide
eval "$(zoxide init zsh)"
```

### Starship configuration — `~/.config/starship.toml`
Design goals: minimal, white/grey/cyan accent, no Nerd Font glyphs, username + hostname + directory only.
```toml
format = "$username$hostname$directory$character"

[username]
style_user = "white bold"
style_root = "red bold"
format = "[$user]($style)"
show_always = true

[hostname]
style = "white dimmed"
format = "[@$hostname]($style) "
ssh_only = false

[directory]
style = "cyan bold"
format = "[$path]($style) "
truncation_length = 4
truncate_to_repo = false

[character]
success_symbol = "[❯](white bold)"
error_symbol = "[❯](red bold)"
```
Resulting prompt format: `user@hostname ~/current/dir ❯`

**Note on Starship red boxes:** Default starship config uses Nerd Font glyphs as status symbols and separators. These rendered as red boxes in the initial setup. Resolved by writing a custom config that uses no glyphs.

---

## 9. Phase 4 — Tool Configuration (Partial)

### btop
Configured via built-in TUI options menu (`esc`). Key settings:
- `proc_sorting` → `cpu lazy` (surfaces active game server processes)
- `update_ms` → `1000` (snappier refresh)
- Theme selected via `m` key cycling

### yazi — `~/.config/yazi/yazi.toml`
```toml
[manager]
ratio          = [0, 2, 3]
sort_by        = "natural"
sort_sensitive = false
sort_reverse   = false
show_hidden    = true

[preview]
image_protocol = "kitty"

[opener]
edit = [
  { run = 'nano "$@"', block = true },
]

[open]
rules = [
  { mime = "text/*", use = "edit" },
  { mime = "application/json", use = "edit" },
]
```
**Layout note:** Default three-column ratio `[1, 3, 4]` was too cramped on the portrait monitor. Changed to `[0, 2, 3]` to hide the parent panel, leaving a two-column current/preview layout. Under consideration: `[0, 1, 0]` for single-column if still cramped.

---

## 10. Remaining Work (Next Session)

| Item | Notes |
|---|---|
| yazi layout | Finalise ratio — `[0, 2, 3]` or `[0, 1, 0]` |
| lazygit | Minimal config, set nano as editor |
| zellij | Main event — design portrait-optimised layout tying all tools together |
| zellij startup | Auto-launch inside kitty on sway start |
| Overall integration | Ensure btop, yazi, lazygit accessible from zellij layout |

### Suggested Zellij Layout (Starting Point for Next Session)
Portrait monitor means vertical stacking is preferred over side-by-side panes. Proposed layout:
- Top pane: btop (system monitor, ~30% height)
- Main pane: shell / working area (~50% height)
- Bottom pane: secondary shell or log viewer (~20% height)
- Tabs or floating panes for yazi and lazygit

---

## 11. Notes and Observations

- ly display manager starts sway directly via `/usr/share/wayland-sessions/sway.desktop` — it does not source `.zprofile` or any login shell config. Any session-level configuration must go through the `.desktop` file or the wrapper script.
- `swaybg` is a separate package from `sway` on Arch and must be explicitly installed for `output * bg` directives to work.
- Scripts created with nano may introduce formatting issues that prevent kernel execution. When creating executable scripts, prefer heredoc construction or verify with `file <script>` to confirm encoding.
- The `.zprofile` auto-start block is currently inert for the sway session but retained as a fallback for TTY sessions on other virtual terminals.
- Remaining visual artifact: brief blinking underscore cursor during ly→sway handoff. Suppressible via `vt.global_cursor_default=0` kernel parameter if desired.
