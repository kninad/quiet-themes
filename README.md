# Quiet Themes

One palette, every format. Edit the source, run the build, never touch the generated files.

    python3 build.py             # rebuild everything here
    python3 build.py --out DIR   # trial run somewhere else

## Source

| File | What it holds |
|---|---|
| `palette.json` | 4 themes, 21 colours each, by role (`keyword`, `string`, `comment`...). `hard` and `soft` list only what differs. |
| `templates/vscode.json` | VS Code rules. `@text` is a role, `@text/40` adds transparency, `@text/0a:0c` sets it separately for dark and light. |
| `templates/code.css` | Web page and code block rules (highlight.js, Prism). |
| `templates/pandoc.css` | Page layout for Pandoc documents. |
| `build.py` | One small function per format. To add an app, write a function and add it to `TARGETS`. |

## Using the outputs

- **VS Code**: raise `version` in `palette.json`, build, then `code --install-extension quiet-themes-<version>.vsix`
- **Web**: link `quiet-themes.css`, then `<html data-theme="quiet-zenburn-soft">`
- **iTerm2**: Settings > Profiles > Colors > Color Presets > Import, from `iterm2/`
- **Sublime Text**: copy `sublime/*` to `~/Library/Application Support/Sublime Text/Packages/User/`, then UI: Select Color Scheme
- **Obsidian**: copy a folder from `obsidian/` to `<vault>/.obsidian/themes/`, then Settings > Appearance. Each has a light and a dark mode.
- **Vim**: copy `vim/colors/*` to `~/.vim/colors/`, then in `.vimrc`: `set termguicolors`, `syntax on`, `colorscheme quiet-zenburn`
- **Emacs**: `(add-to-list 'custom-theme-load-path "~/.config/quiet-themes/emacs/")` then `(load-theme 'quiet-zenburn t)`
- **Kate**: Settings > Configure Kate > Color Themes > Import, from `kate/`, then pick it as the default theme
- **Pandoc, HTML**: `pandoc -s --css ~/.config/quiet-themes/pandoc/quiet-zenburn.css in.md -o out.html`. Add `--embed-resources` for a single file to share. The `-auto` files follow light/dark mode.
- **Pandoc, PDF and Word** (code blocks only): `--syntax-highlighting ~/.config/quiet-themes/kate/quiet-solarized-light.theme`
- **Anything else**: `base16/` holds standard Base16 files. Approximate: Base16 has only 16 slots and fixed meanings.

## Repository

The generated themes are committed, so they can be used without building. The `.vsix` isn't: run `build.py` to make it.

## Credits

The VS Code rules derive from [Poimandres](https://github.com/drcmda/poimandres-theme) Storm (pmndrs.pmndrs 0.3.7, MIT). Colours are based on Zenburn, Gruvbox and Solarized.
