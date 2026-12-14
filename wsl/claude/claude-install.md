# Setting Up Claude Code in VS Code with WSL

<-- [Back to README](../../README.md)

## Prerequisites

- A Claude Pro or Max subscription (or Anthropic API credits)
- VS Code installed on Windows (covered in [VS Code Install](../../windows/vscode/vscode-install.md))
- VS Code's WSL extension (covered in [VS Code Extensions](../../windows/vscode/vscode-extensions.md))
- WSL2 set up with a Linux distro (e.g. Ubuntu) (covered in [WSL Setup](../../windows/wsl/wsl-setup.md))
- `~/.local/bin` on your `PATH` (Ubuntu's default `~/.profile` adds it when the folder exists)

> [!IMPORTANT]
> Use the native installer, not `mise use --global npm:@anthropic-ai/claude-code` or `npm install -g`. An npm-installed `claude` belongs to one Node version. When a repo's `mise.toml` pins a different Node version (Configured Commerce pins Node 22), that copy disappears from `PATH` or resolves to a broken one. The native binary doesn't depend on Node, so repo pins can't affect it. See [Claude Code Troubleshooting](claude-troubleshooting.md).

## Steps

1. Install Claude Code CLI inside WSL with the native installer. It installs to `~/.local/share/claude` with a `~/.local/bin/claude` link, and updates itself:

    ```bash
    curl -fsSL https://claude.ai/install.sh | bash
    ```

1. Verify that there is exactly one `claude` on your `PATH`, both from your home folder and from inside a repo that pins Node:

    ```bash
    hash -r
    type -a claude
    claude --version
    ```

1. Authenticate. Run `claude` in your WSL terminal and follow the browser or URL prompt to complete authentication.
1. Connect VS Code to WSL by either:
    - Navigating to your project folder in WSL terminal and typing `code .` or,
    - Opening the command pallete in VS Code with `Ctrl+Shift+P` and typing "WSL: Open Folder in WSL"
1. Launch the integrated terminal with ``Ctrl+` `` and type `claude`
1. Verify whether Claude Code for VS Code was automatically installed once claude was launched in the terminal.

## Configuration

1. In the Side bar next to "Chat", click the ... and select Claude Code. This uses your secondary sidebar rather than a code window for your chat session.
1. Open keyboard shortcuts with `Ctrl+K`, `Ctrl+S` and search for `Ctrl+Esc`. This shows all the shortcuts related to claude code. However, `Ctrl+Esc` is used in Windows to open the start menu. Change these shortcuts in VS Code by replacing `Ctrl` with `Win` in each desired shortcut.

## Troubleshooting

See [Claude Code Troubleshooting](claude-troubleshooting.md).

## Source

- [Claude Code setup](https://docs.claude.com/en/docs/claude-code/setup)

<-- Prev: [mise / Node.js](../mise/mise-install.md)
--> Next: [VS Code Install](../../windows/vscode/vscode-install.md)
