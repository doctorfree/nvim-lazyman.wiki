# Lazy Profile

A sample Lazy Profile for `nvim-lazyman`

- [Sorted by loading time](#sorted-by-loading-time)

## Sorted by load order

```
  Startuptime: 85.81ms

  Based on the actual CPU time of the Neovim process till UIEnter.
  This is more accurate than `nvim --startuptime`.
    LazyStart 8.96ms
    LazyDone  58.84ms (+49.88ms)
    UIEnter   85.81ms (+26.97ms)

  Profile

    ●   lazy.nvim 13.89ms
      ➜   module 1.62ms
      ➜   config 0.4ms
      ➜   spec 7.73ms
        ★   plugins.asciiart 0.09ms
        ★   plugins.bookmarks 0.06ms
        ★   plugins.chatgpt 0.11ms
        ★   plugins.coding 0.16ms
        ★   plugins.core 2.89ms
        ★   plugins.dap 0.17ms
        ★   plugins.editor 0.17ms
        ★   plugins.games 0.12ms
        ★   plugins.git 0.08ms
        ★   plugins.gitsigns 0.07ms
        ★   plugins.go 0.24ms
        ★   plugins.lsp 0.12ms
        ★   plugins.mason 0.36ms
        ★   plugins.navigator 0.22ms
        ★   plugins.nvim-ide 0.16ms
        ★   plugins.project 0.15ms
        ★   plugins.settings 0.09ms
        ★   plugins.telescope 0.31ms
        ★   plugins.theme 0.29ms
        ★   plugins.tools 0.18ms
        ★   plugins.treesitter 0.11ms
        ★   plugins.ui 0.38ms
        ★   plugins.which-key 0.09ms
        ★   plugins.window-picker 0.23ms
      ➜   state 0.37ms
      ➜   install 0.06ms
      ➜   handlers 3.69ms
        ★   go.nvim/ftdetect/filetype.vim 0.18ms
    ●  startup 36.81ms
      ➜   runtime/filetype.lua 0.19ms
      ➜  init 0.16ms
        ★   init   rnvimr 0.01ms
        ★   init   neo-tree.nvim 0ms
        ★   init   dressing.nvim 0.11ms
        ★   init   nvim-notify 0ms
        ★   init   nvim-navic 0.01ms
      ➜  start 33.92ms
        ★  start   catppuccin 18.18ms
        ★  start   tokyonight.nvim 5.65ms
        ★  start   kanagawa.nvim 0.6ms
        ★  start   monokai-pro.nvim 2.58ms
          ‒   nui.nvim 0.05ms
        ★  start   onedarkpro.nvim 1.3ms
          ‒   onedarkpro.nvim/plugin/onedarkpro.vim 0.1ms
        ★  start   nvim-tundra 0.96ms
          ‒   nvim-tundra/plugin/commands.lua 0.45ms
        ★  start   nightfox.nvim 0.94ms
          ‒   nightfox.nvim/plugin/nightfox.vim 0.07ms
        ★  start   everforest 1.05ms
        ★  start   vim-fugitive 1.52ms
          ‒   vim-fugitive/plugin/fugitive.vim 1.2ms
          ‒   vim-fugitive/ftdetect/fugitive.vim 0.06ms
        ★  start   SetColorSchemes.vim 0.49ms
          ‒   SetColorSchemes.vim/plugin/setcolorschemes.vim 0.16ms
        ★  start   gv.vim 0.5ms
          ‒   gv.vim/plugin/gv.vim 0.23ms
      ➜  rtp plugins 2.41ms
        ★   runtime/plugin/editorconfig.lua 0.17ms
        ★   runtime/plugin/health.vim 0.1ms
        ★   runtime/plugin/man.lua 0.14ms
        ★   runtime/plugin/matchit.vim 0.61ms
        ★   runtime/plugin/matchparen.vim 0.21ms
        ★   runtime/plugin/netrwPlugin.vim 0.05ms
        ★   runtime/plugin/nvim.lua 0.12ms
        ★   runtime/plugin/rplugin.vim 0.21ms
        ★   runtime/plugin/shada.vim 0.1ms
        ★   runtime/plugin/spellfile.vim 0.06ms
      ➜  after 0.09ms
    ●  VimEnter 24.67ms
      ➜   alpha-nvim 7.58ms
        ★   plenary.nvim 0.18ms
          ‒   plenary.nvim/plugin/plenary.vim 0.09ms
        ★   nvim-web-devicons 0.24ms
          ‒   nvim-web-devicons/plugin/nvim-web-devicons.vim 0.1ms
      ➜  alpha_start 17.05ms
        ★   lualine.nvim 10.31ms
          ‒   lualine-so-fancy.nvim 0.35ms
          ‒   tabline.nvim 1.13ms
    ●  VeryLazy 165.3ms
      ➜   which-key.nvim 27.98ms
        ★   which-key.nvim/plugin/which-key.vim 0.07ms
      ➜   vim-be-good 0.33ms
        ★   vim-be-good/plugin/vim-be-good.vim 0.12ms
      ➜   blackjack.nvim 1.56ms
        ★   blackjack.nvim/plugin/mappings.lua 0.14ms
        ★   after/plugin/blackjack.lua 0.99ms
      ➜   sudoku.nvim 1.13ms
      ➜   nvim-lspconfig 67.01ms
        ★   mason.nvim 7.19ms
        ★   mason-lspconfig.nvim 7.59ms
        ★   nvim-lspconfig/plugin/lspconfig.lua 1.31ms
        ★   cmp-nvim-lsp 0.78ms
          ‒   after/plugin/cmp_nvim_lsp.lua 0.64ms
        ★   neodev.nvim 36.81ms
          ‒   nvim-cmp 35.75ms
            ●   nvim-jdtls 0.47ms
              ➜   nvim-jdtls/plugin/nvim_jdtls.vim 0.09ms
            ●   cmp-buffer 4.86ms
              ➜   after/plugin/cmp_buffer.lua 4.5ms
            ●   cmp-path 0.77ms
              ➜   after/plugin/cmp_path.lua 0.62ms
            ●   cmp-cmdline 0.8ms
              ➜   after/plugin/cmp_cmdline.lua 0.64ms
            ●   cmp_luasnip 0.78ms
              ➜   after/plugin/cmp_luasnip.lua 0.67ms
            ●   nvim-cmp/plugin/cmp.lua 0.48ms
            ●   LuaSnip 25.52ms
              ➜   friendly-snippets 22.75ms
              ➜   LuaSnip/plugin/luasnip.lua 1.95ms
              ➜   LuaSnip/plugin/luasnip.vim 0.12ms
      ➜   possession.nvim 57.47ms
        ★   possession.nvim/plugin/possession.lua 0.14ms
        ★   telescope.nvim 53.78ms
          ‒   telescope-zoxide 0.5ms
          ‒   telescope-heading.nvim 0.42ms
          ‒   telescope-symbols.nvim 0.43ms
          ‒   telescope-file-browser.nvim 0.45ms
          ‒   telescope-media.nvim 0.43ms
          ‒   telescope-ui-select.nvim 0.42ms
          ‒   telescope-makefile 0.45ms
          ‒   telescope.nvim/plugin/telescope.lua 0.34ms
          ‒   nvim-treesitter 11.59ms
            ●   nvim-treesitter-textobjects 3.45ms
              ➜   nvim-treesitter-textobjects/plugin/nvim-treesitter-textobjects.vim 2.79ms
            ●   nvim-treesitter-endwise 0.99ms
              ➜   nvim-treesitter-endwise/plugin/nvim-treesitter-endwise.lua 0.79ms
            ●   nvim-ts-hint-textobject 0.27ms
              ➜   nvim-ts-hint-textobject/plugin/tsht.vim 0.11ms
            ●   nvim-ts-autotag 1.69ms
              ➜   nvim-ts-autotag/plugin/nvim-ts-autotag.vim 1.06ms
            ●   playground 0.95ms
              ➜   playground/plugin/nvim-treesitter-playground.lua 0.78ms
            ●   nvim-treesitter/plugin/nvim-treesitter.lua 0.76ms
          ‒   toggleterm.nvim 3.77ms
          ‒   noice.nvim 5.14ms
      ➜   ChatGPT.nvim 5.56ms
        ★   ChatGPT.nvim/plugin/chatgpt.lua 0.24ms
      ➜   vim-repeat 0.27ms
      ➜   nvim-autopairs 2.53ms
      ➜   mini.comment 1.21ms
    ●   nvim-notify 2.4ms
```

## Sorted by loading time

```
  Startuptime: 85.81ms

  Based on the actual CPU time of the Neovim process till UIEnter.
  This is more accurate than `nvim --startuptime`.
    LazyStart 8.96ms
    LazyDone  58.84ms (+49.88ms)
    UIEnter   85.81ms (+26.97ms)

  Profile

    ●  VeryLazy 165.3ms
      ➜   nvim-lspconfig 67.01ms
        ★   neodev.nvim 36.81ms
          ‒   nvim-cmp 35.75ms
            ●   LuaSnip 25.52ms
              ➜   friendly-snippets 22.75ms
              ➜   LuaSnip/plugin/luasnip.lua 1.95ms
              ➜   LuaSnip/plugin/luasnip.vim 0.12ms
            ●   cmp-buffer 4.86ms
              ➜   after/plugin/cmp_buffer.lua 4.5ms
            ●   cmp-cmdline 0.8ms
              ➜   after/plugin/cmp_cmdline.lua 0.64ms
            ●   cmp_luasnip 0.78ms
              ➜   after/plugin/cmp_luasnip.lua 0.67ms
            ●   cmp-path 0.77ms
              ➜   after/plugin/cmp_path.lua 0.62ms
            ●   nvim-cmp/plugin/cmp.lua 0.48ms
            ●   nvim-jdtls 0.47ms
              ➜   nvim-jdtls/plugin/nvim_jdtls.vim 0.09ms
        ★   mason-lspconfig.nvim 7.59ms
        ★   mason.nvim 7.19ms
        ★   nvim-lspconfig/plugin/lspconfig.lua 1.31ms
        ★   cmp-nvim-lsp 0.78ms
          ‒   after/plugin/cmp_nvim_lsp.lua 0.64ms
      ➜   possession.nvim 57.47ms
        ★   telescope.nvim 53.78ms
          ‒   nvim-treesitter 11.59ms
            ●   nvim-treesitter-textobjects 3.45ms
              ➜   nvim-treesitter-textobjects/plugin/nvim-treesitter-textobjects.vim 2.79ms
            ●   nvim-ts-autotag 1.69ms
              ➜   nvim-ts-autotag/plugin/nvim-ts-autotag.vim 1.06ms
            ●   nvim-treesitter-endwise 0.99ms
              ➜   nvim-treesitter-endwise/plugin/nvim-treesitter-endwise.lua 0.79ms
            ●   playground 0.95ms
              ➜   playground/plugin/nvim-treesitter-playground.lua 0.78ms
            ●   nvim-treesitter/plugin/nvim-treesitter.lua 0.76ms
            ●   nvim-ts-hint-textobject 0.27ms
              ➜   nvim-ts-hint-textobject/plugin/tsht.vim 0.11ms
          ‒   noice.nvim 5.14ms
          ‒   toggleterm.nvim 3.77ms
          ‒   telescope-zoxide 0.5ms
          ‒   telescope-makefile 0.45ms
          ‒   telescope-file-browser.nvim 0.45ms
          ‒   telescope-symbols.nvim 0.43ms
          ‒   telescope-media.nvim 0.43ms
          ‒   telescope-ui-select.nvim 0.42ms
          ‒   telescope-heading.nvim 0.42ms
          ‒   telescope.nvim/plugin/telescope.lua 0.34ms
        ★   possession.nvim/plugin/possession.lua 0.14ms
      ➜   which-key.nvim 27.98ms
        ★   which-key.nvim/plugin/which-key.vim 0.07ms
      ➜   ChatGPT.nvim 5.56ms
        ★   ChatGPT.nvim/plugin/chatgpt.lua 0.24ms
      ➜   nvim-autopairs 2.53ms
      ➜   blackjack.nvim 1.56ms
        ★   after/plugin/blackjack.lua 0.99ms
        ★   blackjack.nvim/plugin/mappings.lua 0.14ms
      ➜   mini.comment 1.21ms
      ➜   sudoku.nvim 1.13ms
      ➜   vim-be-good 0.33ms
        ★   vim-be-good/plugin/vim-be-good.vim 0.12ms
      ➜   vim-repeat 0.27ms
    ●  startup 36.81ms
      ➜  start 33.92ms
        ★  start   catppuccin 18.18ms
        ★  start   tokyonight.nvim 5.65ms
        ★  start   monokai-pro.nvim 2.58ms
          ‒   nui.nvim 0.05ms
        ★  start   vim-fugitive 1.52ms
          ‒   vim-fugitive/plugin/fugitive.vim 1.2ms
          ‒   vim-fugitive/ftdetect/fugitive.vim 0.06ms
        ★  start   onedarkpro.nvim 1.3ms
          ‒   onedarkpro.nvim/plugin/onedarkpro.vim 0.1ms
        ★  start   everforest 1.05ms
        ★  start   nvim-tundra 0.96ms
          ‒   nvim-tundra/plugin/commands.lua 0.45ms
        ★  start   nightfox.nvim 0.94ms
          ‒   nightfox.nvim/plugin/nightfox.vim 0.07ms
        ★  start   kanagawa.nvim 0.6ms
        ★  start   gv.vim 0.5ms
          ‒   gv.vim/plugin/gv.vim 0.23ms
        ★  start   SetColorSchemes.vim 0.49ms
          ‒   SetColorSchemes.vim/plugin/setcolorschemes.vim 0.16ms
      ➜  rtp plugins 2.41ms
        ★   runtime/plugin/matchit.vim 0.61ms
        ★   runtime/plugin/matchparen.vim 0.21ms
        ★   runtime/plugin/rplugin.vim 0.21ms
        ★   runtime/plugin/editorconfig.lua 0.17ms
        ★   runtime/plugin/man.lua 0.14ms
        ★   runtime/plugin/nvim.lua 0.12ms
        ★   runtime/plugin/shada.vim 0.1ms
        ★   runtime/plugin/health.vim 0.1ms
        ★   runtime/plugin/spellfile.vim 0.06ms
        ★   runtime/plugin/netrwPlugin.vim 0.05ms
      ➜   runtime/filetype.lua 0.19ms
      ➜  init 0.16ms
        ★   init   dressing.nvim 0.11ms
        ★   init   nvim-navic 0.01ms
        ★   init   rnvimr 0.01ms
        ★   init   neo-tree.nvim 0ms
        ★   init   nvim-notify 0ms
      ➜  after 0.09ms
    ●  VimEnter 24.67ms
      ➜  alpha_start 17.05ms
        ★   lualine.nvim 10.31ms
          ‒   tabline.nvim 1.13ms
          ‒   lualine-so-fancy.nvim 0.35ms
      ➜   alpha-nvim 7.58ms
        ★   nvim-web-devicons 0.24ms
          ‒   nvim-web-devicons/plugin/nvim-web-devicons.vim 0.1ms
        ★   plenary.nvim 0.18ms
          ‒   plenary.nvim/plugin/plenary.vim 0.09ms
    ●   lazy.nvim 13.89ms
      ➜   spec 7.73ms
        ★   plugins.core 2.89ms
        ★   plugins.ui 0.38ms
        ★   plugins.mason 0.36ms
        ★   plugins.telescope 0.31ms
        ★   plugins.theme 0.29ms
        ★   plugins.go 0.24ms
        ★   plugins.window-picker 0.23ms
        ★   plugins.navigator 0.22ms
        ★   plugins.tools 0.18ms
        ★   plugins.editor 0.17ms
        ★   plugins.dap 0.17ms
        ★   plugins.nvim-ide 0.16ms
        ★   plugins.coding 0.16ms
        ★   plugins.project 0.15ms
        ★   plugins.lsp 0.12ms
        ★   plugins.games 0.12ms
        ★   plugins.chatgpt 0.11ms
        ★   plugins.treesitter 0.11ms
        ★   plugins.which-key 0.09ms
        ★   plugins.asciiart 0.09ms
        ★   plugins.settings 0.09ms
        ★   plugins.git 0.08ms
        ★   plugins.gitsigns 0.07ms
        ★   plugins.bookmarks 0.06ms
      ➜   handlers 3.69ms
        ★   go.nvim/ftdetect/filetype.vim 0.18ms
      ➜   module 1.62ms
      ➜   config 0.4ms
      ➜   state 0.37ms
      ➜   install 0.06ms
    ●   nvim-notify 2.4ms
```
