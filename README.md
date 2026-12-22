# Dotfiles

Personal development environment configuration for Vim/Neovim, Tmux, and Bash on macOS and Linux.

## Features

- **Neovim/Vim**: Treesitter syntax, ALE linting, Rails navigation, vim-test,
  Claude Code bridge and Copilot suggestions (Neovim only, experimental)
- **Tmux**: Terminal multiplexer with plugin management
- **Bash**: Optimized shell with git prompt and completions
- **Git**: Aliases, signed commits, custom workflow

## Requirements

- macOS (Apple Silicon/Intel) or modern Linux
- Bash 5+
- Git 2+
- Homebrew (macOS) or equivalent package manager

## Installation

### Quick Start

```bash
git clone https://github.com/philipefarias/dotfiles.git ~/.dotfiles
cd ~/.dotfiles
brew bundle install  # Install dependencies (macOS)
./install            # Link dotfiles and setup plugins
```

### What Gets Installed

**Brewfile** installs:

- Shell: bash, bash-completion, bash-git-prompt, tmux
- Editor: neovim
- Modern CLI tools: bat (cat), eza (ls), fd (find), zoxide (smart cd), ripgrep, fzf
- Data tools: jq (JSON), yq (YAML)
- Utilities: btop (process viewer), tldr (man pages), httpie (HTTP client)
- Development: git, git-delta, asdf
- Security: gnupg, pinentry-mac
- Font: Fira Code Nerd Font

**install script**:

- Creates symlinks for all config files
- Sets up Vim/Neovim with vim-plug
- Configures Tmux with TPM (Tmux Plugin Manager)
- Creates necessary directories

## Personal Configuration

Create `~/.gitconfig.local` for personal Git settings:

```ini
[user]
    name = Your Name
    email = your.email@example.com
    signingkey = ~/.ssh/id_ed25519.pub
[gpg]
    format = ssh
[gpg "ssh"]
    allowedSignersFile = ~/.ssh/allowed_signers
[credential "https://github.com"]
    username = yourusername
```

## Agents on GitHub as a GitHub App

`bin/agent-gh` makes an agent session's `gh` and https pushes act as your
GitHub App (Ruby 4.0 or newer). Deny it administration permission, or it can
change the rules that stop its merges. `<config dir>`, any full path, holds:

- `app.json`: `{"app_id": <app id>, "installation_id": <installation id>}`; `key.pem`: the App's private key, mode 0600.
- `bin/gh`, the launcher. Make it, and again if that Ruby is removed:
  `d=<config dir> && mkdir -p "$d/bin" && ruby -e 'puts "#!#{RbConfig.ruby} --disable=gems,rubyopt", "load #{File.join(Dir.home, ".dotfiles/bin/agent-gh").dump}"' > "$d/bin/gh" && chmod +x "$d/bin/gh"`
- `gitconfig` and `app.gitconfig`, one `includeIf` per repository the App is installed on:

```ini
# gitconfig
[include]
  path = ~/.gitconfig
[includeIf "hasconfig:remote.*.url:https://github.com/<owner>/<repo>*"]
  path = app.gitconfig
# app.gitconfig; <bot user id> is the id of: gh api 'users/<app slug>[bot]'
[user]
  name = <app slug>[bot]
  email = <bot user id>+<app slug>[bot]@users.noreply.github.com
[commit]
  gpgsign = false
[credential]
  helper =
  helper = !gh auth git-credential
```

An agent session needs `PATH` with `<config dir>/bin` first,
`GH_CONFIG_DIR=<config dir>` and `GIT_CONFIG_GLOBAL=<config dir>/gitconfig`:
for Claude Code, in the `env` key of the settings file of the directory sessions
start in (`PATH` as a literal value); otherwise exported before launching.

Check, in an opted-in repository in an agent session: `command -v gh`,
`git config user.name` and
`gh api installation/repositories --jq '.repositories[].name'` must show the
launcher, the bot and the App's repositories. To undo, drop the three variables
and `bin/gh`; to cut the App off, suspend its installation in GitHub's settings.

