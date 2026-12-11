# Env setup meeting

1. Workloads in Visual Studio

Install ASP.NET and web development workload and .NET Core cross-platform development workload in Visual Studio.

- .NET Core cross-platform development workload is unsupported in vs 2022.
- Added Development time IIS support (for IIS express I imagine)

In the installer, look for Development time IIS support under Optional components and install it. This installs the ASP.NET Core Module needed to run ASP.NET Core apps with IIS.

1. Visual Studio Community possibility

2. Windows features changes

.net framework 3.5 and sub
.netframework 4.8 Advanced Services
 WCF Services
  HttpActivation
Containers
HyperV and sub
Internet Information Services
 Web Management Tools and Sub
 World Wide Web Services
  Appdev features
   Server-side includes
  Common Http features
   Default Document
   Http Errors
   Http Redirection
   Static Content
  Health and Diag
   Http logging
  Security
   Basic Authentication
   Centralized SSL Cert Support
   Request Filtering
   Windows Authentication
Windows Projected File System

Left unchecked! Windows subsystem for Linux

## 2026-08-05 — Admin Console build + rendering fix

Got the local Admin Console (`wausau.local.com/admin`) actually building and rendering end-to-end, working with Claude in `wausausupply`.

**TypeScript build.** `InsiteCommerce.Web.csproj` is SDK-style, which doesn't auto-wire MSBuild's TypeScript build targets — the `<TypeScriptCompile>` items in the csproj were inert (no compile-on-save, no compile-on-build, ever). Tried adding the `Microsoft.TypeScript.MSBuild` NuGet package as the "correct" fix; it actually broke `dotnet build` with ~166 bogus "duplicate identifier" errors (loads TS's own lib files twice against local `node_modules/typescript`). Reverted it. Fixed instead by compiling directly with `npx tsc -p tsconfig.json` — added `mise run build-admin-ts` / `watch-admin-ts` tasks to the repo's `mise.toml`. Also: `tsconfig.json` had been copied from the Spire/React frontend (confirmed with Dominic) — trimmed `jsx`, `strict`, `strictNullChecks` since this is old untyped AngularJS code. Bumped `package.json`'s `typescript` from `3.7.7` → `4.3.5` to match `TypeScriptToolsVersion`.

**PostBuild path bug.** `Extensions.csproj`'s `PostBuild` target referenced `$(SolutionDir)`, which is only set when MSBuild runs through the `.sln` — building the `.csproj` directly (mise's `build` task) left it undefined and silently no-opped `buildExtensions.ps1`. Fixed to use `$(MSBuildProjectDirectory)\..\..\dist\buildExtensions.ps1`, matching the pattern the `PreBuildEvent` two lines above already uses for the same reason.

**Root cause of the "gigantic Opti logo": not a build problem.** `Web.config`'s `<staticContent>` block already had MIME-type overrides for `.woff`, `.woff2`, `.xlsx`, `.ts`, `.scss`, `.json` — but not `.css`. So every stylesheet under `/SystemResources/**` (`admin.css`, `main.css`, `kendo.css`, vendor CSS — all valid, non-empty files) was served as `application/octet-stream`. Browsers silently refuse to apply a stylesheet with the wrong `Content-Type`, so zero CSS rules applied anywhere — that's why the hero swoosh SVG rendered at its raw 1249×1249px intrinsic size instead of a small banner. Fixed with the same `<remove>`/`<mimeMap>` pattern already used for the other extensions. Note: this fully reframes the older "change IUSR to Application Pool identity" workaround already in env-setup's `admin-console.md` — that's a real but *different* failure mode (permission denials, not wrong MIME type); both are now documented as distinct possible causes there. Caveat: because that same `staticContent` block sets a 30-day `max-age` with no revalidation, browsers that hit the site before this fix will have cached the bad `application/octet-stream` response — needs one hard refresh to clear.
