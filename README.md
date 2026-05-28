# 🖥️ macOS Dev Playbook

Ansible playbook that sets up a fresh MacBook Pro for **Python + web stack** development in one command.

## What Gets Installed

### 🍺 Homebrew & CLI Tools
- `git`, `gh`, `jq`, `htop`, `tree`, `wget`, `curl`
- `ripgrep`, `fd`, `bat`, `fzf`, `tldr`, `tmux`
- `gnupg`, `pinentry-mac` (GPG signing)
- `mas` (Mac App Store CLI)

### 🐚 Shell
- **Zsh** + Oh My Zsh + plugins: `zsh-autosuggestions`, `zsh-syntax-highlighting`
- **Starship** prompt with a clean config
- `.zshrc` with useful aliases and PATH setup

### 🐍 Python
- **pyenv** — manage multiple Python versions
- **uv** — fast package manager & venv tool (replaces pip/poetry)
- **pipx** — run Python CLI tools in isolated environments
- Common pipx tools: `black`, `ruff`, `mypy`, `ipython`, `httpie`

### 🌐 Web Stack
- **nvm** (Node Version Manager) + Node.js LTS
- **pnpm** — fast disk-efficient package manager
- **Docker Desktop** (optional, toggle in vars)
- Watchman (for React Native / file watching)

### 🖥️ macOS System
- Finder tweaks: show hidden files, path bar, status bar
- Dock: auto-hide, instant show delay, no recent apps
- Screenshots saved to `~/Screenshots` (not desktop)
- Disable natural scroll, enable tap-to-click
- Key repeat speed up

### ✏️ VS Code
- Installed via Homebrew cask
- Extensions: Python, ESLint, Prettier, GitLens, Docker, Tailwind CSS, GitHub Copilot

## 🚀 Quick Start

```bash
# 1. Install Xcode Command Line Tools (if not already)
xcode-select --install

# 2. Install Ansible
python3 -m pip install --user ansible

# 3. Clone this repo
git clone https://github.com/jphermans/macos-dev-playbook.git
cd macos-dev-playbook

# 4. Run the playbook
ansible-playbook site.yml --ask-become-pass
```

The `--ask-become-pass` flag prompts for your sudo password (needed for some Homebrew casks and system tweaks).

## ⚙️ Customization

Edit `vars/main.yml` to toggle components on/off:

| Variable | Default | Description |
|---|---|---|
| `install_docker` | `true` | Install Docker Desktop |
| `install_vscode` | `true` | Install VS Code + extensions |
| `install_mas_apps` | `true` | Install Mac App Store apps |
| `node_version` | `lts` | Node.js version for nvm |
| `python_versions` | `["3.12"]` | Python versions via pyenv |
| `git_user_name` | `""` | Git global user.name |
| `git_user_email` | `""` | Git global user.email |

### 🔑 Git Config

Set your name and email BEFORE running:

```bash
# In vars/main.yml:
git_user_name: "Your Name"
git_user_email: "you@example.com"
```

Or the playbook will skip Git configuration (idempotent, won't overwrite existing).

### 🔐 SSH Key

The playbook checks for `~/.ssh/id_ed25519`. If missing, it generates one and prints the public key so you can add it to GitHub.

## 📁 Structure

```
.
├── site.yml                # Main playbook (entry point)
├── vars/main.yml           # All configurable variables
├── requirements.yml        # Ansible Galaxy roles (none needed by default)
├── ansible.cfg             # Ansible config
├── roles/
│   ├── homebrew/tasks/     # Homebrew, taps, casks
│   ├── shell/tasks/        # Zsh, Oh My Zsh, Starship, .zshrc
│   ├── python/tasks/       # pyenv, uv, pipx
│   ├── webstack/tasks/     # nvm, Node, pnpm, Docker
│   ├── vscode/tasks/       # VS Code + extensions
│   └── macos/tasks/        # macOS defaults and finder/dock settings
└── README.md
```

## 🔒 Security

- All downloads use HTTPS
- GPG key for `uv` is verified before install
- SSH key generation uses Ed25519 (modern, secure)
- No secrets checked in — `vars/main.yml` uses placeholder values

## ✅ Idempotent

Run this playbook as many times as you want. Every task checks current state before acting:

- Package installs → skips if already present
- File templates → only overwrites if changed
- macOS defaults → no-op if already set
- Config writes → creates backup via `backup: yes`

## 📝 License

MIT — see [LICENSE](LICENSE).