It does not stop an agent from reading or changing anything in `<config dir>`
(the key never expires), merging unless a repository ruleset lets only you,
rewriting a pull request or its runs before you merge, acting as you by clearing
the variables or driving your signed-in browser, or using `git` as you outside
the listed repositories (also over ssh or on a differently written URL).

## Key Bindings

Type `?` in your terminal for a comprehensive keybinding reference covering Bash, Git, Tmux, and Vim/Neovim.

### Quick Reference

**Vim/Neovim:**

- `<leader>t/T/a/l` - Test nearest/file/suite/last (vim-test)
- `<leader>rc/rm/rv/rs/rf` - Rails navigation (controller/model/view/spec/factory)
- `<leader>cs/cb` - Send selection/buffer to Claude Code; `<leader>ca/cd` - accept/deny its diff.
  Run `claude` in a tmux pane, then `/ide` to connect. Start Neovim with `NVIM_AI=0` to disable.
- `<M-l>` - Accept Copilot suggestion (insert mode); `<M-]>/<M-[>` cycle, `<C-]>` dismiss.
  Run `:Copilot auth` once.

**Tmux:**

- `Ctrl-a` - Prefix key
- `Ctrl-a |` - Split vertically
- `Ctrl-a -` - Split horizontally
- `Ctrl-a r` - Reload config

## Modern CLI Tools

These tools are aliased to replace standard commands:

- `cat` → **bat** - Syntax highlighting, git integration, line numbers
- `ls` → **eza** - Better colors, git status, icons
- `find` → **fd** - Simpler syntax, respects .gitignore
- `cd` → **z** (zoxide) - Jump to frequent directories (e.g., `z dotfiles`)
- `curl` → **httpie** - Human-friendly HTTP client with `http` command

Additional utilities:

- **jq/yq** - Process JSON/YAML (`cat file.json | jq '.key'`)
- **tldr** - Quick command examples (`tldr tar`)
- **btop** - Beautiful system monitor
- **fzf+fd** - Fuzzy file search with smart defaults

## Structure

```text
.
├── Brewfile              # Homebrew dependencies
├── vimrc                 # Vim/Neovim configuration
├── tmux.conf             # Tmux configuration
├── bashrc                # Bash shell configuration
├── bash_profile          # Bash login configuration
├── gitconfig             # Git configuration (generic)
├── gitignore_global      # Global gitignore patterns
├── gitmessage            # Commit message template
├── install               # Installation script
├── nvim/                 # Neovim Lua configuration
│   └── lua/config/       # Modular Lua configs
│       ├── filetypes.lua # Filetype detection for dotfiles
│       ├── treesitter.lua # Syntax highlighting
│       ├── editor.lua    # Editor enhancements
│       ├── keymaps.lua   # Additional keymaps
│       └── ai.lua        # AI assistants (experimental)
└── bin/                  # Custom scripts
    ├── ?                 # Quick keybinding reference
    ├── agent-gh          # gh as the agents' GitHub App, not as you
    ├── docker-clean      # Docker cleanup utility
    ├── git-both-merged   # Show merged branches
    └── replace           # Find and replace with ripgrep
```

## Updating

Pull latest changes and re-run install:

```bash
cd ~/.dotfiles
git pull
./install
```

Update components:

- **Vim plugins**: `:PlugUpdate` in Neovim
- **Treesitter parsers**: `:TSUpdate` in Neovim
- **Tmux plugins**: `<prefix> + U` in Tmux (or `<prefix> + I` to install new plugins)

**Note**: On first launch, Neovim automatically installs the Treesitter parsers listed in `nvim/lua/config/treesitter.lua`.

## Customization

Configuration files use conditional logic for cross-platform compatibility. Edit files directly or override in local configs:

- Bash: Add to `~/.bash_profile.local` or `~/.bashrc.local`
- Git: Add to `~/.gitconfig.local`

## License

MIT
