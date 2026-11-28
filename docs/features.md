# Features

## TLDR

Everything this config does, by area, with the key or command that reaches it and the file that sets it up. Keys
are listed once here; the full reference is [keymaps.md](keymaps.md). `<leader>` is Space.

## Finding things

| Feature | How | Set up in |
|---|---|---|
| Fuzzy file, buffer, help and keymap search | `<leader>ff` `<leader>fb` `<leader>fh` `<leader>fk` | `plugins/telescope/init.lua` |
| Live grep, or grep limited to a glob | `<leader>fl`, `<leader>fg` (pattern, two spaces, glob) | `plugins/telescope/multigrep.lua` |
| Send picker results to the quickfix list | `<C-q>` replace, `<C-a>` append | `plugins/telescope/init.lua` |
| Jump anywhere on screen | `s` labels, `S` treesitter node | `plugins/flash.lua` |
| File tree | `<leader>e`, `<leader>ef` reveals the current file | `plugins/nvim-tree.lua` |
| Edit a directory like a buffer | `-` parent directory, `<leader>-` float | `plugins/oil.lua` |
| LSP symbol tree, breadcrumbs | `<leader>ss`; winbar shows the path to the cursor | `plugins/navbuddy.lua`, `navic.lua`, `lualine.lua` |
| Undo history as a tree | `<leader>u` | `plugins/undotree.lua` |

## Code intelligence

| Feature | How | Set up in |
|---|---|---|
| Language servers (about 30) | Start on matching filetypes; one file each | `after/lsp/`, [lsp.md](lsp.md) |
| Install servers and tools | Automatic through Mason, from the `after/lsp/` filenames | `plugins/mason.lua`, `lsp/tools.lua` |
| Turn a server off or on | `<leader>tl` picker | `utils/lsp_toggle.lua` |
| Code actions by category | `<leader>la`, `<C-.>`; `<leader>lc` direct | `utils/lsp_actions.lua` |
| Rename, also renaming the file on disk | `<leader>lr` | snacks.rename |
| Diagnostics | `<leader>d` float, `]d` `[d`, `<leader>xx` trouble panel | `lsp/init.lua`, `plugins/trouble.lua` |
| Highlight other uses of the word under the cursor | Automatic | snacks.words |
| Lua for Neovim itself | `vim.*` types in lua_ls | `plugins/lazydev.lua` |

## Completion

| Feature | How | Set up in |
|---|---|---|
| Menu with LSP, path, snippet and buffer items | Automatic while typing, `<C-Space>` to open | `plugins/completion.lua`, [completion.md](completion.md) |
| Snippets | friendly-snippets through blink | `plugins/completion.lua` |
| Local AI completion (Ollama) | `<leader>am` on, `<A-y>` ask once | `plugins/minuet-ai.lua`, [ai.md](ai.md) |
| Copilot | `<leader>ap` | `plugins/copilot.lua` |

## Formatting and linting

| Feature | How | Set up in |
|---|---|---|
| Format on save | Automatic; skipped for `*.presentation.md` | `plugins/conform.lua`, [formatting.md](formatting.md) |
| Format now | `<leader>lf` | `plugins/conform.lua` |
| External linters | On save and read | `plugins/nvim-lint.lua`, [linting.md](linting.md) |
| Same linter versions as the git hooks | `:LintVersions` table; warns when Mason is newer | `utils/lint_versions.lua` |
| markdownlint on demand | `<leader>tm` | `utils/toggle_linter.lua` |
| Prose linting | `<leader>tv` vale-ls | [vale.md](vale.md) |
| Spellcheck, English and German | `<leader>ts`, `:Spellcheck` | `spellcheck.lua` |

## Git

| Feature | How | Set up in |
|---|---|---|
| Changed lines in the sign column | Automatic | `plugins/gitsigns.lua` |
| Line blame, word diff, diff against the index | `<leader>gb` `<leader>gw` `<leader>gh` | `plugins/gitsigns.lua` |
| Full blame view | `:BlameToggle` | `plugins/blame.lua` |
| Review a change set | `<leader>gD` open, `<leader>gC` close | `plugins/diffview.lua` |

