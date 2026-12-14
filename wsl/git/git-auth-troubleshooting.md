# Git Authentication Troubleshooting (WSL)

<-- [Back to Git Authentication](git-auth.md)

## `gh: not found` from `gh auth git-credential` on `git push`

### Symptom

`git push` (or `pull`/`fetch`) over HTTPS prints this and then prompts for a username:

```text
/home/dhartjes/.local/share/mise/installs/gh/2.99.0/gh_2.99.0_linux_amd64/bin/gh auth git-credential get: 1: /home/dhartjes/.local/share/mise/installs/gh/2.99.0/gh_2.99.0_linux_amd64/bin/gh: not found
Username for 'https://github.com':
```

### Cause

`gh auth setup-git` saves the absolute path of the gh executable that ran it. With mise that path includes the version folder. After `mise upgrade` (or `mise prune`) removes that version, git can't find the helper and falls back to asking for a username. It happens in every repo, not only the one you're in.

### Diagnose

```bash
git config --global --get-regexp '^credential\.'
ls ~/.local/share/mise/installs/gh/
```

If the helper path names a version folder that `ls` doesn't show, this is the problem.

### Fix

Point both helper entries at the mise shim, which doesn't change between versions:

```bash
git config --global --edit 
```

Each section should have two lines: an empty `helper =` (keep it, it clears inherited helpers) and `helper = !/home/dhartjes/.local/share/mise/shims/gh auth git-credential`. Both `https://github.com` and `https://gist.github.com` use the same helper command.

Avoid re-running `gh auth setup-git` as a fix: it writes the new versioned path, which breaks again at the next upgrade.

<-- Top: [Back to README](../../README.md)
