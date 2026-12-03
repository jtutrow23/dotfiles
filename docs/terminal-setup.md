# Fresh Mac Terminal Setup

Rebuild the Apple Silicon terminal from `~/.dotfiles`. The repository is the source of truth; do not recreate its configuration files manually.

Ghostty → Homebrew Zsh → Starship, Sheldon, fzf/fzf-tab, zoxide and mise. Homebrew manages CLI tools and apps; standalone mise manages Node LTS and Python 3.14.

## 1. Install Command Line Tools

```bash
xcode-select --install
```

After installation:

```bash
xcode-select -p
uname -m
```

Expected: `/Library/Developer/CommandLineTools` and `arm64`.

## 2. Install Homebrew

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
eval "$(/opt/homebrew/bin/brew shellenv zsh)"
brew doctor
```

Homebrew initialization is permanently supplied by the tracked `zsh/.zprofile` in step 6. No duplicate initialization is needed.

## 3. Restore the dotfiles repository

Clone your GitHub dotfiles repository into `~/.dotfiles` if it is not already there. Substitute your actual repository URL below.

```bash
git clone YOUR_REPOSITORY_URL "$HOME/.dotfiles"
cd ~/.dotfiles
```

Expected configuration layout:

```text
~/.dotfiles/
├── Brewfile
├── zsh/
│   ├── .zprofile
│   └── .zshrc
├── starship/starship.toml
├── sheldon/plugins.toml
├── ghostty/config.ghostty
├── mise/config.toml
└── scripts/defaults.sh
```

## 4. Install tracked software

Sign into the Mac App Store before installing `mas` entries. Ensure the canonical `Brewfile` does not declare `brew "mise"` or standalone language runtimes already managed by mise.

```bash
brew update
brew bundle --file="$HOME/.dotfiles/Brewfile"
brew bundle check --file="$HOME/.dotfiles/Brewfile"
```

The Brewfile supplies Zsh, Ghostty, Meslo Nerd Font, Starship, Sheldon, fzf, zoxide and the remaining CLI tools and apps. Resolve any failed installs before proceeding.

## 5. Install standalone mise

```bash
curl -fsSL https://mise.run | sh
export PATH="$HOME/.local/bin:$PATH"
"$HOME/.local/bin/mise" --version
```

If migrating an existing Homebrew installation, remove the Homebrew mise formula first with `brew uninstall mise`. Do not append a second activation line to `.zshrc`.

The tracked configuration should contain:

**`zsh/.zprofile`**

```zsh
eval "$(/opt/homebrew/bin/brew shellenv zsh)"
```

**`zsh/.zshrc`** — retain the existing configuration, including these lines once each, with PATH set before activation:

```zsh
export PATH="$HOME/.local/bin:$PATH"
eval "$("$HOME/.local/bin/mise" activate zsh)"
```

**`mise/config.toml`** — retain any other intentional settings:

```toml
[tools]
node = "lts"
python = "3.14"

[settings]
self_update.auto = true
```

## 6. Link the tracked configuration

Run this block from Terminal. It checks all source files before making changes, preserves existing configurations (including incorrect symlinks) in a timestamped backup directory, and skips already-correct links.

```bash
/bin/bash <<'BASH'
set -eu
repo="$HOME/.dotfiles"
backup="$HOME/.dotfiles-backups/$(date +%Y%m%d-%H%M%S)-$$"
sources=(zsh/.zprofile zsh/.zshrc starship/starship.toml sheldon/plugins.toml ghostty/config.ghostty mise/config.toml)
targets=(.zprofile .zshrc .config/starship.toml .config/sheldon/plugins.toml .config/ghostty/config.ghostty .config/mise/config.toml)
for src in "${sources[@]}"; do
  [[ -f "$repo/$src" ]] || { echo "Missing: $repo/$src" >&2; exit 1; }
done
for i in "${!sources[@]}"; do
  src="$repo/${sources[$i]}"
  rel="${targets[$i]}"
  dest="$HOME/$rel"
  if [[ -L "$dest" && "$(readlink "$dest")" == "$src" ]]; then
    continue
  fi
  mkdir -p "$(dirname "$dest")"
  if [[ -e "$dest" || -L "$dest" ]]; then
    mkdir -p "$backup/$(dirname "$rel")"
    mv "$dest" "$backup/$rel"
  fi
  ln -s "$src" "$dest"
done
printf 'Backup location (if needed): %s\n' "$backup"
BASH
```

## 7. Activate Homebrew Zsh and plugins

```bash
grep -qxF '/opt/homebrew/bin/zsh' /etc/shells || \
  echo '/opt/homebrew/bin/zsh' | sudo tee -a /etc/shells
