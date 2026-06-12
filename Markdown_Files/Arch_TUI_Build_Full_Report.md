# Arch Linux TUI Build — Full Session Report

**Sessions:** 1–3  
**Machine:** Arch Linux server (Lenovo), portrait monitor, keyboard-only operation  
**Overall Goal:** Replace bare zsh/tmux setup with a full, themed TUI workspace

---

## 1. Objectives

- Replace tmux with Zellij as the terminal multiplexer
- Install and configure a curated set of TUI tools for server management
- Establish a lightweight display layer (Wayland) to unlock full TUI capabilities including Nerd Font icons and image previews
- Maintain a minimal, non-bloated system footprint
- Design everything around a portrait monitor and keyboard-only workflow
- Adopt a consistent **white / grey / cyan** visual aesthetic across all tools
- Build a two-tab Zellij layout optimised for portrait orientation
- Wire all tools into a coherent, keyboard-driven workspace
- Auto-detect the active game server and surface its logs in the monitoring tab
- Display a keybind reminder on login before the workspace launches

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
| Editor preference | nano |
| Game servers | Minecraft (Java), Arma 3 — run as systemd services, never both at once |

---

## 3. Technologies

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
| `fzf` | Fuzzy finder, wired to `Ctrl+R` for shell history |
| `zoxide` | Smart `cd` replacement — `z` command |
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
| `~/.zshrc` | Zsh config — fzf, zoxide, starship init, aliases |
| `~/.zprofile` | Login shell config — TTY cleanup on session end |
| `~/.config/sway/config` | Sway compositor config — output, launch chain, keybinds |
| `~/.config/sway/sway.log` | Sway runtime log (redirected from stdout/stderr) |
| `~/.config/kitty/kitty.conf` | Kitty terminal config — font, font size |
| `~/.config/starship.toml` | Starship prompt config |
| `~/.config/zellij/config.kdl` | Zellij main config — keybinds, theme, defaults |
| `~/.config/zellij/layouts/main.kdl` | Zellij two-tab layout definition |
| `~/.config/yazi/yazi.toml` | Yazi file manager config — layout, preview, opener rules |
| `~/.config/yazi/theme.toml` | Yazi custom colour theme |
| `~/.config/lazygit/config.yml` | lazygit theme and editor config |
| `~/.config/lnav/config.json` | lnav custom colour theme |
| `~/.config/btop/themes/mono-cyan.theme` | btop custom colour theme |
| `~/.config/btop/btop.conf` | btop config — references active theme |
| `/usr/local/bin/sway-session` | Sway wrapper script — called by ly, redirects logs |
| `/usr/local/bin/zj-start` | Login launch script — keybind display + zellij launch |
| `/usr/local/bin/server-log` | Game server log auto-detection script |
| `/usr/share/wayland-sessions/sway.desktop` | ly session entry — modified to call wrapper |
| `/etc/ly/config.ini` | ly display manager config — updated to cyan palette |
| `/etc/systemd/journald.conf` | Journald config — `ForwardToConsole=no` |
| `/etc/sysctl.d/99-quiet.conf` | Kernel printk suppression |
| `~/minecraft-server/logs/latest.log` | Minecraft server log |
| `~/arma-server/logs/latest.log` | Arma 3 server log |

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

**`~/.config/sway/config`** — output set to black background, 90° portrait rotation, kitty launched fullscreen; bar block commented out entirely; `exec` chain structured so sway exits cleanly when kitty closes.

**`~/.config/kitty/kitty.conf`** — JetBrainsMono Nerd Font set as primary font.

**`~/.zprofile`** — conditional block added: if not in an active Wayland session on VT1, clear terminal and exit (cleans up TTY on logout).

**`/usr/local/bin/sway-session`** — wrapper script created via heredoc; redirects sway stdout/stderr to `~/.config/sway/sway.log`.

**`/usr/share/wayland-sessions/sway.desktop`** — `Exec=` updated to call `/usr/local/bin/sway-session` by full path.

**`/etc/systemd/journald.conf`** — `ForwardToConsole=no` added under `[Journal]`.

**`/etc/sysctl.d/99-quiet.conf`** — `kernel.printk = 3 3 3 3` to suppress kernel messages on TTY.

### Custom Aliases
```bash
alias rldswy='swaymsg reload'    # added to ~/.zshrc
```

---

## 6. Errors Encountered — Phase 1

