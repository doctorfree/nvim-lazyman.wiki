<h1 align="center">Lazyman Neovim Configuration</h1>

<div align="center"><p>
<img src="screenshots/plugins.png" style="width:800px;height:600px;">
</p>
</div>

The `nvim-Lazyman` Neovim configuration is a synthesis of the best features
from `LazyVim`, `AstroNvim`, the `Allaman`, `ONNO`, and `Ecovim` configs, and
several others combined with some features from my `vim-plug` based Vim
configuration and many enhancements.

One of the features of the `nvim-Lazyman` Neovim configuration is the
`lua/configuration.lua` configuration file which allows the user to
enable or disable a variety of features. For example, this file controls
which dashboard is used, whether Noice is enabled, which session manager
is used, which theme is used, and much more.

This document will attempt to describe the features, options, plugin
configurations, and key bindings of the `nvim-Lazyman` Neovim configuration.

Details of the `nvim-Lazyman` configuration menu system can be viewed in the
[source code listing](lazyman_config). Similar menu configuration systems can
be found for the [nvim-LazyIde configuration](lzyide_config) and the
[nvim-Webdev configuration](webdev_config). These may be the first and only
Neovim menu configuration systems in existence. Let us know if others exist.

## Features

The primary feature of the `nvim-Lazyman` Neovim configuration is the inclusion
of the `lazyman` command to easily install, initialize, manage, and explore
multiple Neovim configurations. In addition, the `lazyman` command provides
a menu interface to manage multiple Neovim configurations and sub-menus to
easily configure and manage the Lazyman Neoovim configuration.

- `lazyman` command to easily install, initialize, manage, and explore multiple Neovim configurations
- support for Lazy, Packer, and vim-plug plugin managers
- automated installation of dependencies, tools, language servers, and Neovim 0.9
- richly configured `nvim-Lazyman` Neovim configuration
- interactive menu interface for ease of management
- 31 supported Neovim configurations out of the box, additional custom configs
- convenience shell functions and aliases with fuzzy search and selection
- vimdoc help for `nvim-Lazyman` with `:h nvim-Lazyman`

### Lazyman Neovim Configuration Features

#### General ⚙️

<div align="center"><p>
<img src="screenshots/alpha.png" style="width:800px;height:600px;">
</p>
</div>

