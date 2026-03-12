# Python Environment Setup Plan (2026)

Two self-contained options — pick one or combine them depending on your workload.

> **Prerequisite:** A working zsh setup. See `zsh-setup-plan.md`.

---

## Choosing Your Option

| | **Option A — uv** | **Option B — Miniforge (conda)** |
|---|---|---|
| **Best for** | Web, APIs, CLIs, general development | Data science, ML, CUDA, scientific computing |
| **Speed** | Blazing fast (Rust) | Moderate |
| **Python versions** | Managed by uv | Managed by conda |
| **Non-Python deps** | ❌ Python packages only | ✅ C libs, CUDA, R, etc. |
| **Env isolation** | Per-project `.venv` | Named conda environments |
| **Lockfile** | `uv.lock` | `environment.yml` |
| **Replaces** | pyenv + pip + venv + pipx + poetry | Miniconda (Anaconda-licensed) |
| **Apple Silicon** | ✅ Native arm64 | ✅ Native arm64 (Miniforge) |

**They can coexist** — many developers use uv for code projects and Miniforge for data science notebooks.

---

## Option A — uv (Recommended for Most Developers)

uv is a single Rust binary from Astral that consolidates five tools that previously required separate installs and configuration. It is production-ready as of 2025.

```
uv replaces:   pyenv  →  Python version management
               pip    →  Package installation (10–100× faster)
               venv   →  Virtual environment creation (200× faster)
               pipx   →  Global CLI tool installation
               poetry →  Project and dependency management
```

### Step A1 — Install uv

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

This installs the `uv` binary to `~/.local/bin` and adds it to PATH. Alternatively via Homebrew (no auto-update):
```bash
brew install uv
```

Verify:
```bash
uv --version    # uv 0.x.x
```

---

### Step A2 — Add to `.zshrc`

Add after the fzf/zoxide block and before `eval "$(starship init zsh)"`:

```zsh
# =============================================
#  PYTHON — uv
# =============================================

# Install python and make it global.
# uv python install 3.12.11
# mkdir -p ~/.local/bin
# ln -s $(uv python find 3.12.11) ~/.local/bin/python
# ln -s $(uv python find 3.12.11) ~/.local/bin/python3
export PATH="$HOME/.local/bin:$PATH"

# uv shell completions
eval "$(uv generate-shell-completion zsh)"
eval "$(uvx --generate-shell-completion zsh)"   # uvx = uv tool run

# Auto-activate .venv when entering a project directory
autoload -U add-zsh-hook
add-zsh-hook chpwd _uv_auto_venv
_uv_auto_venv() {
  # Deactivate if we've left a project with a venv
  if [[ -n "$VIRTUAL_ENV" ]] && [[ ! "$PWD" == "$VIRTUAL_ENV"/../* ]]; then
    deactivate 2>/dev/null
  fi
  # Activate .venv in current dir or any parent up to $HOME
  local dir="$PWD"
  while [[ "$dir" != "$HOME" && "$dir" != "/" ]]; do
    if [[ -f "$dir/.venv/bin/activate" ]]; then
      source "$dir/.venv/bin/activate"
      return
    fi
    dir="$(dirname "$dir")"
  done
}
# Run once on shell start (in case you open terminal inside a project)
_uv_auto_venv

# uv aliases
alias py='uv run python'           # Run Python in project context
alias uvs='uv sync'                # Install/sync all dependencies
alias uva='uv add'                 # Add a dependency
alias uvr='uv remove'              # Remove a dependency
alias uvl='uv lock'                # Update lockfile
alias uvt='uv run pytest'          # Run tests
alias uvf='uv run ruff check --fix . && uv run black .'  # Format + lint
```

Reload:
```bash
exec zsh
```

---

### Step A3 — Manage Python Versions

uv downloads Python automatically when needed. No pyenv required.

```bash
# List available Python versions
uv python list

# Install a specific version
uv python install 3.12
uv python install 3.11 3.12 3.13   # Multiple at once

# Pin version for a project (creates .python-version)
uv python pin 3.12

# Use a specific version ad-hoc
uv run --python 3.11 python --version
```

---

### Step A4 — Start a New Project

```bash
# Create a new project with pyproject.toml
uv init myproject
cd myproject

# uv auto-creates .venv when you first add a package
uv add requests pydantic

# Add dev dependencies
uv add --dev pytest ruff black mypy

# Run code (uv handles the venv automatically)
uv run python src/myproject/main.py
uv run pytest
uv run ruff check .
uv run black .

# Lock and sync (for reproducible installs on other machines)
uv lock
uv sync
```

---

### Step A5 — Work with Existing Projects

```bash
cd existing-project

# If project has pyproject.toml + uv.lock
uv sync                    # Install all dependencies exactly

# If project has requirements.txt
uv pip install -r requirements.txt

# If project has setup.py / setup.cfg
uv pip install -e .

# One-off script with inline dependencies
uv run --with requests python myscript.py
```

---

### Step A6 — Install Global CLI Tools

