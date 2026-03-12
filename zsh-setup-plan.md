# Zsh Developer Setup Plan (2026)

A modern, high-performance shell environment covering autocompletion, history search, syntax highlighting, file navigation, and a smart prompt. Estimated setup time: **20–25 minutes**.

> **Modular plans** — install independently or together:
> - `zsh-atuin-setup-plan.md` — deduplicated, cross-session history with SQLite
> - `zsh-tmux-setup-plan.md` — terminal multiplexer with session persistence

---

## What Gets Installed

### Plugin Manager — **Zinit**
Zinit uses "Turbo mode" to load plugins asynchronously, making shell startup ~6x faster than Oh My Zsh (~150ms vs ~980ms).

### Prompt Theme — **Starship**
A cross-shell, actively maintained prompt (written in Rust). Shows git status, language versions, exit codes, and more. Configured via a simple TOML file.

### Core Zsh Plugins
| Plugin | Purpose |
|--------|---------|
| `zsh-autosuggestions` | Ghost-text suggestions from history as you type |
| `fast-syntax-highlighting` | Real-time command coloring (valid = green, invalid = red) |
| `zsh-history-substring-search` | Up/Down arrows filter history by what you've already typed |
| `zsh-completions` | Extended tab completions for 100+ tools |
| `fzf-tab` | Replaces default tab completion UI with fzf fuzzy picker |

### External CLI Tools
| Tool | Replaces | Purpose |
|------|----------|---------|
| **fzf** | — | Fuzzy finder: Ctrl+R history, Ctrl+T file picker, Alt+C dir jump |
| **zoxide** | `cd` / autojump | Smart directory jumping — learns your most-visited dirs |
| **bat** | `cat` | Syntax-highlighted file viewer |
| **eza** | `ls` | Modern ls with icons, git status, tree view |
| **ripgrep (rg)** | `grep` | Blazing-fast search (respects .gitignore) |
| **fd** | `find` | Friendly, fast file finder |
| **delta** | `git diff` | Syntax-highlighted, side-by-side git diffs |

---

## Installation Steps

### Step 1 — Prerequisites (macOS with Homebrew)

If Homebrew is not installed:
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Run these commands in your terminal to add Homebrew to your PATH:
```bash
  echo >> /Users/sergei/.zprofile
  echo 'eval "$(/opt/homebrew/bin/brew shellenv zsh)"' >> /Users/sergei/.zprofile
  eval "$(/opt/homebrew/bin/brew shellenv zsh)"
```

Install all external CLI tools in one command:
```bash
brew install fzf zoxide bat eza ripgrep fd git-delta
```

Install Starship prompt:
```bash
curl -sS https://starship.rs/install.sh | sh
```

---

### Step 2 — Install Zinit (Plugin Manager)

```bash
mkdir -p ~/.local/share/zinit
git clone https://github.com/zdharma-continuum/zinit.git ~/.local/share/zinit/zinit.git
```

---

### Step 3 — Install fzf Shell Integration

```bash
$(brew --prefix)/opt/fzf/install
# Answer: y to key bindings, y to fuzzy completion, n to shell config (we'll handle it)
```

> **Note:** If you install Atuin (see `zsh-atuin-setup-plan.md`), it will take over Ctrl+R for history search. Ctrl+T and Alt+C remain fzf-powered regardless.

---

### Step 4 — Configure Starship

Create `~/.config/starship.toml`:
```toml
format = """
$directory\
$git_branch\
$git_status\
$nodejs\
$python\
$rust\
$golang\
$line_break\
$character"""

[character]
success_symbol = "[❯](bold green)"
error_symbol   = "[❯](bold red)"

[git_branch]
symbol = " "

[git_status]
ahead    = "⇡${count}"
behind   = "⇣${count}"
staged   = "[+${count}](green)"
modified = "[~${count}](yellow)"
untracked = "[?${count}](blue)"

[directory]
truncation_length = 4
truncate_to_repo  = true
```

Configure starship to use preset.

```bash
starship preset pure-preset -o ~/.config/starship.toml
```

---

### Step 5 — Write the `.zshrc`

Back up the existing file first:
```bash
cp ~/.zshrc ~/.zshrc.backup.$(date +%Y%m%d) 2>/dev/null; true
```

Full `~/.zshrc` contents:

