# VS Code debugging setup: InsiteCommerce.Web + Spire, no admin rights

Goal: set breakpoints in C# pipe code (e.g. `150_RunOrderSimulate.cs` under `GetCartPricingPipes`) and debug it from VS Code, ideally together with the Spire storefront, on a machine with no local admin rights.

## C# debugging: why "Attach to Process" didn't work

VS Code's C# extension only exposes a command-palette shortcut for coreclr (.NET 5+) processes. `InsiteCommerce.Web` targets `net48`, hosted in IIS's `w3wp.exe`. Attaching to it needs a manual `launch.json` entry with `"type": "clr"`.

Even with that, attaching failed with "Access is denied." Root cause: `w3wp.exe` runs under the app pool's identity (`IIS APPPOOL\<name>`), not the logged-in user. Attaching a debugger to a process you don't own requires either running VS Code elevated, or holding `SeDebugPrivilege` ("Debug programs" in `secpol.msc`) — both need an admin to grant, which wasn't available here.

Also discovered: recycling the app pool itself needs either full IIS access (`appcmd list site` failed with "insufficient permissions" even for read-only queries) or admin rights. A same-process-PID workaround (forcing an ASP.NET AppDomain restart, not a full IIS recycle) works with zero admin: touching `web.config`'s `LastWriteTime` triggers ASP.NET's file-change-notification watcher, which restarts the AppDomain *inside the same worker process* — the debugger's attached PID stays valid. `mise run recycle-app-pool` (alias `rap`) does this. (Superseded in practice once IIS Express was wired up — see below — but the mechanism is a broadly useful trick for locked-down environments.)

## Switching to IIS Express

IIS Express runs as the current user, so debugger attach/launch never hits the ownership problem at all — this is also literally the hosting mode Visual Studio defaults to for this project type.

Built `.vscode/iisexpress/applicationhost.config` by cloning IIS Express's own auto-generated template (`iisexpress /path:... /port:8080` once, ephemeral config written to `%TEMP%\iisexpress\`) rather than hand-authoring one — a from-scratch config is missing a large amount of required boilerplate (module registrations, ASP.NET ISAPI/handler mappings) that classic ASP.NET needs to run at all.

Site name `InsiteCommerceWeb`, app pool `Clr4IntegratedAppPool` (v4.0, Integrated pipeline), physical path = `src/InsiteCommerce.Web`.

### The hostname binding problem

The storefront needs `wausau.local.com` specifically — Insite's website/domain resolution keys off the Host header, confirmed empirically: hitting the app via plain `localhost` resolved to a generic Identity landing page instead of the admin console.

- Binding `wausau.local.com:80` failed with `ERROR_ALREADY_EXISTS` (0x800700b7) — the real IIS site already holds that exact URL reservation. Moving to port 8080 avoided the conflict (a site can have both `:8080:localhost` and `:8080:wausau.local.com` bindings simultaneously, no conflict).
- Binding `wausau.local.com:8080` (still not `localhost`) then failed with a genuine "Access is denied" (0x80070005). Confirmed via `netsh http show urlacl` — there's no reservation granting a standard user's account rights to any hostname besides the built-in loopback exceptions. IIS's own bindings work because WAS (the OS service, running as SYSTEM) registers them, a completely different privilege path from a normal user process like IIS Express.
- Fix: one-time admin-run command, narrow in scope and never needed again afterward:
  ```
  netsh http add urlacl url=http://wausau.local.com:8080/ user=WAUSAUDC\Dominic.Hartjes
  ```
- Considered instead freeing up port 80 (stop/remove the real IIS site, get the ACL grant for port 80 too) to get the exact original clean URL back — rejected: HTTP.SYS won't let two registrations share one exact host:port, so that path means the real IIS site and IIS Express could never run at the same time; the chosen 8080 approach lets both coexist permanently. `wausau.local.com:3000` (Spire) was never affected either way — Node's own socket binding doesn't go through HTTP.SYS at all.

### Launch config

`.vscode/launch.json` — **"Launch IIS Express (InsiteCommerce.Web)"**, `type: clr`, `request: launch` (not attach) — spawns `iisexpress.exe` directly as the debug target. Since the debugger creates the process itself under your own identity, there's no attach-permission problem at all. Kept a fallback `"Attach to IIS (w3wp)"` config in case `SeDebugPrivilege` ever gets granted later.

