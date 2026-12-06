---
paths:
  - "**/*.csproj"
  - "Directory.Build.props"
  - "Directory.Build.targets"
  - "Directory.Packages.props"
  - "nuget.config"
  - "Barbatos.Wpf.slnx"
  - ".github/workflows/**"
---

# Build, packaging and release files

Load `barbatos-package-authoring` for the full conventions. The rules that break builds or
packages when missed:

- **Central Package Management.** Every version lives in `Directory.Packages.props`; a
  `<PackageReference>` never carries `Version=`. The one deliberate exception is
  `templates/Combined/project-templates/barbatos-wpf-app/BarbatosWpfApp.csproj`: it is generated
  outside the repo, where no `Directory.Packages.props` applies — never strip its `Version=`
  attributes, and never build it in place (`NU1008`). `Microsoft.Extensions.AI*` stays in
  lockstep with the floor `ModelContextProtocol.Core` depends on — bump them together or restore
  fails with `NU1605` (the comment above those entries says which floor). `OpenAI` stays on the
  exact version `Microsoft.Extensions.AI.OpenAI` was built against: a newer one compiles and can
  still fail at run time.
- **The packages that ship with each .NET release are versioned per TFM.**
  `Microsoft.Extensions.*`, `Microsoft.AspNetCore.SignalR.Client` and `System.Management` are
  listed twice in `Directory.Packages.props`: 11.0 in the `net11.0` `ItemGroup`, the newest 10.0
  patch in the other (net8-net10), because their 11.0 line ships no net8/net9 assets and warns
  there. A new package of that family goes into both groups; a patch bump moves its own group
  only. `Microsoft.SourceLink.GitHub` stays on 10.0 for the same reason.
- **A new package reference in `src/`** (maintainer-approved for the Aquarius family) also
  updates the `Depends on` column in `CLAUDE.md` §1 and the dependency table in
  `barbatos-package-authoring/build-and-release.md`.
- **Target frameworks: .NET 8, 9, 10 and 11 only.** No `netstandard`, `net6`, `net7`, and no
  shims. Core uses the SDK-suffixed form (`net11.0-windows10.0.17763.0;…`) because toast
  notifications need the WinRT projections; Aquarius / Router / Valee use bare `netX.0-windows`.
  Building net11 needs the .NET 11 SDK; CI and release install it.
- **`Directory.Build.props` / `.targets` already supply** `LangVersion`, `Nullable`,
  `ImplicitUsings`, versioning, README/license/icon packing, SourceLink and symbols — a `src/`
  project file carries only its own identity (`PackageId`, `TargetFrameworks`, `GeneratePackageOnBuild`,
  `UseWPF`, `CommonTags`, `Description`, `RootNamespace`, `PackageIconSourceFile`, `NoWarn`)
  plus its references.
- **`<Version>` in `Directory.Build.props` is the single version** for all four packages, with
  `<AssemblyVersion>` beside it. A version bump also moves the copies outside it: the
  `barbatos-wpf-app` template's `PackageVersion` symbol (`replaces` **and** `defaultValue`), the
  four `Barbatos.Wpf.*` `Version="…"` attributes in its `BarbatosWpfApp.csproj`, and the default
  quoted in `templates/README.md`. `grep -rn "<old version>"` before committing.
- **`CommonTags` is overridden wholesale** in a non-Core package, never appended to — the shared
  value is Core-specific and would mislead NuGet search.
- **Every new `NoWarn` entry gets a comment** naming the exact reflection call and why it is
  inherently dynamic, in the tone of the existing blocks. The trim/AOT analyzers are on
  repo-wide; an unexplained suppression hides real information.
- **Each package packs its own `README.md`** (the NuGet landing page) beside its `.csproj`;
  `API-REFERENCE.md` is not packed.
- **Release** (`.github/workflows/barbatos-wpf-cd-nuget.yml`) runs on a published GitHub Release
  or manually: it writes `src/barbatos.snk` from the `STRONG_NAME_KEY` secret, logs in to NuGet
  through OIDC trusted publishing, strips `samples/` and `tests/` from the solution, builds
  `Release` with `-p:SourceLinkEnabled=true` (which also turns on strong-name signing), and pushes
  `.nupkg` + `.snupkg` with `--skip-duplicate` — an unchanged version is silently not
  republished.
- **CI** (`.github/workflows/barbatos-wpf-ci.yml`) restores, builds Debug and runs each test
  project on each of its TFMs as its own step, with a timeout and a blame hang collector, never a
  bare `dotnet test`. A new test project gets one step per TFM there.
- **Never commit a `.snk` file.** `.gitignore` excludes `*.snk`, so the `src/barbatos.snk` that
  CI writes (and that a local `-p:SourceLinkEnabled=true` build signs with) stays untracked — never
  force-add it or weaken that entry.
- Never add a new `src/` → `src/` `ProjectReference` without the maintainer's approval; Aquarius
  must stay free of any Core reference.
