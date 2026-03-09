# tmux Setup Plan (2026)

tmux is a **terminal multiplexer** — it lets you split one terminal window into multiple panes, manage named sessions, and keep everything running when you close your terminal or disconnect from SSH. Sessions persist until the machine reboots (and with tmux-continuum, they auto-restore after that too).

> **Prerequisite:** A working zsh setup. See `zsh-setup-plan.md`.

---

## What tmux Adds

| Feature | Without tmux | With tmux |
|---------|:------------:|:---------:|
| Multiple panes in one window | ❌ | ✅ |
| Named sessions per project | ❌ | ✅ |
| Close terminal, come back later | ❌ (work lost) | ✅ (session persists) |
| Auto-save sessions to disk | ❌ | ✅ tmux-continuum |
| Restore sessions after reboot | ❌ | ✅ tmux-resurrect |
| Detach from SSH, re-attach later | ❌ | ✅ |

---

## What Gets Installed

### tmux (via Homebrew)
The multiplexer itself.

### TPM — Tmux Plugin Manager
Manages plugins the same way Zinit manages zsh plugins. Installed to `~/.tmux/plugins/tpm`.

### Plugins
| Plugin | Purpose |
|--------|---------|
| `tmux-sensible` | Sane defaults: UTF-8, 256 colors, faster key response, reload binding |
| `tmux-resurrect` | Manually save (`Prefix+Ctrl+S`) and restore (`Prefix+Ctrl+R`) sessions |
| `tmux-continuum` | Auto-saves every 15 min; auto-restores on `tmux` startup |
| `catppuccin/tmux` | Clean, readable status bar with session name, window list, clock |

---

## Installation Steps

### Step 1 — Install tmux

```bash
brew install tmux
```

Verify:
```bash
tmux -V   # Should print tmux 3.x
```

---

### Step 2 — Install TPM (Plugin Manager)

```bash
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
```

---

### Step 3 — Write `~/.tmux.conf`

```bash
# =============================================
#  PREFIX KEY
# =============================================
# Change from Ctrl+B (default) to Ctrl+A (more ergonomic)
unbind C-b
set -g prefix C-a
bind C-a send-prefix          # Ctrl+A Ctrl+A passes literal Ctrl+A to apps (e.g. vim)

# =============================================
#  CORE SETTINGS
# =============================================
set -g default-terminal "tmux-256color"
set -ag terminal-overrides ",xterm-256color:RGB"  # True color (needed by Starship, Neovim)
set -g mouse on                                   # Click to focus panes, scroll, resize
set -g base-index 1                               # Windows numbered from 1 (not 0)
setw -g pane-base-index 1                         # Panes numbered from 1
set -g renumber-windows on                        # Renumber when a window closes
set -g history-limit 50000                        # Lines of scrollback per pane
set -g display-time 2000                          # Status message duration (ms)
set -g focus-events on                            # Pass focus events to vim/nvim
set -sg escape-time 0                             # No Esc delay (critical for vim)
set -g default-shell /bin/zsh                     # Use zsh in all new panes

# =============================================
#  WINDOW & PANE SPLITS
# =============================================
unbind '"'
unbind %
bind | split-window -h -c "#{pane_current_path}"  # | → vertical split, same dir
bind - split-window -v -c "#{pane_current_path}"  # - → horizontal split, same dir
bind c new-window      -c "#{pane_current_path}"  # New window, same dir

# Vim-style pane navigation (no prefix needed with -n, but keeping prefix for safety)
bind h select-pane -L
bind j select-pane -D
bind k select-pane -U
bind l select-pane -R

# Resize panes — hold prefix and repeat
bind -r H resize-pane -L 5
bind -r J resize-pane -D 5
bind -r K resize-pane -U 5
bind -r L resize-pane -R 5

# =============================================
#  COPY MODE (vim-style)
# =============================================
setw -g mode-keys vi
bind Enter copy-mode                                        # Prefix+Enter → copy mode
bind -T copy-mode-vi v     send-keys -X begin-selection
bind -T copy-mode-vi C-v   send-keys -X rectangle-toggle
bind -T copy-mode-vi y     send-keys -X copy-pipe-and-cancel "pbcopy"
bind -T copy-mode-vi Enter send-keys -X copy-pipe-and-cancel "pbcopy"
bind -T copy-mode-vi Escape send-keys -X cancel

# =============================================
#  SESSION MANAGEMENT
# =============================================
bind r source-file ~/.tmux.conf \; display "Config reloaded!"
bind S command-prompt -p "New session name:" "new-session -s '%%'"
bind K confirm-before -p "Kill session #S? (y/n)" kill-session

# =============================================
#  PLUGINS
# =============================================
set -g @plugin 'tmux-plugins/tpm'
set -g @plugin 'tmux-plugins/tmux-sensible'
set -g @plugin 'tmux-plugins/tmux-resurrect'
set -g @plugin 'tmux-plugins/tmux-continuum'
set -g @plugin 'catppuccin/tmux'

# =============================================
#  PLUGIN CONFIG
# =============================================

# tmux-resurrect
set -g @resurrect-capture-pane-contents 'on'     # Restore pane content (scrollback)
set -g @resurrect-strategy-nvim 'session'         # Restore Neovim sessions if applicable

# tmux-continuum
set -g @continuum-restore 'on'                    # Auto-restore on tmux startup
set -g @continuum-save-interval '15'              # Auto-save every 15 minutes

# Catppuccin theme
set -g @catppuccin_flavor 'mocha'                 # latte | frappe | macchiato | mocha
set -g @catppuccin_window_status_style 'rounded'
set -g @catppuccin_status_modules_right 'session date_time'
set -g @catppuccin_date_time_text '%H:%M'

# =============================================
#  INITIALIZE TPM — must be the last line
# =============================================
run '~/.tmux/plugins/tpm/tpm'
```