uv replaces pipx for installing global Python tools into isolated environments:

```bash
# Install a CLI tool globally (isolated, no conflicts)
uv tool install black
uv tool install ruff
uv tool install httpie
uv tool install cookiecutter

# Run a tool without installing
uvx cowsay "hello"
uvx --from httpie http example.com

# List installed tools
uv tool list

# Update all tools
uv tool upgrade --all
```

---

### Option A — pyproject.toml Template

```toml
[project]
name = "myproject"
version = "0.1.0"
description = "My project"
requires-python = ">=3.12"
dependencies = [
    "requests>=2.31",
    "pydantic>=2.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=8.0",
    "ruff>=0.4",
    "black>=24.0",
    "mypy>=1.9",
]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.uv]
dev-dependencies = [
    "pytest>=8.0",
    "ruff>=0.4",
    "black>=24.0",
    "mypy>=1.9",
]

[tool.ruff]
line-length = 100
target-version = "py312"
select = ["E", "F", "W", "I", "N", "UP"]

[tool.black]
line-length = 100
target-version = ["py312"]

[tool.mypy]
python_version = "3.12"
strict = true
```

---

### Option A — Key Commands Reference

```bash
# Project lifecycle
uv init <name>           # New project
uv sync                  # Install deps from lockfile
uv add <pkg>             # Add dependency
uv add --dev <pkg>       # Add dev dependency
uv remove <pkg>          # Remove dependency
uv lock                  # Regenerate lockfile
uv run <cmd>             # Run command in project venv

# Python versions
uv python list           # Available versions
uv python install 3.12   # Download and install
uv python pin 3.12       # Pin for this project

# Global tools (replaces pipx)
uv tool install <pkg>    # Install globally
uv tool run <pkg>        # Run without installing (alias: uvx)
uv tool upgrade --all    # Update all tools

# pip compatibility (for legacy workflows)
uv pip install <pkg>
uv pip install -r requirements.txt
uv pip compile requirements.in   # Like pip-tools
```

---

---

## Option B — Miniforge (conda)

Miniforge is the community-maintained conda distribution built on the `conda-forge` channel. It replaces Miniconda, which now has licensing restrictions for commercial use. Choose Miniforge when you work with scientific computing, machine learning, or need packages with compiled C/CUDA extensions.

### Step B1 — Install Miniforge

```bash
brew install --cask miniforge
```

Or download directly (useful to choose arm64 explicitly):
```bash
# Apple Silicon (arm64):
curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-MacOSX-arm64.sh"
bash Miniforge3-MacOSX-arm64.sh

# Intel Mac (x86_64):
curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-MacOSX-x86_64.sh"
bash Miniforge3-MacOSX-x86_64.sh
```

Verify:
```bash
conda --version      # conda 24.x.x
python --version     # Python 3.12.x
```

---

### Step B2 — Initialize conda for zsh

```bash
conda init zsh
```

This appends a `conda initialize` block to `~/.zshrc`. Then reload:
```bash
exec zsh
```

By default, conda activates the `(base)` environment on every shell start. Disable this to keep your prompt clean — activate environments explicitly instead:

```bash
conda config --set auto_activate_base false
```

---

### Step B3 — Configure conda

```bash
# Always use conda-forge (community channel — more up-to-date, no licensing issues)
conda config --add channels conda-forge
conda config --set channel_priority strict

# Optional: use mamba for much faster dependency resolution
conda install -n base -c conda-forge mamba
```

Add to `~/.zshrc` after the conda init block:

```zsh
# =============================================
#  PYTHON — Miniforge (conda)
# =============================================

# Activate a named environment (use instead of conda activate in scripts)
ca() { conda activate "$1"; }
cda() { conda deactivate; }
cle() { conda env list; }
clp() { conda list; }

# Create environment from file
alias cef='conda env create -f environment.yml'
# Update environment from file
alias cuf='conda env update -f environment.yml --prune'
# Export current environment
alias cex='conda env export > environment.yml'
# Export minimal (no build strings — more portable)
alias cexp='conda env export --no-builds > environment.yml'

# Use mamba as drop-in replacement for conda (faster solver)
# alias conda='mamba'   # Uncomment after: conda install -n base mamba
```

Reload:
```bash
exec zsh
```

---

### Step B4 — Create and Manage Environments

```bash
# Create a new environment
conda create -n myenv python=3.12

# Create with packages
conda create -n myenv python=3.12 numpy pandas matplotlib

# Activate
conda activate myenv

# Install packages
conda install scipy scikit-learn
conda install -c conda-forge polars   # Package from specific channel

# Install with pip inside conda env (for packages not in conda-forge)
pip install some-package

# Deactivate
conda deactivate

# Delete environment
conda env remove -n myenv

# List all environments
conda env list
```

---

### Step B5 — Reproducible Environments with environment.yml

**Create an environment file:**
```bash
conda activate myenv
conda env export --no-builds > environment.yml
```