chsh -s /opt/homebrew/bin/zsh
sheldon lock
exec /opt/homebrew/bin/zsh -l
```

Sheldon may clone its three plugins on first launch: `fzf-tab`, `zsh-autosuggestions`, and `zsh-syntax-highlighting`.

## 8. Install and verify runtimes

```bash
mise install
mise reshim
mise doctor
mise current
node --version
npm --version
python --version
pip --version
```

`mise doctor` should report `No problems found`. The active runtime versions may change with updates. Project-specific versions can be declared with `mise use node@22` or `mise use python@3.12` from inside that project.

## 9. Apply macOS preferences and open Ghostty

```bash
bash ~/.dotfiles/scripts/defaults.sh
```

This applies the tracked preferences, including Dock, Finder, keyboard and `.hushlogin`. Review the script before running; its `--unsafe` option reduces macOS security protections and is not part of the normal setup. Its `--update` option also runs software maintenance.

Open Ghostty from Applications. Quit and reopen it after applying the configuration. If needed, verify the font and theme using:

```bash
ghostty +list-fonts | grep -i meslo
ghostty +list-themes | grep -i catppuccin
```

## 10. Verify the finished environment

```bash
echo "$SHELL"
starship --version
sheldon --version
fzf --version
eza --version
bat --version
fd --version
rg --version
zoxide --version
mise --version
mise doctor
mise current
mise which node
mise which python
brew bundle check --file="$HOME/.dotfiles/Brewfile"
```

Expected: Homebrew Zsh, standalone mise, working Node and Python, and no missing declared packages. `type -a mise` may show a shell function; `whence -p mise` should show `~/.local/bin/mise` expanded to your home path.

Test `ls`, `ll`, `la`, `lt`, and `cat ~/.zshrc`. Press Tab after typing `cd ~/` to test fzf-tab. Use `sleep 3` to test Starship's duration display. To test zoxide:

```bash
mkdir -p ~/Desktop/zoxide-test
cd ~/Desktop/zoxide-test
cd ~
z zoxide-test
cd ~
rmdir ~/Desktop/zoxide-test
```

## Daily use

| Shortcut | Action |
|---|---|
| Ctrl-R | Fuzzy command history |
| Ctrl-T | File picker with bat previews |
| Option-C / Alt-C | Directory picker with eza previews |
| Tab | Fuzzy completion |
| `z downloads` | Jump to a learned directory |
| `ls`, `ll`, `la`, `lt` | eza listings and tree |
| `cat` | bat without paging |
| `..`, `...`, `....` | Navigate up directories |
| `gs`, `gl`, `gd` | Git status, log, diff |
| `ga`, `gc`, `gp` | Git add, commit, push |

Tracked appearance: Catppuccin Mocha, MesloLGS Nerd Font 14, two-line Powerline prompt with Git status, contextual runtimes, command duration, battery and time. Ghostty uses 10×8 padding, transparent titlebar, 0.96 opacity, blur 20 and 100000 scrollback (as described in the supplied configuration guide). Shell defaults: nano, less, XDG directories and 100000-line shared deduplicated history.

## Maintenance

Edit the canonical files inside `~/.dotfiles`, not copies. In particular, editing tools that replace files can break live symlinks.

| Changed file | Apply with |
|---|---|
| `zsh/.zshrc` or `zsh/.zprofile` | `exec zsh -l` |
| `sheldon/plugins.toml` | `sheldon lock`, then `exec zsh -l` |
| `starship/starship.toml` | Next prompt or `exec zsh -l` |
| `ghostty/config.ghostty` | Quit and reopen Ghostty |
| `mise/config.toml` | `mise install`, then `mise reshim` |
| `Brewfile` | `brew bundle --file="$HOME/.dotfiles/Brewfile"` |
| `scripts/defaults.sh` | `bash ~/.dotfiles/scripts/defaults.sh` |

Routine updates:

```bash
brew update
brew upgrade
mas upgrade
mise upgrade
sheldon lock --update
```

Standalone mise self-updates automatically; use `mise self-update` for a manual update. To include self-updating Homebrew casks, use `brew upgrade --greedy`. This does not force beta releases.

Preview undeclared Homebrew packages before removing anything:

```bash
brew bundle cleanup --file="$HOME/.dotfiles/Brewfile"
```

## Save changes

```bash
cd ~/.dotfiles
git status
git diff
```

Review changes before staging, including any old `homebrew-brewfile` still tracked. Once all desired entries are in `Brewfile`, remove the old file and stage the reviewed changes.

```bash
git add Brewfile zsh/.zprofile zsh/.zshrc mise/config.toml scripts/defaults.sh
git commit -m "Update terminal configuration"
git push
```

Stage any other intentionally changed configuration files as needed.

## Rollback

Use the backup location printed in step 6. Remove only the relevant symlink and restore its saved counterpart. For example, for `.zshrc` (substitute the actual backup directory):

```bash
backup="$HOME/.dotfiles-backups/ACTUAL_BACKUP_DIRECTORY"
if [[ -L "$HOME/.zshrc" && -e "$backup/.zshrc" ]]; then
  rm "$HOME/.zshrc"
  mv "$backup/.zshrc" "$HOME/.zshrc"
fi
exec zsh -l
```

Keep backups until the configuration has been verified. To troubleshoot a stale Homebrew mise hook after migration, restart with `exec /opt/homebrew/bin/zsh -l`; ensure only the standalone activation remains. For missing shims, run `mise reshim`.