- Package management and plugin configuration via [lazy.nvim](https://github.com/folke/lazy.nvim)
- [Multiple namespaces](#multiple-namespace-support), it is really 3 configurations in one. Switch between namespaces with the `conf.namespace` setting in `lua/configuration.lua` or via the Lazyman menu system (`lazyman -F`).
- Easily configure theme, active plugins, and their configuration via [configuration.lua](lua/configuration.lua)
- Preconfigured themes: [catppuccin](https://github.com/catppuccin/nvim), [tokyonight](https://github.com/folke/tokyonight.nvim), [nightfox](https://github.com/EdenEast/nightfox.nvim), [tundra](https://github.com/sam4llis/nvim-tundra), [dracula](https://github.com/Mofiqul/dracula.nvim), [kanagawa](https://github.com/rebelot/kanagawa.nvim), [onedarkpro](https://github.com/olimorris/onedarkpro.nvim), [everforest](https://github.com/neanias/everforest-nvim), [monokai-pro](https://github.com/loctvl842/monokai-pro.nvim)
  - Keymap to toggle transparency for several color schemes (`,ut`)
- Auto-configure ChatGPT (GPT-4) if `OPENAI_API_KEY` is found in the environment using [ChatGPT.nvim](https://github.com/jackMort/ChatGPT.nvim)
  - Uses ChatGPT prompts from [Awesome ChatGPT Prompts](https://github.com/f/awesome-chatgpt-prompts)
- Custom Lazyman Cheat Sheets using [cheatsheet.nvim](https://github.com/sudormrfbin/cheatsheet.nvim)
  - `:Cheatsheet` command, fuzzy search `lazyman` for custom Lazyman keymaps
- Mnemonic keyboard mappings inspired by [Spacemacs](https://www.spacemacs.org/) via [which-key.nvim](https://github.com/folke/which-key.nvim); no more than three keystrokes for each keybinding
- Replace the UI for messages, cmdline and popup menu via [noice.nvim](https://github.com/folke/noice.nvim)
- Fully featured status line via [lualine](https://github.com/nvim-lualine/lualine.nvim) and [tabline](https://github.com/kdheepak/tabline.nvim)
- Terminal integration via [nvim-toggleterm.lua](https://github.com/akinsho/nvim-toggleterm.lua)
- [Terminal management](#lazyman-neovim-terminal) via [terminal.nvim](https://github.com/rebelot/terminal.nvim)
  - Preconfigured Neovim terminal execution of `lazyman` command (`<leader>lm`)
  - Preconfigured Neovim terminal execution of `asciiville` command (`<leader>A`)
  - Preconfigured Neovim terminal execution of `htop` command (`<leader>H`)
- Fancy notifications via [nvim-notify](https://github.com/rcarriga/nvim-notify)
- Code diagnostics via [LSP](https://github.com/neovim/nvim-lspconfig)
- Choice of preconfigured dashboard: [alpha](https://github.com/goolord/alpha-nvim) (default), [dashboard-nvim](https://github.com/nvimdev/dashboard-nvim), or [mini.starter](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-starter.md)
- Neovim games for fun and learning ([Sudoku](https://github.com/jim-fx/sudoku.nvim), [Blackjack](https://github.com/alanfortlink/blackjack.nvim), [vim-be-good](https://github.com/ThePrimeagen/vim-be-good) practice basic movements, and more).
  - Key map `<leader>G` (e.g. `,G`) displays the available games and amusements.
- Github actions to publish docker image on Docker Hub, check spelling/syntax, and auto-generate vim help doc (see `.github/workflows/*.yml`)
- Over 100 plugins with custom configuration

#### Navigation 🧭

- [Telescope.nvim](https://github.com/nvim-telescope/telescope.nvim) for all your search needs
- Project management with [Project.nvim](https://github.com/ahmedkhalf/project.nvim)
- File tree navigation/manipulation via [neo-tree](https://github.com/nvim-neo-tree/neo-tree.nvim)
- Better Tmux navigation with your home row via [Navigator.nvim](https://github.com/numToStr/Navigator.nvim)
- Convenient jumping through windows with [nvim-window-picker](https://gitlab.com/s1n7ax/nvim-window-picker)

#### Coding 🖥️

<div align="center"><p>
<img src="screenshots/diagnostics.png" style="width:800px;height:600px;">
</p>
</div>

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

<details>
<summary>Go development</summary>

![](./screenshots/go-dev.png)

</details>

<details>
<summary>Debugging via DAP</summary>

![](./screenshots/dap.png)

</details>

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

#### Multiple namespace support

The Lazyman Neovim configuration supports multiple namespaces, each of which
has its own separate and distinct configuration, options, plugins, and style.

Use the Lazyman configuration menu to select a namespace (`lazyman -F`).

The default namespace is `free`. This was the traditional namespace used by
all previous versions of Lazyman:

<div align="center"><p>
<img src="screenshots/free.png" style="width:1040px;height:643px;">
</p>
</div>

The `onno` namespace is based on the `ONNO` Lazyman Neovim configuration:

<div align="center"><p>
<img src="screenshots/onno.png" style="width:1040px;height:643px;">
</p>
</div>

The `ecovim` namespace is based on the `Ecovim` Lazyman Neovim configuration:

<div align="center"><p>
<img src="screenshots/ecovim.png" style="width:1040px;height:643px;">
</p>
</div>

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

The [installation script](install_neovim) sets up all required tools on a fresh
machine to work with the Lazyman Neovim config. The installation script can
be invoked with `lazyman -I`.