**Typical `environment.yml`:**
```yaml
name: myenv
channels:
  - conda-forge
  - defaults
dependencies:
  - python=3.12
  - numpy>=1.26
  - pandas>=2.1
  - matplotlib>=3.8
  - scikit-learn>=1.4
  - jupyter>=1.0
  - ipykernel
  - pip
  - pip:
    # Packages only available via pip
    - some-pip-only-package>=1.0
```

**Recreate the environment on another machine:**
```bash
conda env create -f environment.yml
conda activate myenv
```

**Update an environment after changing the file:**
```bash
conda env update -f environment.yml --prune
```

---

### Step B6 — Data Science Stack (Apple Silicon Native)

All major scientific packages have native arm64 wheels via conda-forge as of 2025:

```bash
conda create -n ds python=3.12
conda activate ds

# Core scientific stack
conda install numpy pandas matplotlib seaborn scipy scikit-learn

# Jupyter
conda install jupyterlab ipykernel
python -m ipykernel install --user --name ds --display-name "Python (ds)"

# PyTorch (Apple Silicon MPS acceleration)
conda install pytorch torchvision torchaudio -c pytorch

# Verify native arm64 (no Rosetta)
python -c "import platform; print(platform.processor())"  # arm
python -c "import torch; print(torch.backends.mps.is_available())"  # True
```

---

### Option B — Key Commands Reference

```bash
# Environment management
conda create -n <name> python=3.12   # Create
conda activate <name>                # Activate
conda deactivate                     # Deactivate
conda env list                       # List all
conda env remove -n <name>           # Delete

# Package management (inside active env)
conda install <pkg>                  # Install
conda install -c conda-forge <pkg>   # From conda-forge
conda update <pkg>                   # Update
conda remove <pkg>                   # Remove
conda list                           # Show installed

# Reproducibility
conda env export --no-builds > environment.yml   # Export
conda env create -f environment.yml              # Recreate
conda env update -f environment.yml --prune      # Update

# Maintenance
conda clean --all                    # Free disk space
conda update -n base conda           # Update conda itself
```

---

---

## Starship Prompt — Python Additions

Add these sections to `~/.config/starship.toml` (from `zsh-setup-plan.md`):

```toml
# Show active virtual environment name (uv .venv or any venv)
[python]
symbol = "🐍 "
style = "yellow bold"
detect_extensions = ["py"]
detect_files = [".python-version", "pyproject.toml", "requirements.txt", "setup.py"]
detect_folders = [".venv", "venv", "__pycache__"]
format = '[${symbol}${pyenv_prefix}(${version} )(\($virtualenv\) )]($style)'
pyenv_version_name = false

# Show active conda environment (hides 'base' to reduce noise)
[conda]
symbol = "🅒 "
style = "blue bold"
ignore_base = true    # Don't show '(base)' — only named envs
format = '[$symbol$environment ]($style)'
```

**What the prompt will show:**
```
~/myproject (myenv) 🐍 3.12.0 main ❯        # uv venv named 'myenv'
~/ds-work 🅒 ds main ❯                       # conda env named 'ds'
```

---

## Using Both uv and conda Together

Some workflows benefit from both:

```
conda (Miniforge)         →  Jupyter, ML training, CUDA environments
uv                        →  Web APIs, CLI tools, production services
```

They coexist without conflict as long as conda environments are activated explicitly (not `auto_activate_base`). When inside a conda env, uv still works normally — it creates `.venv` inside the project and does not touch the conda environment.

One pattern: use conda for the Python interpreter and uv for package management inside a conda env:
```bash
conda activate myenv
uv pip install -r requirements.txt   # uv pip in conda env — much faster than conda install
```

---

## direnv — Optional Auto-Activation (Advanced)

For teams or complex multi-directory projects, direnv activates environments automatically on `cd`:

```bash
brew install direnv
```

Add to `~/.zshrc` (after conda init, before starship):
```zsh
eval "$(direnv hook zsh)"
```

**For uv projects** — create `.envrc` in the project root:
```bash
echo 'layout python' > .envrc
direnv allow
```

**For conda projects:**
```bash
echo 'conda activate myenv' > .envrc
direnv allow
```

Direnv runs the activation silently on every `cd` into the directory and deactivates when you leave. The native zsh hook in Option A's `.zshrc` block covers the common `.venv` case without needing direnv.

---

## Recommended Tool Summary

| Task | Option A (uv) | Option B (conda) |
|------|:---:|:---:|
| Install Python version | `uv python install 3.12` | `conda create -n x python=3.12` |
| Create isolated env | `uv venv` or auto via `uv run` | `conda create -n myenv` |
| Add package | `uv add requests` | `conda install requests` |
| Install global CLI tool | `uv tool install black` | `pipx install black` |
| Lock dependencies | `uv lock` → `uv.lock` | `conda env export` → `environment.yml` |
| Run script | `uv run script.py` | `conda activate x && python script.py` |
| Reproduce env | `uv sync` | `conda env create -f environment.yml` |

---
