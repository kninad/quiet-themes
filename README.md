# Quiet Themes

Color themes with few colors, for code and writing. Based on Zenburn and Solarized.

There are four themes. Each one also comes in a Hard and a Soft version, which mainly change the background.

| Theme | Background |
|---|---|
| Quiet Zenburn | dark gray |
| Quiet Zenburn Light | cream |
| Quiet Solarized | dark teal |
| Quiet Solarized Light | pale cream |

## Install

Download the themes:

    git clone https://github.com/kninad/quiet-themes.git
    cd quiet-themes

This needs git 2.29 or newer. Run the commands below from this folder. The paths are for macOS.

### VS Code

    python3 build.py
    code --install-extension quiet-themes-1.7.0.vsix

Reload the window, then press `Cmd+K Cmd+T` and pick a Quiet theme.

### iTerm2

1. Open Settings > Profiles > Colors > Color Presets > Import.
2. Choose files from the `iterm2` folder.
3. Pick the theme from the same Color Presets menu.

### Kate

1. Open Settings > Configure Kate > Color Themes > Import.
2. Choose files from the `kate` folder.
3. Set one as the default theme.

### Sublime Text

    cp sublime/* ~/Library/Application\ Support/Sublime\ Text/Packages/User/

Open the Command Palette, run "UI: Select Color Scheme" and pick a Quiet theme.

### Obsidian

    cp -R obsidian/* /path/to/vault/.obsidian/themes/

Restart Obsidian, then pick a theme in Settings > Appearance. Each theme has a light and a dark mode.

### Vim

    mkdir -p ~/.vim/colors
    cp vim/colors/* ~/.vim/colors/

Add this to `~/.vimrc`:

    set termguicolors
    syntax on
    colorscheme quiet-zenburn

### Emacs

Add this to your init file, with the real path:

    (add-to-list 'custom-theme-load-path "/path/to/quiet-themes/emacs/")
    (load-theme 'quiet-zenburn t)

### Web pages

Link `quiet-themes.css` and name a theme:

    <html data-theme="quiet-zenburn-soft">
    <link rel="stylesheet" href="quiet-themes.css">

Without `data-theme`, the page uses Quiet Zenburn, light or dark to match the system. Code highlighted with highlight.js or Prism is colored too. In your own CSS, use variables such as `var(--q-bg)` and `var(--q-text)`.

### Pandoc

For HTML:

    pandoc -s --embed-resources --css pandoc/quiet-zenburn.css in.md -o out.html

Files ending in `-auto.css` switch between light and dark with the system.

For Word and PDF, only code blocks are colored:

    pandoc --syntax-highlighting kate/quiet-solarized-light.theme in.md -o out.docx

### Other apps

Try the files in `base16` with any app that supports Base16 themes. The colors will be close, not exact.

## Change the colors

1. Edit `palette.json`. Each color is named by its use, such as `keyword` or `comment`.
2. Run `python3 build.py`. It needs Python 3 and nothing else.
3. Install the theme again in your app.

For VS Code, also raise `version` in `palette.json`. The new number will be in the `.vsix` file name.

Do not edit the theme files directly. The build overwrites them.

To change which parts of the code get which color, edit `templates` for VS Code, web pages and the Pandoc page layout. For other apps, edit `build.py`.

## License

MIT. See [LICENSE](LICENSE). The VS Code rules come from [Poimandres](https://github.com/drcmda/poimandres-theme), also MIT.