### E1 — Exit drops to sway desktop, no escape without mouse
**Symptom:** Typing `exit` in kitty closed the terminal but left the user stranded in sway.  
**Cause:** `exec $term` in sway config launched kitty but took no action on close.  
**Fix:** Changed exec line to chain commands so sway exits when kitty closes:
```
exec sh -c 'kitty; swaymsg exit'
```
Simplified `$mod+Shift+e` to `exec swaymsg exit` directly, removing the default confirmation dialog that required mouse interaction.

---

### E2 — Sway desktop briefly visible on login before kitty loads
**Symptom:** A flash of the sway taskbar/desktop visible before kitty appeared.  
**Cause:** Default sway bar block still active; background not set to black.  
**Fix 1:** Added `output * bg #000000 solid_color` to sway config.  
**Fix 2:** Commented out the entire `bar { ... }` block.  
**Note:** `swaybg` was not installed initially, causing the background directive to silently fail. Installed separately with `sudo pacman -S swaybg`.

---

### E3 — Wayland/sway logs visible on logout before ly reappears
**Symptom:** A screen full of log output visible for ~1 second after exiting kitty, before ly's login screen appeared.  
**Root cause investigation (multi-step):**

- **Attempt 1:** Log redirect added to `.zprofile` — file never created; `.zprofile` is not sourced when ly starts sway directly via the `.desktop` file.
- **Attempt 2:** `ForwardToConsole=no` and `kernel.printk` applied — had no effect; logs were sway's own stdout/stderr, not kernel or journal messages.
- **Attempt 3:** Wrapper script `/usr/local/bin/sway-session` created and `.desktop` updated. Log file still not created; `Exec=` line lacked full path.
- **Attempt 4:** Updated to full path. Script still not executing — `no such file or directory` error from `/etc/ly/setup.sh`. File had been created with nano and contained formatting issues (likely CRLF or bad shebang) preventing kernel execution.  
**Fix:** Recreated script using heredoc to guarantee clean line endings, then `chmod +x`. This resolved the issue.

**Additional finding:** `.zprofile` had `rw-r--r--` permissions (no execute bit). Corrected with `chmod +x`. Note: execute permission is not required for a sourced zsh file, but is not harmful.

---

### E4 — Xwayland and swayidle errors in sway.log
**Symptom:** Log entries: `Cannot find Xwayland binary` and `swayidle: command not found`.  
**Cause:** Default sway config references both; neither is installed.  
**Fix:** Commented out Xwayland and swayidle lines in `~/.config/sway/config`. Neither is needed (no X11 apps, no idle management).

---

### E5 — `.zprofile` conditional had `$` instead of `&&`
**Symptom:** TTY cleanup block in `.zprofile` not functioning.  
**Cause:** Typo — `$` used instead of `&&` in the conditional.  
**Fix:** Corrected to `if [ -z "$WAYLAND_DISPLAY" ] && [ "$XDG_VTNR" -eq 1 ]`.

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

**`~/.zshrc`** — added init lines for starship, fzf key-bindings and completion, and zoxide.

**`~/.config/starship.toml`** — custom minimal prompt: `user@hostname ~/current/dir ❯`. White/grey/cyan only, no Nerd Font glyphs, username + hostname + directory. Default config's Nerd Font glyph separators were rendering as red boxes before this was replaced.

---

## 9. Phase 4 — Initial Tool Configuration

### btop
Configured via built-in TUI options menu (`Esc`). Key settings: `proc_sorting` → `cpu lazy` (surfaces active game server processes); `update_ms` → `1000`.

### yazi — `~/.config/yazi/yazi.toml`
Layout ratio set to `[0, 2, 3]` (hides parent panel — two-column current/preview) to reduce cramping on the portrait monitor. Default `[1, 3, 4]` was too tight. nano set as editor for text files. `image_protocol` set to `kitty`.

---

## 10. Phase 5 — Workspace Integration

### lazygit — `~/.config/lazygit/config.yml`
Configured with a minimal theme matching the workspace aesthetic. Cyan active borders, white inactive borders, cyan selection highlights. `mouseFeatures: false`. nano set as editor via `editPreset`.

---

### Server Log Detection Script — `/usr/local/bin/server-log`
Script that detects which game server is currently active via systemd and opens its log with lnav. Polls every 5 seconds when neither server is running, displaying a cyan status box. Since only one server runs at a time, this drives the log pane in the monitoring tab dynamically.

