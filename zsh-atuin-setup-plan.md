# Atuin Setup Plan — Shell History (2026)

Atuin replaces the plain-text `~/.zsh_history` file with a **SQLite database**. Every command is stored once (deduplicated), tagged with exit code, working directory, duration, and hostname — and the database is **shared across all shell sessions in real time**.

> **Prerequisite:** Complete `zsh-setup-plan.md` first, or at minimum have zsh running.

---

## What Atuin Adds Over Plain Zsh History

| Feature | Plain zsh history | Atuin |
|---------|:-----------------:|:-----:|
| Cross-session sync (real-time) | ❌ (only on exit) | ✅ |
| Deduplication | Partial (opts) | ✅ Full |
| Fuzzy search UI (Ctrl+R) | ❌ | ✅ |
| Filter by: host / session / directory | ❌ | ✅ |
| Exit code stored | ❌ | ✅ |
| Working directory stored | ❌ | ✅ |
| Command duration stored | ❌ | ✅ |
| Cloud sync across machines | ❌ | ✅ Optional |
| Safe rollback | — | ✅ (original file intact) |

---

## How History Sync Works Across Sessions

```
Terminal 1 (tmux pane)     Terminal 2 (tmux pane)     Terminal 3 (new window)
        │                          │                          │
        └──────────────────────────┴──────────────────────────┘
                                   │
                     ~/.local/share/atuin/history.db
                          (SQLite — single source of truth)
                                   │
                  ┌────────────────┼────────────────┐
                  │                │                │
            Deduplication    Context tags       Real-time write
            (one entry per   exit code,         on every Enter,
             unique command)  duration, dir      no session exit needed
```

**Up arrow** is intentionally scoped to the current session — each pane still has independent Up-arrow navigation. **Ctrl+R** searches the full unified database.

---

## Installation Steps

### Step 1 — Install Atuin

```bash
bash <(curl --proto '=https' --tlsv1.2 -sSf https://setup.atuin.sh)
```

This installs the `atuin` binary and **imports** your existing `~/.zsh_history` into the SQLite database. The original file is preserved untouched.

Verify installation:
```bash
atuin --version
atuin stats   # Shows your history stats
```

---

### Step 2 — Configure Atuin

Create or edit `~/.config/atuin/config.toml`:

```toml
# =============================================
#  SEARCH BEHAVIOUR
# =============================================

# Search mode: prefix | fulltext | fuzzy | skim
search_mode = "fuzzy"

# Default filter when pressing Ctrl+R:
#   global    — all history from all hosts/sessions
#   host      — current machine only
#   session   — current terminal session only
#   directory — commands run in the current directory
filter_mode = "global"

# Filter mode for Up arrow (keep session-scoped for per-pane feel)
filter_mode_shell_up_key_binding = "session"

# =============================================
#  DISPLAY
# =============================================
style = "compact"           # compact | full | auto
show_preview = true         # Preview selected command at bottom
max_preview_height = 4
show_help = false           # Hide help text (saves space)
exit_mode = "return-query"  # On Esc, keep what you typed

# =============================================
#  HISTORY SETTINGS
# =============================================
# Deduplicate: only the most recent occurrence of a command is shown
# (duplicates are kept in DB for stats, just hidden in search)

# Do not record commands starting with a space (same as zsh HIST_IGNORE_SPACE)
# Set this in shell: export ATUIN_NOBIND=false

# Maximum entries returned in search
search_mode_shell_up_key_binding = "prefix"

# =============================================
#  SYNC (optional — omit to skip cloud sync entirely)
# =============================================
# sync_address   = "https://api.atuin.sh"
# sync_frequency = "10m"   # How often to sync in background
# auto_sync      = true
```

---

### Step 3 — Add to `.zshrc`

In `~/.zshrc`, add the Atuin init **after** fzf and zoxide, but **before** starship:

```zsh
# Atuin — SQLite history (replaces Ctrl+R; Up arrow stays session-scoped)
eval "$(atuin init zsh)"
```

If you followed `zsh-setup-plan.md`, find the commented-out line and uncomment it:
```zsh
# --- OPTIONAL: Atuin (install separately — see zsh-atuin-setup-plan.md) ---
# eval "$(atuin init zsh)"
```
Change to:
```zsh
# Atuin — cross-session deduplicated history
eval "$(atuin init zsh)"
```

---

### Step 4 — Reload the Shell

```bash
exec zsh
```

Press **Ctrl+R** — you should see the Atuin search UI instead of the default fzf one.

---

## Key Bindings

| Shortcut | Action |
|----------|--------|
| **Ctrl+R** | Open Atuin fuzzy search (full history, deduplicated) |
| **↑ arrow** | Step through history for current session only |
| **↓ arrow** | Step forward through history |
| Inside Atuin UI: | |
| **Ctrl+R** | Cycle filter mode (global → host → session → directory) |
| **Ctrl+D** | Delete selected history entry |
| **Ctrl+Y** | Copy selected command without executing |
| **Enter** | Execute selected command |
| **Esc** | Exit, restore typed text |
| **Tab** | Accept selection without executing |

---

## Optional: Cloud Sync Across Machines

Atuin offers end-to-end encrypted sync through its hosted server (or self-hosted).

```bash
# Register a free account
atuin register -u <username> -e <email@example.com>

# Verify email, then log in on additional machines:
atuin login -u <username>

# Manual sync
atuin sync

# Check sync status
atuin status
```

Enable background sync by uncommenting in `~/.config/atuin/config.toml`:
```toml
sync_address   = "https://api.atuin.sh"
sync_frequency = "10m"
auto_sync      = true
```

---

## Rollback / Uninstall

Atuin never deletes your original `~/.zsh_history`. To revert completely:

```bash
# Remove Atuin init from .zshrc (remove the eval line)
# Then remove the binary and data (optional):
rm -rf ~/.local/share/atuin
rm -rf ~/.config/atuin
# The original ~/.zsh_history is untouched and zsh falls back to it automatically
```

---

## Useful Atuin Commands

```bash
atuin stats              # Top commands, usage patterns
atuin history list       # Print all history entries
atuin search <query>     # Search from CLI (no UI)
atuin import auto        # Re-import from shell history file
atuin doctor             # Diagnose configuration issues
```

---
