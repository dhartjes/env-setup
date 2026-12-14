# Changelog: wsl/

Running history of documentation changes under `wsl/`, aggregated into this one file rather than mirrored per-source-file.

## 2026-09-10 — mise docs given the same treatment as `windows/`

Noticed `wsl/migrate-to-mise.md` and `wsl/mise-install.md` needed identical treatment to the Windows split, and that having one migration-steps file per platform under `migrations/` was overkill.

- `wsl/volta-install.md` **deleted** — confirmed orphaned, nothing linked to it once WSL moved onto mise.
- `wsl/mise-install.md` **deleted**, split the same way as Windows: `wsl/mise/mise-install.md` (mise itself) + `wsl/mise/mise-tools.md` (Node/Python/Neovim/gh/uv/tree-sitter/AI-assistant installs).
- While rewiring this chain, fixed a pre-existing inconsistency: `wsl/git/git-clone-repos.md` and `wsl/tree-sitter-install.md` pointed straight at each other in their Prev/Next footers, skipping over mise entirely even though the root README's numbered sequence placed mise between them. Chain is now `git-clone-repos.md` → `mise/mise-install.md` → `mise/mise-tools.md` → `tree-sitter-install.md`.
- `wsl/migrate-to-mise.md`'s old-version-manager removal steps were folded into `migrations/migrate-to-mise.md` alongside the equivalent Windows steps, so `migrations/` holds a single file covering both platforms instead of one per platform.

Root `README.md` and `CLAUDE.md` were updated for the `wsl/mise-install.md` → `wsl/mise/mise-install.md` path change.

## 2026-10-14 — `pandoc-install.md` added (Pandoc + Tectonic via mise)

New `wsl/pandoc-install.md`. When VS Code is connected through Remote - WSL, the vscode-pandoc extension runs inside WSL (the extension doesn't declare an `extensionKind`), so the Windows Pandoc/MiKTeX install isn't used there. Pandoc comes from mise's registry. Tectonic comes through mise's `github:` backend because the registry doesn't list it. It was picked over TeX Live from `apt` because it's a single binary that fetches LaTeX packages on demand, much like MiKTeX's auto-install. The doc points the extension at Tectonic through a WSL remote setting (`pandoc.pdfOptString`) so Windows-side rendering stays on `pdflatex`. Tested 2026-10-14 with pandoc 3.12.1 and tectonic 0.17.0. In the sequence, it sits between `windows/pandoc-install.md` and `windows/vscode/vscode-extensions.md`.

## 2026-11-16 — Deprecated wslview, pass, gnome-keyring, and GPG_TTY in Git auth and Claude Code setup

- `wsl/git/git-auth.md`: Removed `wslu`/`wslview`, `pass`, `gnome-keyring`, and `GPG_TTY` dependencies from Option B (GCM). Modern setups configure GCM directly via `git-credential-manager configure`. Updated GitHub CLI OAuth description to mention browser or URL device-code prompts instead of `wslview`.
- `wsl/claude-install.md`: Removed `wslview` as a prerequisite; Claude Code displays URL and browser prompts natively. Fixed broken link pointing to `mise/mise-install.md`.

## 2026-12-14 — Claude Code moved to the native installer; gh credential helper pointed at the mise shim

Two failures in the Configured Commerce client repo on WSL traced back to these docs:

- `wsl/claude-install.md` **moved** to `wsl/claude/claude-install.md` (now has a troubleshooting companion, so it gets its own folder per the placement rule). The install step changed from `mise use --global npm:@anthropic-ai/claude-code` to the native installer. The mise npm copy had a ~500-byte placeholder `claude.exe` because its postinstall never ran. It was hidden outside the repo by a separate `npm install -g` copy under global Node 26, and exposed inside the repo, whose `mise.toml` pins Node 22.23.4. The native binary doesn't depend on Node. The "Node.js 18+" prerequisite was dropped. The earlier workaround of re-running `install.cjs` was rejected because the next `mise upgrade` undoes it.
- New `wsl/claude/claude-troubleshooting.md` documents the `claude native binary not installed` error, how to diagnose it, and the migration commands.
- `wsl/mise/mise-tools.md`: the Claude Code option now points to the native installer, and the gh section points to the credential helper fix.
- `wsl/git/git-auth.md`: added a step after `gh auth setup-git` that repoints both helper entries (`github.com`, `gist.github.com`) at `~/.local/share/mise/shims/gh`. `gh auth setup-git` writes the versioned install path, which `mise upgrade` removed (2.99.0 → 2.106.1), so `git push` failed with `gh: not found` and asked for a username.
- New `wsl/git/git-auth-troubleshooting.md` documents that error and the fix, including why the `git config --replace-all` value pattern is needed to keep the empty `helper =` line.
