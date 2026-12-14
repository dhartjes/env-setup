# Git Authentication

<-- [Back to README](../../README.md)

Git authentication differs between personal home computers and corporate work machines. Choose the path below that matches your target environment.

- **[Option A: GitHub CLI (gh) via HTTPS](#option-a-github-cli-gh-via-https-recommended-for-home--github-work)** — **RECOMMENDED** for personal home workstations and work GitHub repositories. (Zero-dependency, lightweight).
- **[Option B: Git Credential Manager (GCM)](#option-b-git-credential-manager-gcm-optional---work--azure-devops-only)** — **OPTIONAL (Work Setup Only)** required for corporate environments using Azure DevOps and Microsoft Entra ID (MSAL).

---

## Option A: GitHub CLI (gh) via HTTPS (RECOMMENDED for Home & GitHub Work)

This is the standard authentication method for personal development and general GitHub-hosted work repositories. It replaces SSH keys entirely, requires no external databases or runtime environments (like .NET or local credential-store daemons), and is managed natively by `mise`.

### 1. Install GitHub CLI via `mise`

Since `mise` is already installed, add `gh` to your global tools:

```bash
mise use --global gh@latest
```

### 2. Authenticate with GitHub

Run the login wizard and follow the prompts:

```bash
gh auth login
```

Choose these options during setup:

1. **What account do you want to log into?** `GitHub.com`
2. **What is your preferred protocol for Git operations?** `HTTPS`
3. **How would you like to authenticate GitHub CLI?** `Login with a web browser` (this will provide a one-time code and launch your default browser or display a URL to open in Windows).

### 3. Register `gh` as your Git Credential Helper

Configure Git to use the GitHub CLI as your credential manager for all HTTPS operations. You will never be prompted for your username or password again:

```bash
gh auth setup-git
```

`gh auth setup-git` writes the full versioned path of the current gh executable, for example `.../installs/gh/2.99.0/.../bin/gh`, into `~/.config/git/config`. The next `mise upgrade` removes that version and breaks `git push`. Point both helper entries at the mise shim instead, which always runs the current gh:

```bash
for h in https://github.com https://gist.github.com; do
    git config --global --replace-all "credential.$h.helper" "!$HOME/.local/share/mise/shims/gh auth git-credential" '^!.*gh auth git-credential$'
done
git config --global --get-regexp '^credential\.'
```

The last argument limits the replacement to the `!...gh auth git-credential` line, so each section keeps the empty `helper =` line that `gh auth setup-git` adds before it. That empty line clears any helper inherited from the system config, so gh is the only helper used for GitHub.

Test with:

```bash
git ls-remote https://github.com/dhartjes/env-setup.git
```

If `git push` reports `gh: not found` or asks for a username, see [Git Authentication Troubleshooting](git-auth-troubleshooting.md).

---

## Option B: Git Credential Manager (GCM) (OPTIONAL - Work & Azure DevOps Only)

> [!IMPORTANT]
> **OPTIONAL (Work Setup Only)**: This complex configuration is only required on your work machine to access corporate Azure DevOps repositories secured by Microsoft Entra ID (MSAL) single-sign-on. It is entirely unnecessary for your personal home workstation.
>
> _Note for Work Setup:_ For any work-related repositories hosted on **GitHub**, you are welcome to use the lightweight **Option A (GitHub CLI)** instead to simplify your workspace, though GCM remains the required default for Azure DevOps.

### Requirements

- **Dotnet SDK 8.0**: To test: `dotnet --list-sdks` To install: `sudo apt update && sudo apt upgrade && sudo apt install dotnet-sdk-8.0`
- **WSL2 with systemd enabled**: To verify: `cat /etc/wsl.conf` should contain `systemd=true` under `[boot]`. If not, add it and restart WSL2 with `wsl --shutdown` from PowerShell.

### Steps

1. Install GCM via dotnet tool or direct package download:
    - **Method 1 (Preferred)**:
        ```bash
        dotnet tool install -g git-credential-manager
        ```
    - **Method 2 (Fallback .deb package)**:
        ```bash
        # Download official release
        wget https://github.com/GitCredentialManager/git-credential-manager/releases/download/v2.0.935/gcm-linux_amd64.2.0.935.deb

        # Unpack and fix dependencies
        sudo apt update && sudo apt upgrade
        sudo apt --fix-broken install
        ```

2. Add the .NET tools directory to your path in `~/.bashrc`:

    ```bash
    cat << \EOF >> ~/.bashrc
    # Add .NET Core SDK tools
    export PATH="$PATH:$HOME/.dotnet/tools"
    EOF
    source ~/.bashrc
    ```

3. Bind GCM to Git:

    ```bash
    git-credential-manager configure
    ```

    > [!NOTE]
    > Earlier versions of this guide configured GCM with a local GnuPG/pass password store (`credentialstore = gpg`), which required `pass`, `gnome-keyring`, `GPG_TTY`, and `wslu` (`wslview`). These dependencies are unmaintained or unnecessary for modern workflows; `git-credential-manager configure` registers GCM directly.

### Sources

- [GCM Linux Configuration](https://github.com/git-ecosystem/git-credential-manager)
- [Microsoft Entra ID WSL Single-Sign-On](https://learn.microsoft.com/en-us/azure/devops/repos/git/set-up-credential-managers?view=azure-devops)

<-- Prev: [Git Configuration](git-config.md)
--> Next: [Git Clone Repos](git-clone-repos.md)
