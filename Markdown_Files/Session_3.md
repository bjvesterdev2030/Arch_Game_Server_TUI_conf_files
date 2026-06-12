# Yazi Theme Configuration — Session Report

**Date:** 2026-05-19
**Scope:** Authoring and debugging a custom `theme.toml` file for the Yazi terminal file manager.

---

## 1. Key Objectives

- Create a complete, custom visual theme for the **Yazi** terminal file manager using its `theme.toml` configuration file.
- Establish a consistent **cyan-on-dark** color palette (`#00cccc` accent, `#0e0e0e` background, `#888888` mid-tone, `#d0d0d0` foreground).
- Cover all major UI sections: manager panel, status bar, input/select dialogs, task viewer, which-key overlay, notifications, help screen, and filetype color rules.
- Resolve TOML parse errors that prevented yazi from loading the theme.

---

## 2. Technologies & Tools

| Technology | Role |
|---|---|
| **Yazi** | Terminal file manager (Rust-based); reads `theme.toml` for all UI colors and styles |
| **TOML** | Configuration language used by `theme.toml` and `yazi.toml` |
| **`theme.toml`** | Primary file edited — controls all visual styling in Yazi |
| **`yazi.toml`** | Secondary config file — controls layout/behavior settings (not styles) |

---

## 3. Color Palette Reference

| Role | Hex Value | Usage |
|---|---|---|
| Primary accent (cyan) | `#00cccc` | Borders, active items, hovered states, mode indicators |
| Background (near-black) | `#0e0e0e` | Base background, foreground text on cyan |
| Dark surface | `#1a1a1a` | Tab inactive background, status separator |
| Mid-tone grey | `#888888` | Inactive tabs, dimmed text, marker copied |
| Soft separator | `#333333` | Permission separators, which-key separator |
| Subtle teal hover | `#0a2a2a` | Help screen hovered background |
| Light foreground | `#d0d0d0` | General text, permissions read, input values |
| Dim archive color | `#666666` | Archive filetypes |
| Media grey | `#aaaaaa` | Image/video/audio filetypes |
| White | `#ffffff` | Marker cut, progress label, error titles |

---

## 4. Configuration Sections Covered

### `[manager]`
Styles for the main file browser pane.

```toml
[manager]
cwd = { fg = "#00cccc" }

hovered         = { fg = "#0e0e0e", bg = "#00cccc" }
preview_hovered = { underline = true }

find_keyword  = { fg = "#00cccc", bold = true }
find_position = { fg = "#0e0e0e", bg = "#00cccc" }

marker_selected = { fg = "#00cccc", bg = "#00cccc" }
marker_copied   = { fg = "#888888", bg = "#888888" }
marker_cut      = { fg = "#ffffff", bg = "#ffffff" }

tab_active   = { fg = "#0e0e0e", bg = "#00cccc" }
tab_inactive = { fg = "#888888", bg = "#1a1a1a" }

count_copied = { fg = "#0e0e0e", bg = "#888888" }
count_cut    = { fg = "#0e0e0e", bg = "#ffffff" }

border_symbol = "│"
border_style  = { fg = "#00cccc" }
```

### `[status]`
Status bar at the bottom of the screen.

```toml
[status]
separator_open  = ""
separator_close = ""
separator_style = { fg = "#1a1a1a", bg = "#1a1a1a" }

mode_normal = { fg = "#0e0e0e", bg = "#00cccc", bold = true }
mode_select = { fg = "#0e0e0e", bg = "#888888", bold = true }
mode_unset  = { fg = "#0e0e0e", bg = "#555555", bold = true }

progress_label  = { fg = "#ffffff", bold = true }
progress_normal = { fg = "#00cccc", bg = "#1a1a1a" }
progress_error  = { fg = "#ffffff", bg = "#1a1a1a" }

perm_type  = { fg = "#00cccc" }
perm_read  = { fg = "#d0d0d0" }
perm_write = { fg = "#888888" }
perm_exec  = { fg = "#00cccc", bold = true }
perm_sep   = { fg = "#333333" }
```

### `[input]`, `[select]`, `[tasks]`
Dialog and overlay styles.

```toml
[input]
border   = { fg = "#00cccc" }
title    = { fg = "#00cccc" }
value    = { fg = "#d0d0d0" }
selected = { reversed = true }

[select]
border   = { fg = "#00cccc" }
active   = { fg = "#00cccc", bold = true }
inactive = { fg = "#888888" }

[tasks]
border  = { fg = "#00cccc" }
title   = { fg = "#00cccc" }
hovered = { underline = true }
```

### `[which]`, `[notify]`, `[help]`
Which-key overlay, notification banners, and help screen.

```toml
[which]
mask            = { bg = "#0e0e0e" }
cand            = { fg = "#00cccc" }
rest            = { fg = "#555555" }
desc            = { fg = "#d0d0d0" }
separator       = "  "
separator_style = { fg = "#333333" }

[notify]
title_info  = { fg = "#00cccc" }
title_warn  = { fg = "#d0d0d0" }
title_error = { fg = "#ffffff", bold = true }

[help]
on      = { fg = "#00cccc" }
exec    = { fg = "#d0d0d0" }
desc    = { fg = "#888888" }
hovered = { bg = "#0a2a2a", bold = true }
footer  = { fg = "#0e0e0e", bg = "#00cccc" }
```