Log paths:
- Minecraft: `~/minecraft-server/logs/latest.log`
- Arma 3: `~/arma-server/logs/latest.log`

Verify systemd unit names with:
```bash
systemctl list-units --type=service | grep -E 'mine|arma'
```

---

### Zellij Layout — `~/.config/zellij/layouts/main.kdl`
Two-tab portrait-optimised layout. All splits are horizontal (top/bottom) to use the tall portrait screen.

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

---

### Zellij Config — `~/.config/zellij/config.kdl`
Default layout set to `main`, default shell `zsh`, custom `mono-cyan` theme inline. Keybinds:

| Bind | Action |
|---|---|
| `Alt+1` | Work tab |
| `Alt+2` | Monitor tab |
| `Alt+j / Alt+k` | Focus down / up |
| `Alt+h / Alt+l` | Focus or tab left / right |
| `Alt+f` | Toggle fullscreen on focused pane |
| `Alt+x` | Close focused pane |
| `Alt+n` | New tab |
| `Ctrl+q` | Quit Zellij |

---

### Login Launch Script — `/usr/local/bin/zj-start`
Displays a centred keybind reminder on login, waits for a keypress (30-second timeout), then launches Zellij. Centering is calculated at runtime from live terminal dimensions. Display block wrapped in `{ } 2>/dev/null`; `exec zellij --layout main` placed outside the block so it always runs regardless of display errors.

Shell alias added to `~/.zshrc`:
```bash
alias zj='/usr/local/bin/zj-start'
```

---

### Sway Autolaunch Update — `~/.config/sway/config`
The `exec` line was updated to pass `zj-start` into kitty on launch. The `sh -c` wrapper and `swaymsg exit` chain were preserved:
```
exec sh -c 'kitty bash /usr/local/bin/zj-start; swaymsg exit'
```
`bash` is passed explicitly to bypass shebang parsing.

---

### lnav Theme — `~/.config/lnav/config.json`
Custom `mono-cyan` theme. Status bars pull cyan, log levels differentiated across white/grey/cyan, cursor/selection use a dark cyan background. Theme referenced as `"theme": "mono-cyan"` in the `ui` block.

---

### btop Theme — `~/.config/btop/themes/mono-cyan.theme`
Custom theme. All box borders cyan, graphs use a dark-to-cyan gradient, used memory is greyscale to visually distinguish it from free/cached. Activated via `color_theme = "mono-cyan"` in `~/.config/btop/btop.conf`.

---

### Yazi Theme — `~/.config/yazi/theme.toml`
Custom theme. Directories and executable files cyan, archives dimmed, media files mid-grey. All UI chrome (borders, status bar, mode indicators, input prompts) follows the cyan accent. See Phase 6 for parse errors encountered during authoring.

---

### ly Display Manager — `/etc/ly/config.ini`
Colour values updated manually by user to pull ly's UI into the cyan palette. Values are defined as hex in this file.

---

## 11. Errors Encountered — Phase 5

### E6 — zj-start: No such file or directory
**Message:** `failed to launch child "/usr/local/bin/zj-start": no such file or directory`  
**Cause:** The file was not created before the sway config was updated to reference it.  
**Fix:** Created with `sudo nano /usr/local/bin/zj-start`; set executable bit with `sudo chmod +x`.

---

### E7 — Sway exec format broke launch
**Cause:** Replacing the original exec line with `exec kitty /usr/local/bin/zj-start` dropped the `swaymsg exit` chain and broke script path resolution.  
**Fix:** Preserved the `sh -c` wrapper with explicit `bash`:
```
exec sh -c 'kitty bash /usr/local/bin/zj-start; swaymsg exit'
```

---

### E8 — H_PAD invalid number (tput hidden characters)
**Message:** `invalid number` on the `H_PAD=$(( ... ))` arithmetic line.  
**Cause:** `tput cols` returned the terminal width with a hidden carriage return appended.  
**Fix:** Strip non-digit characters at source:
```bash
COLS=$(tput cols | tr -dc '0-9')
TERM_LINES=$(tput lines | tr -dc '0-9')
COLS=${COLS:-80}
TERM_LINES=${TERM_LINES:-24}
```

---