## Wiring in the Spire frontend

`.vscode/tasks.json` — "Start Spire Dev Server" task running `mise run start`, `isBackground: true` with a background problem matcher (`beginsPattern: "^Starting\\."`, `endsPattern: "^Startup complete, listening on port"` — matched against `startDevelopment.js`'s own console output). Wired as the IIS Express launch config's `preLaunchTask`, so F5 boots/rebuilds Spire and waits for it to actually be ready before launching the debugger.

Caveat: if the Spire dev server is already running elsewhere, this tries to start a second instance and fails on "port already in use" — stop the old one first.

## Node version drift

Global `~/.config/mise/config.toml` pins `node = "lts"`, which now resolves to 24.18.0 (Node 24 became LTS). `src/FrontEnd/mise.toml` pins `22.12.0`, which only takes effect for commands whose cwd is inside `src/FrontEnd` — anything invoked without that directory context (e.g. VS Code's own Node debug configs in `src/FrontEnd/.vscode/launch.json`, which don't go through mise's task runner) could fall back to the global 24. This is almost certainly what caused a Windows Firewall network-access prompt for a "new" `node.exe` (24) that the corporate network policy blocked.

Fix: added `[tools] node = "22.12.0"` to the **root** `mise.toml` too, so it wins regardless of which directory a command runs from. Added `node --version` as the first line of the `start` task's `run =` so the active version is always visible in the terminal panel, rather than needing to ask again.

## VS Code TypeScript "Problems" tab false alarms

Saw `tsconfig.json` errors referencing `aka.ms/ts6` and "deprecated ... TypeScript 7.0" — these are hallmarks of a much newer TypeScript than this project uses (`src/FrontEnd/node_modules/typescript` is 5.9.2, completely normal). Root cause: `src/FrontEnd/.vscode/settings.json` already has the correct `"typescript.tsdk": "node_modules/typescript/lib"` fix, but VS Code only reads `.vscode/settings.json` from the actual opened *workspace root* — which is the repo root here, not `src/FrontEnd` — so that setting was silently never applied, and VS Code fell back to its own bundled (newer) TypeScript for the Problems tab. Nothing to do with Node or the build itself. Fixed by adding a root-level `.vscode/settings.json` with `"typescript.tsdk": "src/FrontEnd/node_modules/typescript/lib"` (path adjusted for the new base). Needs `TypeScript: Restart TS Server` (or a window reload) to take effect.

## Protecting the sandbox branch from vendor-file drift

Debugging the storefront surfaced a real bug in vendor code (`Relay.ts` — see order-simulate.md for what it blocked and the fix itself). That file is Optimizely/Insite base platform code, synced automatically (`git log` shows commits authored by `Insite <insite@insitesoft.com>`, version-stamped, landing multiple times a month) — any local fix to it is inherently temporary and must never be relied on as a permanent commit.

Built:
- `patches/relay-native-fetch-fix.patch` — the fix captured as a plain git patch.
- `mise run fix-relay-fetch` (alias `frf`) — `git apply --check` then `git apply`; fails loudly (not silently) if a vendor sync has since changed the surrounding code enough to invalidate the patch.
- `.githooks/pre-commit` — blocks `git commit` on the `sandbox` branch if a protected path (list in `.githooks/blocked-paths.txt`) is staged.
- `.githooks/pre-push` — closes a real gap found the hard way: a commit made on another branch (`local-setup`) that included the `Relay.ts` fix was fast-forwarded onto `sandbox` and pushed — `pre-commit` never fires on a fast-forward, only on `git commit` itself. `pre-push` inspects every commit about to reach `refs/heads/sandbox` (regardless of which local branch is pushing) and blocks if any of them touch a protected path. Verified against the exact real SHAs from the incident.
- `mise run setup-hooks` (alias `hooks`) — one-time `git config core.hooksPath .githooks` to activate both (not run automatically — this modifies git config, which needs to be a deliberate user action, not something done on the user's behalf).

Open thread: the accidental `sandbox` push of the `Relay.ts` fix didn't trigger any build pipeline complaint at all. That undercuts the original justification for the hooks (fear of a loud CI failure) but doesn't remove the underlying concern (silent vendor-code drift reaching a shared branch, un-caught by anything). Decided to keep the hooks for now on that basis.