### `[filetype]`
Per-extension and per-MIME color rules.

```toml
[filetype]
rules = [
  { mime = "inode/directory",              fg = "#00cccc", bold = true },
  { url  = "*.sh",                         fg = "#00cccc" },
  { url  = "*.bash",                       fg = "#00cccc" },
  { url  = "*.py",                         fg = "#00cccc" },
  { mime = "application/zip",              fg = "#666666" },
  { mime = "application/x-tar",           fg = "#666666" },
  { mime = "application/x-bzip2",         fg = "#666666" },
  { mime = "application/x-7z-compressed", fg = "#666666" },
  { mime = "application/gzip",            fg = "#666666" },
  { mime = "image/*",                      fg = "#aaaaaa" },
  { mime = "video/*",                      fg = "#aaaaaa" },
  { mime = "audio/*",                      fg = "#aaaaaa" },
  { mime = "text/*",                       fg = "#d0d0d0" },
]
```

---

## 5. Errors Encountered & Fixes Applied

### Error 1 — Invalid `name` key in `[filetype]` rules

**Line reported:** ~94 (filetype rules block)

**Error message:**
```
TOML parse error at line 94, column 3
at least one of 'url' or 'mime' must be specified
```

**Root cause:**
The filetype rules used `name` as the matcher key for glob-pattern filename matching:
```toml
{ name = "*.sh",   fg = "#00cccc" },
{ name = "*.bash", fg = "#00cccc" },
{ name = "*.py",   fg = "#00cccc" },
```
Yazi's schema only accepts `mime` or `url` as valid matcher keys in filetype rules. `name` is not recognised.

**Fix applied:**
Replaced `name` with `url` in all three rules:
```toml
{ url = "*.sh",   fg = "#00cccc" },
{ url = "*.bash", fg = "#00cccc" },
{ url = "*.py",   fg = "#00cccc" },
```
`url` accepts glob patterns and matches against the file's path/filename, which is the correct equivalent of the intended behaviour.

---

### Error 2 — `tab_width` in wrong config file

**Line reported:** 20 (`[manager]` section of `theme.toml`)

**Error message:**
```
data did not match any variant of untagged enum CustomField
```

**Root cause:**
`tab_width = 1` was placed inside `theme.toml`. Yazi's theme schema only accepts style objects (tables with `fg`, `bg`, `bold`, etc.) as values in the `[manager]` section. An integer value like `1` does not match any expected style variant, causing the enum parse failure.

Additionally, `tab_width` is a **layout/behavior** setting, not a style setting — it belongs in `yazi.toml`, not `theme.toml`.

**Fix applied:**
- **Removed** `tab_width = 1` from `theme.toml` entirely.
- **Added** the equivalent setting to `yazi.toml` under `[manager]`, using the correct key name:

```toml
# yazi.toml
[manager]
tab_size = 1
```

> Note: the correct key in `yazi.toml` is `tab_size`, not `tab_width`.

---

## 6. Key File Paths

| File | Path | Purpose |
|---|---|---|
| Uploaded theme source | `/mnt/user-data/uploads/1779154951397_yazi.txt` | Original theme file as uploaded for review |
| Yazi theme config | `~/.config/yazi/theme.toml` | Where the corrected theme file should be deployed on the target system |
| Yazi main config | `~/.config/yazi/yazi.toml` | Where `tab_size` and other layout settings belong |

> On macOS, the config directory may be `~/.config/yazi/` or `~/Library/Application Support/yazi/` depending on installation method.

---

## 7. Summary of Changes

| # | Change | File | Reason |
|---|---|---|---|
| 1 | `name = "*.sh"` → `url = "*.sh"` | `theme.toml` | `name` is not a valid matcher key in filetype rules |
| 2 | `name = "*.bash"` → `url = "*.bash"` | `theme.toml` | Same as above |
| 3 | `name = "*.py"` → `url = "*.py"` | `theme.toml` | Same as above |
| 4 | Removed `tab_width = 1` | `theme.toml` | Integer not valid in theme schema; wrong file |
| 5 | Added `tab_size = 1` under `[manager]` | `yazi.toml` | Correct file and correct key for this setting |

---

## 8. Notes & Recommendations

- **Schema validation:** Yazi's TOML schema is strict — every value in `theme.toml` must be a style object. Integers, strings, and other scalar types will throw enum parse errors unless they are expected literals (e.g. `border_symbol`, `separator`).
- **Two config files:** Keep styling concerns in `theme.toml` and layout/behavior concerns in `yazi.toml`. Mixing them will cause parse failures.
- **`url` vs `mime`:** Use `mime` for broad type matching (e.g. `image/*`) and `url` for filename glob patterns (e.g. `*.py`). Both are required to follow yazi's filetype rule schema.
- **Testing:** After deploying, restart yazi and open a directory containing `.sh`, `.py`, and archive files to verify all color rules render correctly.
