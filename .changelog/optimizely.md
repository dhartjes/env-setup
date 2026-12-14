# Changelog: optimizely/

Running history of documentation changes under `optimizely/`, aggregated into this one file rather than mirrored per-source-file. Entries are chronological (oldest first); each is headed with the date and the file(s) it's about.

## 2026-09-10 — `iis-setup.md`: rewritten around IIS Express instead of full IIS Manager

An earlier version of this doc described creating the site in full IIS Manager (Site Manager UI, app pool permissions, port bindings via IIS Manager). That was the wrong tool for this project — it actually runs on IIS Express, launched from VS Code (`launch.json`) or the repo-root `mise run start-iis-express*` tasks, never from full IIS. Rewrite covered: the gitignored `.vscode/launch.json` / `.vscode/iisexpress/applicationhost.config` needing to be rebuilt per machine; two config gotchas that broke a fresh setup (CLR app pools pointing at `%IIS_USER_HOME%\config\aspnet.config`, which only exists after IIS Express's legacy per-user first-run wizard, instead of `%IIS_BIN%\config\templates\PersonalWebServer\aspnet.config`; and the modern default template registering `AspNetCoreModule`/`AspNetCoreModuleV2` which crashes IIS Express entirely — `Error loading global modules. hr = 8007007e` — when the ASP.NET Core Hosting Bundle isn't installed); and the one-time elevated host setup (`netsh http add urlacl` + a hosts file entry) needed for the `<clientUrl>.local.com:8080` binding, independent of where the repo is cloned.

## 2026-09-10 — `admin-console.md`: removed the frontend build steps

Confirmed locally: no `npm install`, `grunt`, or TypeScript compile step is needed to make the Admin Console work. Two sections were removed:

- **"Build the frontend CSS"** — `npm install` + `npx grunt build` to compile `.scss` → `.css`.
- **"Build the Admin Console TypeScript"** — `npx tsc -p tsconfig.json` (or `mise run build-admin-ts`) to compile the Angular scripts under `_SystemResources/Themes/Responsive/Scripts`.

The corresponding `build-admin-ts` / `watch-admin-ts` mise tasks were also removed from client's `mise.toml`. The only thing that actually matters for the Admin Console rendering correctly is the `.css` MIME-type fix, still documented in the doc's own Troubleshooting → "Gigantic Opti logo" section (that one was never a workaround for a skipped build step — it's the actual fix).

## 2026-09-10 — `frontend-tools-setup.md`: rewritten, then superseded the same day

First pass: dropped the "Install mise" instructions (already covered generically outside CC setup) and corrected "required before Admin Console" — Node is only needed for Spire. Reordered the CC README's "Existing customer site" setup path so this step comes right before Spire instead of before Admin Console (SSMS → Admin Console → this step → Spire), with matching Prev/Next updates on `admin-console.md` and `spire-setup.md`. Also dropped a stray "Grunt CLI" mention from `spire-setup.md`'s prerequisites (Spire never needed grunt — that was always specific to the Admin Console CSS build removed above).

This whole file was superseded later the same day — see the mise doc restructuring entry below.

## 2026-09-10 — mise doc restructuring: `frontend-tools-setup.md` → `mise-tools.md`

Once the CC mise setup was confirmed fully working, `optimizely/cfg/frontend-tools-setup.md` was deleted and replaced by `optimizely/cfg/mise-tools.md`, containing only what's CC-specific (the `mise.toml`-pinned Node version, no manual `mise use --global` needed). README, `admin-console.md`, and `spire-setup.md` were updated to point at it instead.

`mise-tools.md` was later expanded with a full reference for the client's root `mise.toml` — flagged as a **custom addition, not an out-of-the-box Configured Commerce file** (hand-built by Dominic + Claude, since Optimizely's own template ships no `mise.toml` at all), with every task documented (including the `tools/*.ps1` scripts each one calls) so it can be reconstructed if a vendor sync or merge ever damages it.

## 2026-09-11 — WIP-commentary cleanup pass

A full pass through every folder except `migrations/`, `.planning/`, `.claude/`, and `backup-and-restore/`, looking for content that reads as session narration or unfinished scratch work rather than documentation. This `.changelog/` convention was created as a result — a place to move that commentary to instead of deleting it or leaving it in the main docs.

