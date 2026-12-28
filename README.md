# Quiet Themes

Color themes with few colors, for code and writing. Based on Zenburn and Solarized.

![The four Quiet themes](media/themes.png)

Each theme also comes in Hard and Soft.

![Hard, normal and Soft versions of each theme](media/contrast.png)

## Install

    git clone https://github.com/kninad/quiet-themes.git
    cd quiet-themes

Needs git 2.29 or newer.

**VS Code**

    python3 build.py
    code --install-extension quiet-themes-1.7.0.vsix

**Other apps**

| App | How |
|---|---|
| iTerm2 | Settings > Profiles > Colors > Color Presets > Import, from `iterm2` |
| Kate | Settings > Configure Kate > Color Themes > Import, from `kate` |
| Sublime Text | Copy `sublime/*` to `Packages/User` |
| Obsidian | Copy a folder from `obsidian` to `.obsidian/themes` in your vault |
| Vim | Copy `vim/colors/*` to `~/.vim/colors`, then `set termguicolors` and `colorscheme quiet-zenburn` |
| Emacs | Add `emacs` to `custom-theme-load-path`, then `(load-theme 'quiet-zenburn t)` |
| Web | Link `quiet-themes.css`, then `<html data-theme="quiet-zenburn">` |
| Pandoc | `pandoc -s --css pandoc/quiet-zenburn.css in.md -o out.html` |
| Base16 apps | Use the files in `base16`. Colors are close, not exact. |

## Change the colors

Edit `palette.json`, run `python3 build.py`, then install again. For VS Code, also raise `version` in `palette.json`. Do not edit the theme files, because the build overwrites them.

## License

[MIT](LICENSE). The VS Code rules come from [Poimandres](https://github.com/drcmda/poimandres-theme), also MIT.
