# TODO

Open work for this config. Detailed plans live in the gitignored `.plan/` directory.

## Planned

- [ ] **review.nvim**: collect PR review comments inline next to diffview and post them with `gh` (later Forgejo).
  `<leader>r` is reserved for it. Plan: `.plan/feature-review-nvim/PLAN.md`.
- [ ] **Nix package**: one flake that installs Neovim and every external tool this config needs, on every host. The
  config stays in this repo. Plan: `.plan/feature-nix-neovim-package/PLAN.md`.
- [ ] **Mac mini completion backend**: `llama-server` on the Mac mini as a second Minuet endpoint, with a toggle.
  Waits until the Mac is set up. Notes: vault `local-fim-runtime-midgard`.

## To decide

- [ ] **Navbuddy**: unmaintained since 2025-05; the fork (`hasansujon786/nvim-navbuddy`) is barely active. Options:
  keep it, replace winbar breadcrumbs and navbuddy with dropbar.nvim, or drop it for `gO` and the telescope symbol
  picker.
- [ ] **Diffview**: no commit since 2024-06. The maintained fork `dlyongemallo/diffview-plus.nvim` is a drop-in;
  codediff.nvim is the VSCode-style alternative. Decide before review.nvim builds on it.
- [ ] **Comment.nvim**: unmaintained since 2024-06. The native `gc` covers line comments, but not block comments
  (`gb`, `gbc`) or `gco` `gcO` `gcA`.
- [ ] **Unused helpers** in `lua/config/utils/`: `get_user`, `global_variable`, `protected_plugin_call`,
  `get_current_working_directory`, `get_project_name`. Only the barrel references them.

## Repository

- [ ] Make Forgejo the only push target and let it push-mirror to GitHub, like `githooks`.
- [ ] Decide where the working copy lives (`~/.config/nvim` or `~/repositories/forgejo/zettlrobert/zeronvim`).
