# Lazy Profile

A sample Lazy Profile for `nvim-lazyman`

- [Sorted by loading time](#sorted-by-loading-time)

## Sorted by load order

```
  Startuptime: 259.94ms

    LazyStart 7.85ms
    LazyDone  42.92ms (+35.07ms)
    UIEnter   259.94ms (+217.03ms)

  Profile

    ●   lazy.nvim 13.69ms
      ➜   module 0.93ms
      ➜   config 0.95ms
      ➜   spec 7.63ms
        ★   plugins.asciiart 0.11ms
        ★   plugins.bookmarks 0.06ms
        ★   plugins.chatgpt 0.06ms
        ★   plugins.coding 0.46ms
        ★   plugins.core 2.98ms
        ★   plugins.dap 0.13ms
        ★   plugins.editor 0.32ms
        ★   plugins.games 0.16ms
        ★   plugins.git 0.1ms
        ★   plugins.gitsigns 0.07ms
        ★   plugins.go 0.07ms
        ★   plugins.lsp 0.09ms
        ★   plugins.mason 0.12ms
        ★   plugins.navigator 0.05ms
        ★   plugins.null-ls 0.09ms
        ★   plugins.nvim-ide 0.05ms
        ★   plugins.project 0.09ms
        ★   plugins.settings 0.1ms
        ★   plugins.telescope 0.29ms
        ★   plugins.theme 0.1ms
        ★   plugins.tools 0.34ms
        ★   plugins.treesitter 0.1ms
        ★   plugins.ui 0.18ms
        ★   plugins.which-key 0.24ms
        ★   plugins.window-picker 0.09ms
      ➜   state 0.39ms
      ➜   install 0.09ms
      ➜   handlers 3.7ms
        ★   go.nvim/ftdetect/filetype.vim 0.14ms
    ●  startup 22.73ms
      ➜   runtime/filetype.lua 0.19ms
      ➜  init 0.23ms
        ★   init   nvim-notify 0ms
        ★   init   rnvimr 0.01ms
        ★   init   dressing.nvim 0.18ms
        ★   init   nvim-navic 0.01ms
      ➜  start 20.09ms
        ★  start   kanagawa.nvim 0.83ms
        ★  start   onedarkpro.nvim 1.57ms
          ‒   onedarkpro.nvim/plugin/onedarkpro.vim 0.09ms
        ★  start   catppuccin 4.36ms
        ★  start   nvim-tundra 1.92ms
          ‒   nvim-tundra/plugin/commands.lua 0.75ms
        ★  start   tokyonight.nvim 2.81ms
        ★  start   dracula.nvim 0.82ms
        ★  start   monokai-pro.nvim 2.64ms
          ‒   nui.nvim 0.07ms
        ★  start   everforest 1.01ms
        ★  start   nightfox.nvim 1.4ms
          ‒   nightfox.nvim/plugin/nightfox.vim 0.1ms
        ★  start   SetColorSchemes.vim 0.41ms
          ‒   SetColorSchemes.vim/plugin/setcolorschemes.vim 0.17ms
        ★  start   gv.vim 0.58ms
          ‒   gv.vim/plugin/gv.vim 0.21ms
        ★  start   vim-fugitive 1.48ms
          ‒   vim-fugitive/plugin/fugitive.vim 1.14ms
          ‒   vim-fugitive/ftdetect/fugitive.vim 0.05ms
      ➜  rtp plugins 2.08ms
        ★   runtime/plugin/editorconfig.lua 0.21ms
        ★   runtime/plugin/health.vim 0.1ms
        ★   runtime/plugin/man.lua 0.14ms
        ★   runtime/plugin/matchit.vim 0.63ms
        ★   runtime/plugin/matchparen.vim 0.22ms
        ★   runtime/plugin/netrwPlugin.vim 0.05ms
        ★   runtime/plugin/nvim.lua 0.13ms
        ★   runtime/plugin/rplugin.vim 0.21ms
        ★   runtime/plugin/shada.vim 0.11ms
        ★   runtime/plugin/spellfile.vim 0.07ms
      ➜  after 0.1ms
    ●  BufReadPre 107.9ms
      ➜   mason-null-ls.nvim 103.35ms
        ★   mason.nvim 76.56ms
          ‒   mason-lspconfig.nvim 0.31ms
          ‒   nvim-lspconfig 62.05ms
            ●   nvim-lspconfig/plugin/lspconfig.lua 4.41ms
            ●   cmp-nvim-lsp 0.87ms
              ➜   after/plugin/cmp_nvim_lsp.lua 0.77ms
            ●   neodev.nvim 38.12ms
              ➜   nvim-cmp 35.97ms
                ★   nvim-jdtls 0.53ms
                  ‒   nvim-jdtls/plugin/nvim_jdtls.vim 0.11ms
                ★   cmp-buffer 4.7ms
                  ‒   after/plugin/cmp_buffer.lua 4.32ms
                ★   cmp-path 0.95ms
                  ‒   after/plugin/cmp_path.lua 0.73ms
                ★   cmp-cmdline 1.02ms
                  ‒   after/plugin/cmp_cmdline.lua 0.85ms
                ★   cmp_luasnip 1.01ms
                  ‒   after/plugin/cmp_luasnip.lua 0.82ms
                ★   nvim-cmp/plugin/cmp.lua 0.9ms
                ★   LuaSnip 24.78ms
                  ‒   friendly-snippets 22.14ms
                  ‒   LuaSnip/plugin/luasnip.lua 1.7ms
                  ‒   LuaSnip/plugin/luasnip.vim 0.1ms
        ★   null-ls.nvim 3.67ms
      ➜   gitsigns.nvim 4.48ms
        ★   trouble.nvim 2.46ms
          ‒   trouble.nvim/plugin/trouble.vim 0.14ms
    ●  BufReadPost 27.06ms
      ➜   nvim-ts-rainbow2 20.99ms
        ★   nvim-ts-rainbow2/plugin/rainbow.vim 20.84ms
          ‒   nvim-treesitter 18.17ms
            ●   nvim-treesitter-textobjects 6.06ms
              ➜   nvim-treesitter-textobjects/plugin/nvim-treesitter-textobjects.vim 5.65ms
            ●   nvim-treesitter-endwise 0.86ms
              ➜   nvim-treesitter-endwise/plugin/nvim-treesitter-endwise.lua 0.72ms
            ●   nvim-ts-hint-textobject 0.27ms
              ➜   nvim-ts-hint-textobject/plugin/tsht.vim 0.11ms
            ●   nvim-ts-autotag 1.61ms
              ➜   nvim-ts-autotag/plugin/nvim-ts-autotag.vim 1.05ms
            ●   nvim-treesitter/plugin/nvim-treesitter.lua 0.92ms
      ➜   indent-blankline.nvim 2.98ms
        ★   indent-blankline.nvim/plugin/indent_blankline.vim 2.27ms
      ➜   todo-comments.nvim 1.22ms
        ★   todo-comments.nvim/plugin/todo.vim 0.1ms
      ➜   vim-illuminate 1.63ms
        ★   vim-illuminate/plugin/illuminate.vim 1.25ms
    ●   plenary.nvim 0.3ms
      ➜   plenary.nvim/plugin/plenary.vim 0.12ms
    ●  VimEnter 4.44ms
      ➜   alpha-nvim 4.28ms
        ★   nvim-web-devicons 0.25ms
          ‒   nvim-web-devicons/plugin/nvim-web-devicons.vim 0.12ms
      ➜  alpha_start 0.06ms
    ●   lsp-inlayhints.nvim 0.2ms
    ●   gitignore.nvim 58.74ms
      ➜   telescope.nvim 56.62ms
        ★   telescope-zoxide 0.59ms
        ★   telescope-heading.nvim 0.55ms
        ★   telescope-symbols.nvim 0.76ms
        ★   telescope-file-browser.nvim 0.52ms
        ★   telescope-media.nvim 0.58ms
        ★   telescope-ui-select.nvim 0.56ms
        ★   telescope-makefile 0.6ms
        ★   telescope.nvim/plugin/telescope.lua 0.53ms
        ★   toggleterm.nvim 3.73ms
        ★   noice.nvim 1.91ms
      ➜   gitignore.nvim/plugin/gitignore.vim 1.81ms
    ●  VeryLazy 90.45ms
      ➜   tabline.nvim 17.81ms
        ★   lualine.nvim 15.66ms
          ‒   lualine-so-fancy.nvim 0.73ms
      ➜   vim-repeat 0.18ms
      ➜   neoscroll.nvim 2.64ms
      ➜   vim-be-good 0.4ms
        ★   vim-be-good/plugin/vim-be-good.vim 0.18ms
      ➜   nvim-autopairs 3.25ms
      ➜   which-key.nvim 35.46ms
        ★   which-key.nvim/plugin/which-key.vim 0.07ms
      ➜   sudoku.nvim 3.92ms
      ➜   octo.nvim 16.33ms
      ➜   hacker.nvim 1.88ms
        ★   hacker.nvim/plugin/hacker.lua 1.55ms
      ➜   possession.nvim 3.71ms
        ★   possession.nvim/plugin/possession.lua 0.18ms
      ➜   blackjack.nvim 2.17ms
        ★   blackjack.nvim/plugin/mappings.lua 0.14ms
        ★   after/plugin/blackjack.lua 1.68ms
      ➜   mini.comment 2.45ms
    ●   nvim-notify 13ms
    ●   nvim-navic 1.76ms
```

## Sorted by loading time

```
  Startuptime: 156.37ms

    LazyStart 8.23ms
    LazyDone  129.36ms (+121.13ms)
    UIEnter   156.37ms (+27.01ms)

    ●  VeryLazy 123.78ms
      ➜   nvim-cmp 70.11ms
        ★   nvim-lspconfig 42.43ms
          ‒   mason.nvim 23.57ms
            ●   mason-lspconfig.nvim 0.52ms
          ‒   neodev.nvim 1.39ms
          ‒   nvim-lspconfig/plugin/lspconfig.lua 1.26ms
        ★   LuaSnip 15.97ms
          ‒   friendly-snippets 12.56ms
          ‒   LuaSnip/plugin/luasnip.lua 2.34ms
          ‒   LuaSnip/plugin/luasnip.vim 0.1ms
        ★   cmp-buffer 3.51ms
          ‒   after/plugin/cmp_buffer.lua 3.29ms
        ★   cmp_luasnip 1.99ms
          ‒   after/plugin/cmp_luasnip.lua 1.8ms
        ★   cmp-nvim-lsp 1.17ms
          ‒   after/plugin/cmp_nvim_lsp.lua 0.72ms
        ★   cmp-cmdline 0.97ms
          ‒   after/plugin/cmp_cmdline.lua 0.84ms
        ★   cmp-path 0.95ms
          ‒   after/plugin/cmp_path.lua 0.77ms
        ★   nvim-jdtls 0.55ms
          ‒   nvim-jdtls/plugin/nvim_jdtls.vim 0.1ms
        ★   nvim-cmp/plugin/cmp.lua 0.54ms
      ➜   which-key.nvim 27.66ms
        ★   which-key.nvim/plugin/which-key.vim 0.06ms
      ➜   possession.nvim 8.59ms
        ★   possession.nvim/plugin/possession.lua 0.14ms
      ➜   octo.nvim 6.61ms
      ➜   blackjack.nvim 2.46ms
        ★   after/plugin/blackjack.lua 1.68ms
        ★   blackjack.nvim/plugin/mappings.lua 0.16ms
      ➜   nvim-autopairs 1.92ms
      ➜   neoscroll.nvim 1.9ms
      ➜   sudoku.nvim 1.58ms
      ➜   hacker.nvim 1.09ms
        ★   hacker.nvim/plugin/hacker.lua 0.96ms
      ➜   mini.comment 0.84ms
      ➜   vim-be-good 0.67ms
        ★   vim-be-good/plugin/vim-be-good.vim 0.11ms
      ➜   vim-repeat 0.22ms
    ●  startup 113.14ms
      ➜  start 110.84ms
        ★  start   nightfox.nvim 41.79ms
          ‒   nightfox.nvim/plugin/nightfox.vim 0.07ms
        ★  start   catppuccin 29.49ms
        ★  start   onedarkpro.nvim 26.37ms
          ‒   onedarkpro.nvim/plugin/onedarkpro.vim 0.1ms
        ★  start   monokai-pro.nvim 5.34ms
          ‒   nui.nvim 0.09ms
        ★  start   vim-fugitive 1.59ms
          ‒   vim-fugitive/plugin/fugitive.vim 1.16ms
          ‒   vim-fugitive/ftdetect/fugitive.vim 0.05ms
        ★  start   everforest 1.24ms
        ★  start   nvim-tundra 1.1ms
          ‒   nvim-tundra/plugin/commands.lua 0.49ms
        ★  start   tokyonight.nvim 1.06ms
        ★  start   dracula.nvim 0.94ms
        ★  start   kanagawa.nvim 0.83ms
        ★  start   gv.vim 0.54ms
          ‒   gv.vim/plugin/gv.vim 0.22ms
        ★  start   SetColorSchemes.vim 0.33ms
          ‒   SetColorSchemes.vim/plugin/setcolorschemes.vim 0.17ms
      ➜  rtp plugins 1.78ms
        ★   runtime/plugin/matchit.vim 0.61ms
        ★   runtime/plugin/matchparen.vim 0.21ms
        ★   runtime/plugin/rplugin.vim 0.2ms
        ★   runtime/plugin/editorconfig.lua 0.12ms
        ★   runtime/plugin/shada.vim 0.1ms
        ★   runtime/plugin/man.lua 0.09ms
        ★   runtime/plugin/nvim.lua 0.09ms
        ★   runtime/plugin/spellfile.vim 0.07ms
        ★   runtime/plugin/netrwPlugin.vim 0.05ms
        ★   runtime/plugin/health.vim 0.04ms
      ➜  init 0.23ms
        ★   init   dressing.nvim 0.18ms
        ★   init   nvim-navic 0.01ms
        ★   init   rnvimr 0.01ms
        ★   init   nvim-notify 0ms
      ➜   runtime/filetype.lua 0.21ms
      ➜  after 0.05ms
    ●   gitignore.nvim 64.61ms
      ➜   telescope.nvim 62.86ms
        ★   nvim-treesitter 14.06ms
          ‒   nvim-treesitter-textobjects 5.52ms
            ●   nvim-treesitter-textobjects/plugin/nvim-treesitter-textobjects.vim 5.08ms
          ‒   nvim-ts-autotag 1.55ms
            ●   nvim-ts-autotag/plugin/nvim-ts-autotag.vim 0.97ms
          ‒   nvim-treesitter-endwise 1.03ms
            ●   nvim-treesitter-endwise/plugin/nvim-treesitter-endwise.lua 0.77ms
          ‒   nvim-treesitter/plugin/nvim-treesitter.lua 0.79ms
          ‒   nvim-ts-hint-textobject 0.25ms
            ●   nvim-ts-hint-textobject/plugin/tsht.vim 0.11ms
        ★   toggleterm.nvim 3.92ms
        ★   noice.nvim 1.5ms
        ★   telescope.nvim/plugin/telescope.lua 0.93ms
        ★   telescope-media.nvim 0.57ms
        ★   telescope-heading.nvim 0.53ms
        ★   telescope-zoxide 0.51ms
        ★   telescope-symbols.nvim 0.49ms
        ★   telescope-makefile 0.49ms
        ★   telescope-file-browser.nvim 0.48ms
        ★   telescope-ui-select.nvim 0.45ms
      ➜   gitignore.nvim/plugin/gitignore.vim 1.49ms
    ●  BufReadPre 32.48ms
      ➜   mason-null-ls.nvim 27.45ms
        ★   null-ls.nvim 8.37ms
      ➜   gitsigns.nvim 4.96ms
        ★   trouble.nvim 2.72ms
          ‒   trouble.nvim/plugin/trouble.vim 0.14ms
    ●  VimEnter 24.59ms
      ➜  alpha_start 19.29ms
        ★   lualine.nvim 12.21ms
          ‒   tabline.nvim 1.08ms
          ‒   lualine-so-fancy.nvim 0.28ms
      ➜   alpha-nvim 5.26ms
        ★   nvim-web-devicons 0.24ms
          ‒   nvim-web-devicons/plugin/nvim-web-devicons.vim 0.1ms
        ★   plenary.nvim 0.18ms
          ‒   plenary.nvim/plugin/plenary.vim 0.1ms
    ●   lazy.nvim 14.55ms
      ➜   spec 8.78ms
        ★   plugins.core 3.38ms
        ★   plugins.coding 0.46ms
        ★   plugins.telescope 0.44ms
        ★   plugins.editor 0.41ms
        ★   plugins.which-key 0.37ms
        ★   plugins.ui 0.29ms
        ★   plugins.tools 0.28ms
        ★   plugins.games 0.22ms
        ★   plugins.treesitter 0.2ms
        ★   plugins.theme 0.18ms
        ★   plugins.git 0.17ms
        ★   plugins.mason 0.13ms
        ★   plugins.project 0.11ms
        ★   plugins.settings 0.11ms
        ★   plugins.gitsigns 0.11ms
        ★   plugins.dap 0.11ms
        ★   plugins.window-picker 0.1ms
        ★   plugins.null-ls 0.1ms
        ★   plugins.go 0.1ms
        ★   plugins.asciiart 0.09ms
        ★   plugins.lsp 0.08ms
        ★   plugins.navigator 0.06ms
        ★   plugins.bookmarks 0.06ms
        ★   plugins.chatgpt 0.06ms
        ★   plugins.nvim-ide 0.05ms
      ➜   handlers 3.93ms
        ★   go.nvim/ftdetect/filetype.vim 0.16ms
      ➜   module 1.01ms
      ➜   state 0.44ms
      ➜   config 0.3ms
      ➜   install 0.09ms
    ●  BufReadPost 9.96ms
      ➜   indent-blankline.nvim 3.46ms
        ★   indent-blankline.nvim/plugin/indent_blankline.vim 2.15ms
      ➜   todo-comments.nvim 2.35ms
        ★   todo-comments.nvim/plugin/todo.vim 0.15ms
      ➜   vim-illuminate 2.25ms
        ★   vim-illuminate/plugin/illuminate.vim 1.77ms
      ➜   nvim-ts-rainbow2 1.71ms
        ★   nvim-ts-rainbow2/plugin/rainbow.vim 1.55ms
    ●   nvim-notify 5.63ms
    ●  BufAdd 4.28ms
      ➜   vim-visual-multi 4.22ms
        ★   vim-visual-multi/plugin/visual-multi.vim 3.91ms
    ●   nvim-navic 2.53ms
    ●   lsp-inlayhints.nvim 0.44ms
```