- `iis-setup.md` — removed the "an earlier version of this doc described full IIS Manager" blockquote (see entry above, that's where it went) and a "both were hit and fixed while setting this up on a fresh machine (2026-09-10)" date-stamp (kept the actual gotcha content in place — it's real setup instruction, not history).
- `admin-console.md` — removed the "Confirmed 2026-09-10 ... Earlier versions of this doc had ..." blockquote (folded into the entry above), replaced in the main doc with one plain sentence.
- `spire-setup.md` — removed Dominic's inline "Possibly Obsolete" flag on the "Set TypeScript version to workspace version" section (added independently outside this session). Logged as an open question below instead of silently dropping it — the underlying instructions stay in `spire-setup.md` since removing an unverified step is riskier than leaving it.
- `possibly-missing-setup-steps.md` **deleted** — see the dedicated entry below.
- `dev-docs/environment-setup-for-developers.md` — this is a local, unlinked pasted copy of Optimizely's external dev docs (the CC README links the external URL directly, not this file). It had 5 embedded `<!-- Claude TODO -->` / `<!-- Claude NOTE -->` comments asking for VS-Code-specific rewrites; all 5 questions turned out to already be answered by docs fixed earlier the same day (`admin-console.md` for NuGet/build, `ssms-setup.md` for database restore, `iis-setup.md` for IIS/bindings/cert, `spire-setup.md` for Spire API config). Replaced the stale Visual-Studio-specific and full-IIS-Manager instructions with pointers to those docs instead of leaving the TODOs open.

### `possibly-missing-setup-steps.md` — archived, then deleted

This file was raw scratch notes (title was literally "# Prompt") — a pasted checklist from a different customer's ("Lowes") Configured Commerce setup guide, shared 2024-2025, that Dominic flagged as possibly containing steps missing from this repo's own docs. It wasn't linked from anywhere in the main doc tree. Most of what was useful in it had already been absorbed into the real docs by this point:

- Elasticsearch port check (9200 vs 9201) — matches `docker-compose.yml`'s actual `elasticsearchnext` binding (9200).
- `connectionStrings.config` setup — covered in `mise-tools.md` and elsewhere.
- The npm install / grunt / TypeScript build steps — superseded, see the `admin-console.md` entry above; none of that is actually needed.
- The Windows Features / full-IIS checklist — superseded, this project uses IIS Express, not full IIS (see the `iis-setup.md` entry above). That specific checklist was also explicitly flagged by its own source note as possibly out of date and superseded by a newer, unrecorded setup meeting — historical reference only, never something to follow.

Full original content:

These notes may be missing from my env-setup description of configured commerce. This is from a Configured Commerce Project Setup Guide file that was shared with Lowes in 2024-2025. It may be out of date as well. Also, the latest setup meeting with configured commerce team (described in the notes repo) has another set of instructions relating to windows features that involved more items toggled on than is described here.

#### Windows Features (from Lowes Setup Doc)

- [-] **Internet Information Services**
    - [ ] FTP Server
    - [-] Web Management Tools
    - [-] World Wide Web Services
        - [-] Application Development Features
            - [ ] .NET Extensibility 3.5
            - [x] .NET Extensibility 4.8
            - [ ] Application Initialization
            - [ ] ASP
            - [ ] ASP .NET 3.5
            - [ ] ASP.NET 4.8
            - [ ] CGI
            - [x] ISAPI Extensions
            - [x] ISAPI Filters
            - [ ] Server-Side Includes
            - [ ] WebSocket Protocol
        - [-] Common HTTP Features
            - [x] Default Document
            - [x] Directory Browsing
            - [x] HTTP Errors
            - [ ] HTTP Redirection
            - [x] Static Content
            - [ ] WebDAV Publishing
        - [-] Health and Diagnostics
            - [ ] Custom Logging
            - [x] HTTP Logging
            - [ ] Logging Tools
            - [ ] Request Monitoring
            - [ ] Tracing
        - [-] Performance Features
            - [ ] Dynamic Content Compression
            - [x] Static Content Compression
        - [-] Security
            - [ ] Basic Authentication
            - [ ] IP Security
            - [x] Request Filtering
            - [ ] URL Authorization
- [ ] Internet Information Services Hostable Web Core
- [ ] Legacy Components
- [x] Media Features

#### Steps

