<h1 align="center">Lazyman Neovim Configuration</h1>

<div align="center"><p>
<img src="screenshots/alpha.png" style="width:800px;height:600px;">
</p><p>
<img src="screenshots/diagnostics.png" style="width:800px;height:600px;">
</p>
</div>

The `nvim-lazyman` Neovim configuration is a synthesis of the best features
from LazyVim, AstroNvim, the Allaman config, and several others combined
with some features from my `vim-plug` based Vim configuration.

One of the features of the `nvim-lazyman` Neovim configuration is the
`lua/configuration.lua` configuration file which allows the user to
enable or disable a variety of features. For example, this file controls
which dashboard is used, whether Noice is enabled, which session manager
is used, which theme is used, and much more.

This document will attempt to describe the features, options, plugin
configurations, and key bindings of the `nvim-lazyman` Neovim configuration.

## Features

The primary feature of the `nvim-lazyman` Neovim configuration is the inclusion
of the `lazyman` command to easily install, initialize, manage, and explore
multiple Neovim configurations.

### General ⚙️

- Package management and plugin configuration via [lazy.nvim](https://github.com/folke/lazy.nvim)
- Mnemonic keyboard mappings inspired by [Spacemacs](https://www.spacemacs.org/) via [which-key.nvim](https://github.com/folke/which-key.nvim); no more than three keystrokes for each keybinding
- Replace the UI for messages, cmdline and popupmenu via [noice.nvim](https://github.com/folke/noice.nvim)
- Fully featured status line via [lualine](https://github.com/nvim-lualine/lualine.nvim) and [tabline](https://github.com/kdheepak/tabline.nvim)
- Terminal integration via [nvim-toggleterm.lua](https://github.com/akinsho/nvim-toggleterm.lua)
- Terminal management via [terminal.nvim](https://github.com/rebelot/terminal.nvim)
- Fancy notifications via [nvim-notify](https://github.com/rcarriga/nvim-notify)
- Code diagnostics via [LSP](https://github.com/neovim/nvim-lspconfig)
- Dashboard via [alpha.nvim](https://github.com/goolord/alpha-nvim) with recent files and quick links
- Multiple preconfigured themes: [catppuccin](https://github.com/catppuccin/nvim), [tokyonight](https://github.com/folke/tokyonight.nvim), [nightfox](https://github.com/EdenEast/nightfox.nvim), [tundra](https://github.com/sam4llis/nvim-tundra), [monokai-pro](https://github.com/loctvl842/monokai-pro.nvim), [kanagawa](https://github.com/rebelot/kanagawa.nvim), [onedarkpro](https://github.com/olimorris/onedarkpro.nvim), and [everforest](https://github.com/neanias/everforest-nvim)
- Over 90 plugins
- Fast startup < 70 ms 🚀

#### Lazyman Neovim Terminal

The `Lazyman` Neovim configuration includes Neovim Terminal management via
[terminal.nvim](https://github.com/rebelot/terminal.nvim). This Neovim terminal
is preconfigured for execution of the `lazyman` command. A shortcut key
binding to execute `lazyman` in a Neovim terminal has also been provided:
(`<leader>lm`). While in Neovim with the default `nvim-Lazyman` configuration,
pressing `,lm` will execute the `lazyman` command in a Neovim floating terminal
window. Alternately, executing the Neovim command `:Lazyman` will also
bring up the `lazyman` command in a Neovim terminal.

If [Asciiville](https://github.com/doctorfree/Asciiville) is installed,
pressing `,A` or executing the `:Asciiville` Neovim command will execute
the `asciiville` command in a Neovim floating terminal window.

If the `htop` command is available, `:Htop` will execute the `htop` system
monitor in a floating Neovim terminal window.

This preconfigured Neovim terminal capability is only available in the
`Lazyman` Neovim configuration and not in the other configs.

### Navigation 🧭

- [Telescope.nvim](https://github.com/nvim-telescope/telescope.nvim) for all your search needs
- Project management with [Project.nvim](https://github.com/ahmedkhalf/project.nvim)
- File tree navigation/manipulation via [neo-tree](https://github.com/nvim-neo-tree/neo-tree.nvim)
- Better Tmux navigation with your home row via [Navigator.nvim](https://github.com/numToStr/Navigator.nvim)
- Convenient jumping through windows with [nvim-window-picker](https://gitlab.com/s1n7ax/nvim-window-picker)

### Coding 🖥️

- Auto completion powered by [nvim-cmp](https://github.com/hrsh7th/nvim-cmp)
- Built-in LSP configured via [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig), [mason](https://github.com/williamboman/mason.nvim), and [mason-lspconfig](https://github.com/williamboman/mason-lspconfig.nvim)
- Debugging for Go and Python via [nvim-dap](https://github.com/mfussenegger/nvim-dap) and friends
- [Treesitter](https://github.com/nvim-treesitter/nvim-treesitter) and [Tresitter-textobjects](https://github.com/nvim-treesitter/nvim-treesitter-textobjects) for your syntax needs
- Auto formatting via [null-ls.nvim](https://github.com/jose-elias-alvarez/null-ls.nvim)
- Excellent Go support via LSP and [go.nvim](https://github.com/ray-x/go.nvim) including sensible keybindings
- Always know where you are in your code via [nvim-navic](https://github.com/SmiteshP/nvim-navic)
- Git integration via [Neogit](https://github.com/TimUntersberger/neogit) and [gitsigns](https://github.com/lewis6991/gitsigns.nvim)
- Outlining symbols with [symbols-outline.nvim](https://github.com/simrat39/symbols-outline.nvim)
- Snippets provided by [Luasnip](https://github.com/L3MON4D3/LuaSnip) and [friendly snippets](https://github.com/rafamadriz/friendly-snippets) with autocompletion
- Schema integration via LSPs for Kubernetes, package.json, GitHub workflows, gitlab-ci.yml, kustomization.yaml, and more

<details>
<summary>Go development</summary>

![](./screenshots/go-dev.png)

</details>

<details>
<summary>Debugging via DAP</summary>

![](./screenshots/dap.png)

</details>

## Key bindings

<details>
<summary>Leader Key Clusters via which-key</summary>

![](./screenshots/which-key.png)

See `./lua/plugins/which-key.lua` for details.

</details>

## Docker

If you have [Docker](https://www.docker.com/) on your system you can try out this config via the provided `Dockerfile`

### Build the image

You can build the Docker image locally on your own:

```sh
docker build -t nvim .
```

### Start neovim

```sh
docker run --name nvim --rm -it nvim
```

### Mount a local directory (to ~/mount) and start nvim

```sh
docker run --name nvim --rm -it -v ${HOME}/tmp:/home/nvim/mount nvim
```

### Start container in bash instead of nvim

```sh
docker run --name nvim --rm -it --entrypoint=/bin/bash nvim
```

## Installation

I created an installation [script](install.sh) that sets up all required tools on a fresh machine to work with my Neovim config.

For now, it works on Debian/Ubuntu and Arch. MacOS will be added soon.

USE AT YOUR OWN RISK!!

## Requirements

There are some tools that are required in order to use some features/plugins:

### Tools

- [ripgrep](https://github.com/BurntSushi/ripgrep)
- [fd](https://github.com/sharkdp/fd)
- [fzf](https://github.com/junegunn/fzf)
- make and gcc or clang for [telescope-fzf-native.nvim](https://github.com/nvim-telescope/telescope-fzf-native.nvim)

For neo-tree delete functionality:

- [trash-cli](https://github.com/andreafrancia/trash-cli)

For Latex functionality:

- [Tectonic](https://tectonic-typesetting.github.io/en-US/)
- [Skim](https://skim-app.sourceforge.io/)

### LSPs, Formatting, Linters, DAP

The following programs should be installed on your system so that the appropriate tools can be installed:

- Go
- Python
- NodeJs > 12
- Cargo

#### Go

Go related dependencies are managed by `go.nvim` and are installed by running `:GoInstallBinaries` (when a Go file is loaded). They are installed in your `$GOPATH`.

#### All other

All other dependencies are managed by [Mason](https://github.com/williamboman/mason.nvim). Tools are installed by running `:MasonToolsInstall` (in `vim.fn.std path("data") .. "mason"`). [Mason requirements](https://GitHub.com/William beman/mason.nvim#requirements) must be available on your system.

## Bindings

| Mode    | key                    | binding                                                |
| ------- | ---------------------- | ------------------------------------------------------ |
| n       | space                  | Leader key                                             |
| n       | \<c-h \| j \| k \| l\> | Change window focus (including Tmux panes)             |
| n       | \<leader\>Tab          | Switch to previously opened buffer                     |
| n       | \<Tab\>                | Switch to next buffer (bnext)                          |
| n       | \<S-Tab\>              | Switch to previous buffer (bprevious)                  |
| n       | st                     | Visual selection with Treesitter hint textobject       |
| v       | sa                     | Add surrounding                                        |
| n       | sd                     | Delete surrounding                                     |
| n       | sr                     | Replace surrounding                                    |
| n       | \<c-Tab\>              | Start auto completion (without typing anything)        |
| n/v     | ga                     | Start mini.align (align text)                          |
| n       | gcc                    | Toggle line comment                                    |
| n/v     | gc                     | Toggle line comment (works with movements like `gcip`) |
| n       | ss                     | Search 2 char (mini.jump2d)                            |
| i/s     | \<c-j\>                | Luasnip expand/forward                                 |
| i/s     | \<c-k\>                | Luasnip backward                                       |
| i       | \<c-h\>                | Luasnip select choice                                  |
| n       | \<c-n\>                | Toggleterm (opens/hides a full terminal in Neovim)     |
| i       | \<c-l\>                | Move out of closing brackets                           |
| n       | \<CR\>                 | Start incremental selection                            |
| v       | \<Tab\>                | Increment selection                                    |
| v       | \<S-Tab\>              | Decrement selection                                    |
| n       | \<c-f\>                | Search buffer                                          |
| i/v/n/s | \<c-s\>                | Save file                                              |

Hit `<leader>` to start `which-key` which gives you more mappings grouped by topic.

## Structure

`tree1 .`

```sh
.
├── ftplugin         # file specific settings
├── init.lua         # main entry point
├── lazy-lock.json   # Lockfile for Lazy.nvim
├── lazyman.sh       # lazyman command shell script
├── lua              # lua configuration
├── man              # lazyman formatted manual page
├── markdown         # lazyman manual page source
├── scripts          # convenience bash scripts (install_neovim.sh)
├── snippets         # snippets directory (luasnip style)
```

`tree1 lua`

```sh
lua
├── autocmds.lua      # autocmds for various things
├── config            # configuration folder for plugins
├── configuration.lua # lazyman configuration
├── globals.lua       # global functions
├── lazy.lua          # Lazy configuration
├── keymaps.lua       # key bindings
├── options.lua       # vim options
├── plugins           # plugins and their configuration
├── themes            # themes and their configuration
├── utils             # utility functions
```

Each plugin to be installed is defined in `./lua/plugins/` in a separate file.

## User configuration

The intention of my Neovim configuration was never to be a fully customizable "distribution" like LunarVim, SpaceVim, etc. but from time to time I like to change my color scheme and the idea of making this configurable came to my mind. Based upon this idea I implemented some further lightweight configuration options that might be useful.

All options can be found in `./lua/settings.lua`.

## Adding LSPs

You can add LSPs via `lsp_servers` in settings.lua. The server will be installed by Mason und loaded by nvim-lspconfig. If you want to pass settings for the LSP have a look at `./lua/plugins/lsp/settings/` how to add settings for specific LSPs.

## Remove plugins

You can remove unwanted plugins by just removing the appropriate file in `./lua/plugins/`. Lazy will take care of removing the plugin.

**Keep in mind that some plugins are configured to work in conjunction with other plugins. For instance, autopairs is configured in `./lua/vim/config/treesitter.lua`. For now there is no logic implemented that cross-checks such dependencies.**

## Add plugins

If you want to follow my method adding a plugin is straight forward:

Create a file in `./lua/plugins/` following the expected format of Lazy.

Open another instance of Neovim (I always try to keep one running instance of Neovim open in case I messed up my config) and run `Lazy sync`.

## Inspiration

- [LazyVim](https://github.com/LazyVim/LazyVim)
- [LunarVim](https://github.com/LunarVim/LunarVim)
- [SpaceVim](https://spacevim.org/)
- [Doom-nvim](https://github.com/NTBBloodbath/doom-nvim)
- [spf13-vim](https://github.com/spf13/spf13-vim)
- [NvChad](https://nvchad.github.io/)
- [Janus](https://github.com/carlhuda/janus)