```zsh
# =============================================
#  HISTORY
# =============================================
export HISTFILE=~/.zsh_history
export HISTSIZE=100000
export SAVEHIST=100000

setopt EXTENDED_HISTORY          # Save timestamp and duration
setopt INC_APPEND_HISTORY        # Write immediately, not at exit
setopt SHARE_HISTORY             # Share history across sessions
setopt HIST_EXPIRE_DUPS_FIRST    # Expire duplicates first
setopt HIST_IGNORE_DUPS          # Don't record consecutive duplicates
setopt HIST_IGNORE_ALL_DUPS      # Remove older duplicate entries
setopt HIST_FIND_NO_DUPS         # Skip duplicates when searching
setopt HIST_IGNORE_SPACE         # Don't record lines starting with space
setopt HIST_SAVE_NO_DUPS         # Don't write duplicates to disk
setopt HIST_REDUCE_BLANKS        # Remove extra blanks
setopt HIST_VERIFY               # Show history expansion before running

# =============================================
#  GENERAL OPTIONS
# =============================================
setopt AUTO_CD                   # Type a dir name to cd into it
setopt CORRECT                   # Suggest corrections for typos
setopt EXTENDED_GLOB             # Extended globbing patterns
setopt INTERACTIVE_COMMENTS      # Allow # comments in interactive shell

# =============================================
#  COMPLETION SYSTEM
# =============================================
autoload -Uz compinit
# Only regenerate completion cache once per day
if [[ -n ~/.cache/zcompdump(#qN.mh+24) ]]; then
  compinit -d ~/.cache/zcompdump
else
  compinit -C -d ~/.cache/zcompdump
fi

zstyle ':completion:*' matcher-list 'm:{a-zA-Z}={A-Za-z}'  # Case-insensitive
zstyle ':completion:*' list-colors "${(s.:.)LS_COLORS}"     # Colored completions
zstyle ':completion:*' menu select                          # Arrow-key menu
zstyle ':completion:*' group-name ''                        # Group completions

# =============================================
#  ZINIT — PLUGIN MANAGER
# =============================================
ZINIT_HOME="${XDG_DATA_HOME:-$HOME/.local/share}/zinit/zinit.git"
source "${ZINIT_HOME}/zinit.zsh"
autoload -Uz _zinit
(( ${+_comps} )) && _comps[zinit]=_zinit

# =============================================
#  PLUGINS
# =============================================

# Autosuggestions (load immediately — must come before syntax highlighting)
zinit light zsh-users/zsh-autosuggestions

# Syntax highlighting
zinit light zdharma-continuum/fast-syntax-highlighting

# Extended completions + history search (Turbo mode — load after prompt)
zinit wait lucid light-mode for \
  zsh-users/zsh-completions \
  zsh-users/zsh-history-substring-search

# fzf-tab: replace default tab UI with fzf (after compinit, before other widgets)
zinit wait lucid light-mode for Aloxaf/fzf-tab

# =============================================
#  EXTERNAL INTEGRATIONS
# =============================================

# fzf — Ctrl+R history, Ctrl+T file picker, Alt+C dir jump
# (Ctrl+R is overridden by Atuin if zsh-atuin-setup-plan.md is installed)
source <(fzf --zsh)

# zoxide — smart cd
eval "$(zoxide init zsh)"

# --- OPTIONAL: Atuin (install separately — see zsh-atuin-setup-plan.md) ---
# eval "$(atuin init zsh)"

# Starship prompt (must be last eval)
eval "$(starship init zsh)"

# =============================================
#  AUTOSUGGESTION CONFIG
# =============================================
ZSH_AUTOSUGGEST_STRATEGY=(history completion)
ZSH_AUTOSUGGEST_BUFFER_MAX_SIZE=20
ZSH_AUTOSUGGEST_USE_ASYNC=true

# =============================================
#  KEY BINDINGS
# =============================================
bindkey '^ '   autosuggest-accept            # Ctrl+Space — accept suggestion
bindkey '^[[A' history-substring-search-up   # Up arrow — history prefix search
bindkey '^[[B' history-substring-search-down # Down arrow
# Ctrl+R → fzf history search (or Atuin if installed)
# Ctrl+T → fzf file picker
# Alt+C  → fzf directory jump

# =============================================
#  FZF CUSTOMIZATION
# =============================================
export FZF_DEFAULT_OPTS="
  --height 50%
  --border rounded
  --info inline
  --bind 'ctrl-/:toggle-preview'
"

# Ctrl+T: file picker — preview with bat, skip junk dirs
export FZF_CTRL_T_OPTS="
  --walker file,dir,follow,hidden
  --walker-skip .git,node_modules,.cache,__pycache__
  --preview 'bat --color=always --line-range=:200 {}'
"

# Ctrl+R: history — copy selected command with Ctrl+Y
export FZF_CTRL_R_OPTS="
  --exact
  --bind 'ctrl-y:execute-silent(echo -n {2..} | pbcopy)+abort'
  --preview-window hidden
"

# Alt+C: directory picker — preview with eza tree
export FZF_ALT_C_OPTS="
  --walker dir,follow,hidden
  --walker-skip .git,node_modules
  --preview 'eza --tree --level=2 --icons {}'
"

# Use ripgrep as fzf's file discovery command
export FZF_DEFAULT_COMMAND='rg --files --hidden --smart-case --glob "!.git"'

# =============================================
#  ALIASES — MODERN TOOL REPLACEMENTS
# =============================================
alias ls='eza --icons'
alias la='eza -la --icons --git'
alias lt='eza --tree --level=2 --icons'
alias cat='bat'
alias grep='rg'
alias find='fd'
alias diff='delta'

# Git shortcuts
alias gst='git status'
alias gaa='git add .'
alias gcm='git commit -m'
alias gp='git push'
alias gpl='git pull'
alias glo='git log --oneline -15'
alias gd='git diff'
alias gb='git branch'
alias gco='git checkout'

# Navigation
alias ..='cd ..'
alias ...='cd ../..'
alias ....='cd ../../..'

# =============================================
#  UTILITY FUNCTIONS
# =============================================

# fcd: fuzzy cd into any subdirectory
fcd() {
  local dir
  dir=$(fd --type d --hidden --exclude .git --exclude node_modules 2>/dev/null | \
    fzf --preview 'eza --tree --level=2 --icons {}') && cd "$dir"
}

# fgb: fuzzy git branch checkout
fgb() {
  git checkout "$(git for-each-ref --format='%(refname:short)' refs/heads | fzf)"
}

# fkill: fuzzy kill process
fkill() {
  local pid
  pid=$(ps aux | fzf | awk '{print $2}')
  [[ -n "$pid" ]] && kill -9 "$pid"
}

# =============================================
#  ENVIRONMENT
# =============================================
export EDITOR="code --wait"
export VISUAL="code --wait"
export LANG=en_US.UTF-8
export TERM=xterm-256color
```