1. Check `localhost:9201` or `localhost:9200` to verify Elasticsearch port. If not `9201`, update `<add key="Elasticsearch5ServerUrl" value="http://localhost:9200" />` in the application's `appsettings.config` file.
2. Open Visual Studio as administrator and open the solution.
3. Set `InsiteCommerce.Web` as startup. Open `/config/connectionStrings.config` and set the proper connection string. Example: `<add name="InSite.Commerce" connectionString="Server=JUARAF020;User Id=sa;Password=<redacted>;Initial Catalog=fox_database-backup-bacpac-fox-mqsww;MultipleActiveResultSets=true;" providerName="System.Data.SqlClient" />`
4. If the project is classic themed, find the project folder inside `\src\InsiteCommerce.Web\Themes\`. Open any TypeScript file from inside the `scripts` folder, put a space inside the `.ts` file, and save. This will trigger the scripts build (skip this if Spire).
5. Rebuild `InsiteCommerce.Web` project.
6. For Spire project, open `/src/frontend` using Visual Studio Code.
7. Paste in the commerce link in `/config/settings-base.js` > `apiUrl`.
8. In the terminal of VS Code, run `npm install`.
9. Once installed, run `npm run start [BluePrintName]`.
10. Open the link in browser and login into console `lpscommerce.local.com/admin` (`lpscommerce.local.com:3000/admin` for Spire).
11. Go to **Marketing → Indexing** and click **Rebuild Index**. Once the search index is built, development is ready.

_Note from session: "OH, nothing to do with schema at all. Just the text that I pasted. That schema doc seems to be stuck in all of my new chat sessions."_

## 2026-09-11 — Open question: `spire-setup.md`'s "Set TypeScript version to workspace version" section

Dominic flagged this section as possibly obsolete in-doc ("skip unless needed while working on Spire"), but it hasn't been verified either way. The instructions are kept in `spire-setup.md` since removing an unverified optional step is riskier than leaving it — if you find yourself not needing it, or find a concrete reason it's no longer required with the current tsconfig/extension versions, update this entry and simplify or remove that section.

## 2026-09-11 — Troubleshooting sections split into `<component>-troubleshooting.md`

`admin-console.md`, `mise-tools.md`, and `spire-setup.md` each had an embedded "## Troubleshooting" section. Since each is now two related files (main doc + troubleshooting), they moved into their own component subfolders per this repo's file-placement convention (`.claude/adding-new-docs.md`):

- `optimizely/cfg/admin-console.md` → `optimizely/cfg/admin-console/admin-console.md` + `admin-console-troubleshooting.md`
- `optimizely/cfg/mise-tools.md` → `optimizely/cfg/mise/mise-tools.md` + `mise-tools-troubleshooting.md`
- `optimizely/cfg/spire-setup.md` → `optimizely/cfg/spire/spire-setup.md` + `spire-setup-troubleshooting.md`

`optimizely/cfg/database/ssms-setup.md` also had its Troubleshooting section extracted to a new `ssms-setup-troubleshooting.md` sibling — no new folder needed there since `database/` already held multiple files.

Every inbound reference was updated to match: the CC `README.md`'s numbered setup path, `iis-setup.md`'s pointer to the Admin Console's "Gigantic Opti logo" fix (now at `admin-console/admin-console-troubleshooting.md#gigantic-opti-logo`), `dev-docs/environment-setup-for-developers.md`'s pointers, and each moved file's own Prev/Next footer and cross-links to the others (all now one directory deeper, so `../../` became `../../../` etc. inside `mise-tools.md`). `windows/mise/mise-tools.md`'s pointer to this CC page was fixed too.

New troubleshooting docs link back to their main doc only (`<-- [Back to X](x.md)`), not a full Prev/Next chain — they're reference material, not a mandatory step in the linear setup sequence.

## 2026-09-11 — New `local-edits.md`: aggregates every local/gitignored/transient customization

Created `optimizely/cfg/local-edits.md` as the single reference for everything about this repo's local setup that diverges from Optimizely's out-of-the-box template, spanning three different kinds of divergence that were previously scattered (or, in one case, never actually documented at all):

- **Gitignored, local-only files**: `connectionStrings.config` (the `Initial Catalog=<clientUrl>.local.com` naming, confirmed intentional — it's the database's real name, not a stale placeholder), `AppSettings.config` (three keys), `settings.js` in `src/FrontEnd`.
- **Tracked files with a transient modification that must never be committed**: `Web.config`'s `<compilation debug>` flip, and `Relay.ts`'s native-fetch patch (now explained precisely — it swaps `node-fetch`-only APIs, `.buffer()` and `.raw()`, for standard-`fetch` equivalents, `arrayBuffer()` and `getSetCookie()`).
- **Permanent tracked customization**: the full `mise.toml` task reference, moved here verbatim from `mise/mise-tools.md` (which now just points here).