---

### Step 4 — Install Plugins

Start tmux, then press the install shortcut:

```bash
tmux
```

Inside tmux: press `Ctrl+A` then `I` (capital I — "Install"). TPM will clone all four plugins. You'll see a status bar flash and a "Done!" message. Press any key to continue.

---

### Step 5 — Add Shell Aliases

Add to `~/.zshrc` (or to the aliases block if following `zsh-setup-plan.md`):

```zsh
# tmux shortcuts
alias ta='tmux attach 2>/dev/null || tmux new-session -s main'  # attach or create 'main'
alias tl='tmux list-sessions'
alias tn='tmux new-session -s'     # tn myproject
alias tk='tmux kill-session -t'    # tk myproject
```

Reload the shell:
```bash
exec zsh
```

---

### Step 6 — Verify Session Persistence

Test that sessions survive terminal close:

```bash
ta                          # create or attach to 'main' session
# Do some work, open splits, etc.
# Close the terminal window entirely

# Re-open terminal:
ta                          # re-attaches to 'main' — everything is there
```

---

## Key Bindings Reference Card

**Prefix = `Ctrl+A`**

### Panes
| Shortcut | Action |
|----------|--------|
| **Prefix + \|** | Split pane vertically (new pane to the right) |
| **Prefix + -** | Split pane horizontally (new pane below) |
| **Prefix + h/j/k/l** | Move focus between panes (vim-style) |
| **Prefix + H/J/K/L** | Resize pane (repeatable) |
| **Prefix + z** | Zoom pane to full screen / unzoom |
| **Prefix + x** | Close current pane |

### Windows
| Shortcut | Action |
|----------|--------|
| **Prefix + c** | New window (same directory) |
| **Prefix + 1–9** | Switch to window N |
| **Prefix + n / p** | Next / previous window |
| **Prefix + ,** | Rename current window |
| **Prefix + &** | Close current window |

### Sessions
| Shortcut | Action |
|----------|--------|
| **Prefix + d** | Detach (session keeps running) |
| **Prefix + $** | Rename current session |
| **Prefix + S** | Create named session (prompt) |
| **Prefix + K** | Kill current session (with confirmation) |
| **Prefix + (** / **)** | Switch to previous / next session |
| `ta` | Attach to last session, or create 'main' |
| `tn myproject` | New named session |
| `tl` | List all sessions |

### Session Persistence
| Shortcut | Action |
|----------|--------|
| **Prefix + Ctrl+S** | Save session (tmux-resurrect) |
| **Prefix + Ctrl+R** | Restore last saved session |
| *(automatic)* | Auto-save every 15 min (tmux-continuum) |
| *(automatic)* | Auto-restore on `tmux` startup |

### Other
| Shortcut | Action |
|----------|--------|
| **Prefix + r** | Reload `~/.tmux.conf` |
| **Prefix + Enter** | Enter copy mode (vi keys) |
| **Prefix + [** | Enter scroll/copy mode |
| **q** (in copy mode) | Exit copy mode |
| **v** (in copy mode) | Start selection |
| **y** (in copy mode) | Copy selection to clipboard |

---

## Optional: tmux-sessionizer

A fuzzy project-switcher that creates or jumps to a dedicated tmux session per project directory. Add to `~/.zshrc`:

```zsh
# Ctrl+F: fuzzy-pick a project → jump to (or create) its tmux session
tmux-sessionizer() {
  # Customize these paths to match where your projects live
  local selected
  selected=$(find ~/projects ~/work ~ -mindepth 1 -maxdepth 2 -type d \
    -not -path '*/\.*' 2>/dev/null | fzf --prompt="session > ")
  [[ -z "$selected" ]] && return

  local session_name
  session_name=$(basename "$selected" | tr ' .' '__')

  if [[ -z "$TMUX" ]]; then
    # Not inside tmux — create and attach
    tmux new-session -s "$session_name" -c "$selected"
  elif ! tmux has-session -t "$session_name" 2>/dev/null; then
    # Inside tmux, session doesn't exist — create in background and switch
    tmux new-session -ds "$session_name" -c "$selected"
    tmux switch-client -t "$session_name"
  else
    # Session already exists — switch to it
    tmux switch-client -t "$session_name"
  fi
}

bindkey -s '^f' 'tmux-sessionizer\n'   # Ctrl+F
```

Usage: press `Ctrl+F` anywhere, pick a directory, land in a tmux session named after it. Run again to jump back.

---

## Plugin Management (TPM)

| Action | Command |
|--------|---------|
| Install new plugins | `Prefix + I` |
| Update plugins | `Prefix + U` |
| Remove unused plugins | `Prefix + alt+u` |
| Add a new plugin | Add `set -g @plugin '...'` to `.tmux.conf`, then `Prefix + I` |

---

## Troubleshooting

**Colors look wrong / Starship prompt broken inside tmux:**
Ensure both lines are in `~/.tmux.conf`:
```bash
set -g default-terminal "tmux-256color"
set -ag terminal-overrides ",xterm-256color:RGB"
```
And that your terminal emulator is set to report as `xterm-256color`.

**Esc key is slow in vim/neovim:**
Ensure `set -sg escape-time 0` is in `~/.tmux.conf`, then reload with `Prefix + r`.

**TPM not installing plugins:**
```bash
~/.tmux/plugins/tpm/scripts/install_plugins.sh
```

**Session not auto-restoring:**
Check that `set -g @continuum-restore 'on'` is present and that you ran `Prefix + I` to install the plugin after adding that line.

---
