# dotfiles

Personal configuration files for macOS, managed via symlinks.

## setup

```sh
git clone https://github.com/ryancharris/dotfiles ~/dotfiles
~/dotfiles/install.sh
```

> [!NOTE]
> Installs Homebrew (if missing), all CLI tools and GUI apps from the [`Brewfile`](Brewfile), and creates symlinks.

## tools

| Tool | Description | Keymaps |
|------|-------------|:-------:|
| [aerospace](https://nikitabobko.github.io/AeroSpace/guide) | Tiling window manager | [→](aerospace/README.md) |
| [diffnav](https://github.com/dlvhdr/diffnav) | Diff viewer | — |
| [gh-dash](https://github.com/dlvhdr/gh-dash) | GitHub dashboard | — |
| [git](https://www.git-scm.com/) | Version control | — |
| [git-delta](https://dandavison.github.io/delta/) | Git pager | — |
| [kitty](https://sw.kovidgoyal.net/kitty/) | Terminal emulator | [→](kitty/README.md) |
| [nvim](https://neovim.io/) | Editor | [→](nvim/README.md) |
| [starship](https://starship.rs/) | Shell prompt | — |
| [zsh](https://www.zsh.org/) | Shell | [→](zsh/README.md) |

## agents

See `agents/AGENTS.md` for shared agent conventions.
Personal agent skills live in [ryancharris/skills](https://github.com/ryancharris/skills).