## Debugging and tests

| Feature | How | Set up in |
|---|---|---|
| Debugger for Go, TypeScript, Python, Lua | `<leader>b*` (breakpoints, stepping, REPL) | `plugins/nvim-dap.lua`, `dap/`, [debugging.md](debugging.md) |
| Debug UI | `<leader>tdv` single pane, `<leader>tdu` multi pane | `plugins/nvim-dap-view.lua`, `nvim-dap-ui.lua` |
| Variable values inline | Automatic during a session | `plugins/nvim-dap-virtual-text.lua` |
| Debug this Neovim's own Lua | one-small-step-for-vimkind | [debugging.md](debugging.md) |
| Run and debug tests | `<leader>Tt` nearest, `<leader>Tf` file, `<leader>Td` debug | `plugins/neotest.lua` |

## AI

All AI starts disabled; the statusline shows what is on. Details: [ai.md](ai.md).

| Feature | How | Set up in |
|---|---|---|
| Chat and inline edits with a local model | `<leader>ac` chat, `<leader>aa` actions | `plugins/codecompanion.lua` |
| MCP tools inside the chat | `:MCPHub` | `plugins/mcphub.lua` |
| Turn every AI provider on or off | `<leader>aA` | `utils/ai_toggle.lua` |

## Writing and notes

| Feature | How | Set up in |
|---|---|---|
| Rendered markdown in the buffer | Automatic, `<leader>mr` toggles | `plugins/render-markdown.lua` |
| Obsidian vault links, notes and search | `:Obsidian` commands in markdown | `plugins/obsidian.lua` |
| Paste an image from the clipboard into markdown | `<leader>p` | `plugins/img-clip.lua` |
| Distraction-free writing | `<leader>tz` | `plugins/zen.lua` |
| Screen-line `j`/`k` in wrapped markdown | Automatic | `after/ftplugin/markdown.lua` |

## Workflow

| Feature | How | Set up in |
|---|---|---|
| Start screen | Bare `nvim` | snacks.dashboard |
| Sessions per directory | `<leader>Ps` restore, `<leader>Pl` last | `plugins/persistence.lua` |
| Persistent scratch buffer per directory | `<leader>.`, `<leader>S` pick | snacks.scratch |
| HTTP requests from `.http` files | `<leader>Rs` send, `<leader>Ra` all | `plugins/kulala.lua` |
| Quickfix list helpers | `<leader>q*`, see [nvim-lists.md](nvim-lists.md) | `keymaps.lua` |
| TODO comments, listed and jumpable | `<leader>xt`, `]t` `[t` | `plugins/todo-comments.lua` |
| Color picker and inline color preview | `<leader>tc` | `plugins/colorpicker.lua` |
| Copy the buffer path | `<leader>cr` relative, `<leader>ca` absolute | `utils/copy_path.lua` |
| Run Lua from the buffer | `<leader>x` line or selection, `<leader><leader>x` file | `utils/source.lua` |

## Interface

| Feature | How | Set up in |
|---|---|---|
| Keymap hints | Pause after any prefix; `<leader>?` buffer-local only | `plugins/which-key.lua` |
| Statusline with LSP clients and AI state | Always on | `plugins/lualine.lua` |
| Notifications and their history | `<leader>nh` | snacks.notifier |
| LSP progress | Bottom right | `plugins/fidget.lua` |
| Indent guides, smooth scroll, status column | Automatic | snacks |
| Large files open without slow features | Automatic | snacks.bigfile |
| Colorscheme | catppuccin-mocha; kanagawa, rose-pine, tokyonight on demand | `plugins/colorschemes/` |
| Terminal window title | Shows the project folder | `window-title.lua` |
| Yank highlight | Automatic | `autocmds.lua` |

Paths without a folder are relative to `lua/config/`. "snacks" rows are set up in `plugins/snacks.lua`.

## Related

- [keymaps.md](keymaps.md) - every key, by namespace
- [lsp.md](lsp.md) - how servers are configured and installed
- [ai.md](ai.md) - the three AI tools and how to set up their backends
