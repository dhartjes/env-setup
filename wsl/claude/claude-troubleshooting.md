# Claude Code Troubleshooting (WSL)

<-- [Back to Claude Code Setup](claude-install.md)

## `Error: claude native binary not installed` inside a repo

### Symptom

`claude` works from most folders but fails inside a repo that has its own `mise.toml` (for example the Configured Commerce client repo):

```text
Error: claude native binary not installed.

Either postinstall did not run (--ignore-scripts, some pnpm configs)
or the platform-native optional dependency was not downloaded
(--omit=optional).

Run the postinstall manually (adjust path for local vs global install):
  node node_modules/@anthropic-ai/claude-code/install.cjs

Or reinstall without --ignore-scripts / --omit=optional.
```

### Cause

There is more than one npm-installed `claude`, and the repo's Node pin changes which one runs:

- `npm install -g @anthropic-ai/claude-code` puts `claude` in the global `bin` of whichever Node version was active, for example `~/.local/share/mise/installs/node/26.15.0/bin`. It exists only while that Node version is active.
- `mise use --global npm:@anthropic-ai/claude-code` installs a second copy under `~/.local/share/mise/installs/npm-anthropic-ai-claude-code/`. If its postinstall step doesn't run, `bin/claude.exe` is left as a roughly 500-byte placeholder that prints the error above.

Inside a repo whose `mise.toml` pins another Node version (Configured Commerce pins `node = "22.23.4"`), mise swaps the working Node's `bin` off `PATH` and the broken mise copy is used.

### Diagnose

Run this from inside the repo, then again from `~`:

```bash
type -a claude
ls -la ~/.local/share/mise/installs/npm-anthropic-ai-claude-code/latest/node_modules/@anthropic-ai/claude-code/bin/ 2>/dev/null
```

The first path listed is the one that runs. A `claude.exe` of a few hundred bytes is the placeholder.

### Fix

Switch to the native installer, which doesn't depend on Node, then remove the npm copies. Run this from `~` so a working `claude` is on `PATH` for `claude install`:

```bash
cd ~
claude install
mise unuse --global npm:@anthropic-ai/claude-code
npm uninstall -g @anthropic-ai/claude-code
hash -r
type -a claude
```

If no working `claude` is available, use `curl -fsSL https://claude.ai/install.sh | bash` in place of `claude install`.

`type -a claude` should list only `~/.local/bin/claude`, from `~` and from inside the repo. If another Node version still has its own global copy, run `npm uninstall -g @anthropic-ai/claude-code` with that version active too (`mise exec node@22.23.4 -- npm uninstall -g @anthropic-ai/claude-code`).

> [!NOTE]
> Running `node node_modules/@anthropic-ai/claude-code/install.cjs` inside the mise install folder repairs the placeholder, but only until the next `mise upgrade` reinstalls the package. The native installer is the permanent fix.

<-- Top: [Back to README](../../README.md)