The trigger was a genuinely missing step: `spire-setup-troubleshooting.md`'s existing "Environment\_\_ElasticsearchNextServerUrl" error entry never said what the actual fix was. Diffed the live `AppSettings.config` against `appSettings.default.config` to get it right — two keys don't exist in the default template at all (`Environment__CertificatePassword`, `Environment__ElasticsearchNextServerUrl`) and one default value is wrong for this environment (`Logging__ElasticServerUrl` defaults to port `9201`, but `docker-compose.yml`'s `elasticsearchnext` service actually binds `9200`). This is also more accurate than the old archived Lowes scratch notes (`.changelog/optimizely.md`'s earlier "possibly-missing-setup-steps.md" entry), which named a key, `Elasticsearch5ServerUrl`, that doesn't exist anywhere in this codebase — likely from an older ES5-based CC version.

`iis-setup.md` and `mise/mise-tools.md` updated to point here instead of duplicating content; CC `README.md` gained a pointer alongside the numbered setup path.

Reclassified the same day: Dominic pointed out `local-edits.md` isn't just background reference — `connectionStrings.config` and `AppSettings.config` need to actually exist before the Admin Console's `dotnet build` step can work at all. Promoted it into the numbered setup path as step 5, between SSMS Setup and Admin Console (which shifted from 5/6/7 to 6/7/8). Updated the Prev/Next chain (`ssms-setup.md` → `local-edits.md` → `admin-console.md`) and the "New project from scratch" step-range note (1–6 → 1–7) to match.

Corrected again the same day: the causality actually runs the other way — the local config files don't exist until an initial `dotnet restore`/`dotnet build` creates them (copied from their `.default.config` templates), so Local Edits has to come _after_ a build, not before Admin Console's build section. Split that build step out into a new `optimizely/cfg/initial-build.md` (NuGet source config + `dotnet restore`/`dotnet build`, explicitly from a terminal rather than VS Code, so the first VS Code open is clean — see below) and trimmed `admin-console.md` down to just login verification. Final numbered sequence: `...SSMS Setup → Initial Build → Local Edits → Admin Console (verify login) → Mise Tools → Spire Setup`. Step-range note updated again (1–7 → 1–8).

Also documented, for the first time anywhere in this repo, that `.vscode/tasks.json`'s `Start Spire Dev Server` task has `"runOn": "folderOpen"` — opening this repo's folder in VS Code auto-runs `mise run fix-relay-fetch-start` (applies the Relay.ts patch, starts Spire, reverts the patch on stop) without anyone asking it to. Added to `spire-setup.md`'s "Start Spire" section, and referenced from `initial-build.md` as part of why the terminal-first build matters — that auto-start assumes the solution already builds and local config already exists. Also fixed a stray inaccuracy while in `spire-setup.md`: the doc said `mise run start-spire`, but the actual task in `mise.toml` is just `start` (alias `s`) — no task named `start-spire` exists.

## 2026-11-05 — Spire dev server moved from folder-open to F5 / Ctrl+F5