### E9 — printf '%*s' invalid number
**Message:** `invalid number` on `P=$(printf '%*s' "$H_PAD" '')`  
**Cause:** `%*s` dynamic width specifier incompatible with how the variable was passed.  
**Fix:** Replaced with a direct bash loop:
```bash
P=""
for ((i=0; i<H_PAD; i++)); do P+=" "; done
```

---

### E10 — Python3 SyntaxError
**Message:** `SyntaxError: invalid syntax` on `printf(' ' * )`  
**Cause:** An intermediate attempt used `python3 -c "print(' ' * $H_PAD)"`. When `H_PAD` was empty, the substitution produced malformed Python.  
**Fix:** Removed python3 entirely; replaced with the pure bash loop from E9.

---

### E11 — Script blocked login
**Cause:** Combined errors in centering logic caused the script to crash before reaching `exec zellij`. Kitty exited immediately, `swaymsg exit` fired, logging the user out instantly.  
**Fix:** Wrapped entire display block in `{ } 2>/dev/null`; added `read -n 1 -s -t 30` timeout; moved `exec zellij` outside the block. Recovery accessed via TTY2 (`Ctrl+Alt+F2`).

---

### E12 — H_pad vs H_PAD (variable case mismatch)
**Cause:** Variable defined as `H_PAD` but referenced in one location as `H_pad`.  
**Fix:** Corrected to `H_PAD` throughout.

---

### Known Issue — lnav empty boxes in header
**Cause:** lnav renders certain Unicode characters in its header UI that fall outside JetBrainsMono Nerd Font's coverage.  
**Status:** Not resolved. Cosmetic only; does not affect log viewing. lnav does not expose a config option to replace these characters without recompiling. Alternative: replace lnav with `tail -f` in the server-log script for clean output with no UI chrome.

---

## 12. Phase 6 — Yazi Theme Debugging

### Scope
Resolving TOML parse errors that prevented yazi from loading `~/.config/yazi/theme.toml`.

### Error 1 — Invalid `name` key in `[filetype]` rules

**Error message:**
```
TOML parse error at line 94, column 3
at least one of 'url' or 'mime' must be specified
```

**Cause:** Filetype rules used `name` as the matcher key for glob-pattern filename matching. Yazi's schema only accepts `mime` or `url`.

**Fix:** Replaced `name` with `url` in all three affected rules (`*.sh`, `*.bash`, `*.py`). The `url` key accepts glob patterns and matches against the file's path/filename.

---

### Error 2 — `tab_width` in wrong config file

**Error message:**
```
data did not match any variant of untagged enum CustomField
```

**Cause:** `tab_width = 1` was placed inside `theme.toml`. Yazi's theme schema only accepts style objects (`fg`, `bg`, `bold`, etc.) as values in `[manager]`. An integer does not match any expected style variant. Additionally, `tab_width` is a layout/behavior setting, not a style setting.

**Fix:**
- Removed `tab_width = 1` from `theme.toml`.
- Added the equivalent to `~/.config/yazi/yazi.toml` under `[manager]` using the correct key name: `tab_size = 1`. Note: the correct key in `yazi.toml` is `tab_size`, not `tab_width`.

---

## 13. Notes and Observations

- ly starts sway directly via `/usr/share/wayland-sessions/sway.desktop` — it does not source `.zprofile` or any login shell config. Any session-level configuration must go through the `.desktop` file or a wrapper script.
- `swaybg` is a separate package from `sway` on Arch and must be explicitly installed for `output * bg` directives to work.
- Scripts created with nano may introduce formatting issues that prevent kernel execution. When creating executable scripts, prefer heredoc construction or verify with `file <script>` to confirm encoding.
- Yazi's `theme.toml` schema is strict — every value in the manager, status, and overlay sections must be a style object. Scalar types (integers, plain strings) will throw enum parse errors unless they are expected literals (e.g. `border_symbol`, `separator`).
- Keep styling in `theme.toml` and layout/behavior settings in `yazi.toml`. Mixing them causes parse failures.
- In yazi filetype rules: use `mime` for broad type matching (e.g. `image/*`) and `url` for filename glob patterns (e.g. `*.py`).
- The `.zprofile` auto-start block is currently inert for the sway session but retained as a fallback for TTY sessions on other virtual terminals.
- Remaining visual artifact: brief blinking underscore cursor during ly→sway handoff. Suppressible via `vt.global_cursor_default=0` kernel parameter if desired.
