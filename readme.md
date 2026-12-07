# Zeronvim

A personal Neovim configuration built on Neovim 0.12's native features: `vim.lsp.enable` for language servers,
built-in diagnostics and treesitter, with plugins only where Neovim has no answer of its own. Plugins are managed by
[lazy.nvim](https://lazy.folke.io/), and most of them load on first use, so startup stays fast.

What is in it, by area: [docs/features.md](docs/features.md). Open work: [TODO.md](TODO.md).

## Highlights

- **Language servers without glue code.** One file per server in `after/lsp/`. The filename decides what Mason
  installs and what `vim.lsp.enable` starts.
- **Completion** with blink.cmp: LSP, snippets, paths, buffer words, and optional AI sources.
- **Local AI completion** through Minuet and Ollama (fill-in-the-middle on your own GPU, nothing leaves the machine).
  Copilot and CodeCompanion chat are there too. All AI starts disabled.
- **Format and lint** with conform.nvim and nvim-lint, using the same tool versions as the git hooks.
- **Debugging and tests** with nvim-dap (Go, TypeScript, Python, Lua) and neotest.
- **Notes and prose:** obsidian.nvim, render-markdown, vale-ls and spellcheck in English and German.
- **Discoverable keys:** every mapping has a description, grouped by `<leader>` namespace and shown by which-key.

## Requirements

| Tool | Needed for |
|---|---|
| Neovim 0.12+ | Everything (`vim.lsp.enable(name, false)`, `vim.diagnostic.jump`) |
| `git` | lazy.nvim bootstrap and plugin installs |
| `tree-sitter` CLI, a C compiler | Building treesitter parsers |
| `rg` | Telescope file search and live grep |
| `make` | telescope-fzf-native |
| `node` 20+ | Copilot, mcphub, several Mason servers |
| Ollama | Minuet local completion (optional, see [ai.md](docs/ai.md)) |
| A Nerd Font | Icons in the statusline, tree and completion menu |

## Install

```sh
git clone git@github.com:zettlrobert/zeronvim.git ~/.config/nvim
nvim
```

The first start clones lazy.nvim, installs the plugins, and Mason installs the language servers in the background.
Run `:checkhealth` afterwards.

To try it next to an existing config, clone it under another name and select it with `NVIM_APPNAME`:

```sh
git clone git@github.com:zettlrobert/zeronvim.git ~/.config/zeronvim
NVIM_APPNAME=zeronvim nvim
```

On my own machines the repository lives in `~/repositories/forgejo/zettlrobert/zeronvim`, and `~/.config/nvim` is a
symlink to it. Forgejo is the main remote and mirrors every push to GitHub:

```sh
ln -s ../repositories/forgejo/zettlrobert/zeronvim ~/.config/nvim
```

## First steps

| Do | To |
|---|---|
| Press `<Space>` and wait | See every `<leader>` group (which-key) |
| `<leader>fk` | Search keymaps by description |
| `<leader>ff`, `<leader>fl` | Find files, live grep |
| `<leader>e`, `-` | File tree, or oil for the current directory |
| `<leader>am` | Turn on local AI completion |
| `:Lazy`, `:Mason` | Manage plugins and installed tools |

## Layout

```text
init.lua                  bootstrap lazy.nvim, load config.*
lua/config/
  options.lua keymaps.lua autocmds.lua filetypes.lua
  plugins/                one lazy.nvim spec per plugin (colorschemes/, telescope/)
  lsp/                    LspAttach, diagnostics, Mason tool list
  dap/                    debug adapters per language
  utils/                  toggles, statusline parts, helpers
  assets/icons.lua        every glyph the config uses
after/lsp/                one file per language server
after/ftplugin/           per-filetype options
docs/                     the documentation below
```

## Docs

| Doc | Covers |
|---|---|
| [features.md](docs/features.md) | Everything the config does, by area, with the key to reach it |
| [keymaps.md](docs/keymaps.md) | Every keymap, by `<leader>` namespace |
| [lsp.md](docs/lsp.md) | `after/lsp/` server configs, Mason install, server toggles |
| [completion.md](docs/completion.md) | blink.cmp sources |
| [formatting.md](docs/formatting.md) | conform.nvim, format on save, `<leader>lf` |
| [linting.md](docs/linting.md) | LSP linters, nvim-lint, git hook parity |
| [vale.md](docs/vale.md) | On-demand prose linting with vale-ls |
| [ai.md](docs/ai.md) | Copilot, Minuet, CodeCompanion |
| [debugging.md](docs/debugging.md) | nvim-dap, adapters, neotest |
| [nvim-lists.md](docs/nvim-lists.md) | Quickfix and location lists |

## Extending

| To add | Do |
|---|---|
| A plugin | New file in `lua/config/plugins/`, with a link to the plugin's docs at the top. Prefer `opts`, and lazy-load on `cmd`, `keys`, `ft` or an event |
| A language server | New `after/lsp/<server>.lua` with a link to the server's docs. Override only what differs from nvim-lspconfig ([lsp.md](docs/lsp.md)) |
| A formatter or linter | `lua/config/plugins/conform.lua` or `nvim-lint.lua`, and the Mason tool list ([formatting.md](docs/formatting.md)) |
| A keymap | `lua/config/keymaps.lua` with a `desc`, then the table in [keymaps.md](docs/keymaps.md) |

After a change, check that Neovim still starts cleanly:

```sh
nvim --headless -c "lua print('ok')" -c "qa!"
```

## Learning Neovim

A good place to start: [The Only Video You Need to Get Started with Neovim](https://www.youtube.com/watch?v=m8C0Cq9Uv9o&t=1275s).