---

### Step 6 — Configure Git to Use delta

Add to `~/.gitconfig`:
```ini
[core]
    pager = delta

[interactive]
    diffFilter = delta --color-only

[delta]
    navigate     = true
    side-by-side = true
    line-numbers = true

[merge]
    conflictstyle = diff3

[diff]
    colorMoved = default
```

---

### Step 7 — Reload the Shell

```bash
exec zsh
```

Zinit will automatically clone all plugins on first launch. You'll see brief download messages — this only happens once.

---

## Key Bindings Reference Card

| Shortcut | Action |
|----------|--------|
| **Ctrl+R** | Fuzzy history search — fzf, or Atuin if installed |
| **Ctrl+T** | fzf file/directory picker |
| **Alt+C** | fzf fuzzy cd into directory |
| **↑ / ↓** | History search filtered by current input |
| **Ctrl+Space** | Accept autosuggestion (ghost text) |
| **Tab** | fzf-tab completion picker |
| `z foo` | Jump to most-visited dir matching "foo" |
| `zi foo` | Interactive zoxide jump picker |

---

## What You'll Notice Immediately

- Typing any command shows a grey completion suggestion — **Ctrl+Space** to accept
- Commands turn **green** when valid, **red** when invalid (before hitting Enter)
- **Ctrl+R** opens a full-screen fuzzy history browser
- **↑** arrow filters history by what you've already typed
- `z proj` jumps straight to your most-visited project directory
- `ls` and `cat` produce colorful, readable output by default

---

## Next Steps (Optional)

| Plan | What it adds |
|------|-------------|
| `zsh-atuin-setup-plan.md` | Deduplicated history, cross-session sync, rich Ctrl+R UI |
| `zsh-tmux-setup-plan.md` | Persistent sessions, pane splitting, auto-save/restore |

---

## iTerm Themes and Fonts

Most themes can be found at iterm2colorschemes.com — it has 250+ themes you can preview and download in one place. 
You just download the .itermcolors file and import it via iTerm2 → Settings → Profiles → Colors → Color Presets.

Install Nerd font.

```bash
brew install --cask font-meslo-lg-nerd-font
```

iTerm2 → Settings → Profiles → Text → Font

---