Opening the repo in VS Code usually isn't about debugging, so the folder-open auto-start of `fix-relay-fetch-start` (documented above) was more annoying than helpful. In the client repo's `.vscode/tasks.json`, `Start Spire Dev Server` lost its `"runOn": "folderOpen"` and became a `dependsOn` entry of both `Prepare Debug Session` (F5's `preLaunchTask`) and `Run Without Debugging (Fast)` (Ctrl+F5), running in parallel with the build / IIS Express / dev-container tasks. It's a background task with a begin/end pattern matcher, so VS Code treats it as ready once Spire prints `Startup complete, listening on port`.

Docs updated to match (see also the `db` / `db:down` entry below): `spire-setup.md` (the "Start Spire" note), `initial-build.md` (the "keep the first open clean" reason now refers to the first F5 / Ctrl+F5 launch), the CC `README.md` step 9 blurb, `iis-setup.md` (F5 / Ctrl+F5 dependency lists), and the `fix-relay-fetch-start` row in `local-edits.md`.

## 2026-11-05 — `db` / `db:down` moved from `src/FrontEnd/package.json` to root `mise.toml`

The old npm scripts called `scripts/setup/shared/importDb` and `deleteDb`, which were moved out to a separate `es-project-tools` repo in March 2025 (not checked out here), and read `bacpacPath` / `sqlServerInstance` config values dropped in a later `package.json` cleanup — so they hadn't been runnable for a while. They also assumed a SQL Express instance and built the database name from the client name (`wausausupply.local.com`), neither of which matches the current Docker `mssql` setup or the real database (`wausau.local.com`, from `connectionStrings.config`).

Rewritten rather than copied: `mise run db` and `mise run db:down` now run `tools/importDb.ps1` / `tools/deleteDb.ps1` against the `mssql` container (both depend on `ensure-dev-containers`), sharing `tools/dbConnection.ps1`, which reads the server, database name and credentials from the `Insite.Commerce` connection string instead of prompting. The `db` row pair was added to the task table in `local-edits.md`. The now-unused `WAUSAU_DB_SOURCE_ENV` was dropped from `src/FrontEnd/mise.toml`.

`mise run db` later gained an optional leading database-name argument (`mise run db -- wausau.trn.com`) that rewrites the `Initial Catalog` of the `Insite.Commerce` entry in `connectionStrings.config` before the import runs, so the same task doubles as the way to switch the local target database. The switch deliberately isn't rolled back when the import fails (typically because that database already exists) — switching to an existing database is a supported use. A bacpac path moved to the second positional argument.

`tools/importDb.ps1` now handles the Azure-only master key failure itself (Msg 33094, "Service Master Key decryption"): it runs a copy of Microsoft's `RemoveMasterKey.ps1` (`tools/removeMasterKey.ps1` in the client repo) to write a `-patched.bacpac` beside the original, drops any partial database via `deleteDb.ps1`, and retries the import once. Only that specific error triggers a retry. The older SQL-side fix (`DROP MASTER KEY` / `ALTER SERVICE MASTER KEY FORCE REGENERATE`) was deliberately not automated, since it resets the container's server-wide master key; the script's error message points at it as a last resort if a patched bacpac still fails.

## 2026-11-06 — `iis-setup.md`, `dev-docs/environment-setup-for-developers.md`: unified on `App_Data`; reference copy refreshed

`iis-setup.md` told readers to copy `insiteidentity.pfx` to `src\InsiteCommerce.Web\AppData\`. The real folder is `App_Data` (it exists on disk with the pfx in it; `generatePfx.ps1`'s own printed instructions and the repo's `.gitignore` agree, and Optimizely's refreshed page now says `App_Data` too). Fixed, and no `AppData` spelling remains for this path anywhere in the repo.

`dev-docs/environment-setup-for-developers.md` was rebuilt from the current Optimizely page (created 2026-08-13, now at `docs.optimizely.com` rather than `docs.developers.optimizely.com`). Previously it was a lightly edited copy with several original steps replaced by our own commentary, and it still carried the pre-5.2.2503 key name `IdentityServerCertificatePassword`. It now reproduces Optimizely's text in full — typos and errors included, so it stays diffable against the source — and our additions are separated into marked "env-setup note" callouts. The old notes linked to NuGet and build sections that no longer exist in `admin-console.md`; those now point at `initial-build.md`. The cfg `README.md` link to the same page was moved to the new domain; links to other Optimizely pages (Build service v2, Upgrade, .NET 8) were left on the old domain because the new page gives only internal IDs for them.

## 2026-11-06 — `dev-docs/environment-setup-for-developers.md`: env-setup notes migrated out; file now matches Optimizely exactly

The "env-setup note" callouts added to the reference copy earlier the same day were removed so the file reproduces Optimizely's page and nothing else (only the `Source` link is ours). Each note was checked against the rest of the repo first: the NuGet / `dotnet` CLI notes were already covered by `initial-build.md`, the `StartingDatabase.sql`-vs-`.bacpac` and IIS Express notes by the cfg `README.md`, `admin-console.md` and `iis-setup.md`, and the config-values pointer by `local-edits.md`. Two things were not covered anywhere and were added: `iis-setup.md` now states that no `https` binding is needed (previously only in the reference copy), and `database/ssms-setup.md` gained an "Or use `mise run db`" subsection (the task was previously documented only in the `local-edits.md` table and as a hint in the SSMS troubleshooting doc).

## 2026-11-06 — `local-edits.md`: `setup-hooks` row removed

The repo's git hooks (`.githooks/`, enabled by the `setup-hooks` mise task, which blocked committing/pushing base-code changes to `sandbox`) were removed entirely after causing recurring problems. Confirmed no hooks remain: `core.hooksPath` is unset and `.git/hooks/` holds only Git's `.sample` files. The task's row was dropped from the `mise.toml` reference table; the `setup-hooks` task itself was deleted from the client repo's `mise.toml`.

## 2026-11-09 — `db:down` renamed `db-down`

The drop-database mise task was committed in the client repo as `db-down` (matching its other hyphenated task names), not the `db:down` used in the entries above. `local-edits.md` and `database/ssms-setup.md` now use `db-down`; the earlier entries are left as written.

## 2026-12-14 — `mise/mise-tools.md`: Node pin brought up to date

The client repo's root `mise.toml` now pins `node = "22.23.4"` and `pnpm = "11.11.0"`. The doc still said `22.12.0`. That pin is also what exposed the broken mise-installed Claude Code on WSL (see `.changelog/wsl.md`, same date).
