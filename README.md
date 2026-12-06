# Barbatos.Wpf

![Barbatos.Wpf logo](https://github.com/Barbatos-Labs/Barbatos.Wpf/blob/main/build/nuget.png?raw=true)

### *A modern application host, ready-made platform services, and reactive state - for plain, unpackaged desktop WPF.*

[![GitHub stars](https://img.shields.io/github/stars/Barbatos-Labs/Barbatos.Wpf?style=social)](https://github.com/Barbatos-Labs/Barbatos.Wpf/stargazers)
[![License](https://img.shields.io/github/license/Barbatos-Labs/Barbatos.Wpf)](https://github.com/Barbatos-Labs/Barbatos.Wpf/blob/main/LICENSE.md)

Barbatos.Wpf gives plain, unpackaged desktop WPF the building blocks most apps end up
hand-rolling anyway: a real application host with dependency injection, configuration,
logging, and lifecycle events; a broad set of ready-made platform services (app info,
preferences, secure storage, connectivity, dialogs, tray icon, notifications, ...); and a
reactive, composition-style approach to state and data binding that keeps ViewModels small
and XAML declarative. Nothing extra to run - no additional runtime, no rewrite of an
existing app. It ships as several independent NuGet packages rather than one monolith -
install only what you need, add the rest whenever you need it.

## Packages

<table>
<tr>
<td width="72" align="center">
<a href="https://github.com/Barbatos-Labs/Barbatos.Wpf/blob/main/src/Barbatos.Wpf.Core/README.md">
<img src="https://github.com/Barbatos-Labs/Barbatos.Wpf/blob/main/build/core-logo.png?raw=true" width="64" height="64" alt="Barbatos.Wpf.Core" />
</a>
</td>
<td>

**[Barbatos.Wpf.Core](https://github.com/Barbatos-Labs/Barbatos.Wpf/blob/main/src/Barbatos.Wpf.Core/README.md)**
&nbsp;
[![NuGet](https://img.shields.io/nuget/v/Barbatos.Wpf.Core.svg)](https://www.nuget.org/packages/Barbatos.Wpf.Core)
[![Downloads](https://img.shields.io/nuget/dt/Barbatos.Wpf.Core.svg)](https://www.nuget.org/packages/Barbatos.Wpf.Core)
[![Stars](https://img.shields.io/github/stars/Barbatos-Labs/Barbatos.Wpf?style=social)](https://github.com/Barbatos-Labs/Barbatos.Wpf/stargazers)

An application host - dependency injection, configuration, logging, and lifecycle events -
plus a broad set of ready-made platform services for WPF: `AppInfo`, `Preferences`,
`SecureStorage`, `Connectivity`, dialogs, tray icon, notifications, and more. Also ships an
MCP (Model Context Protocol) client + bring-your-own-key AI chat feature - your app's own
end user supplies their Gemini/Claude/ChatGPT/other API key, you never pay for their usage.

[README](https://github.com/Barbatos-Labs/Barbatos.Wpf/blob/main/src/Barbatos.Wpf.Core/README.md) · [API Reference](https://github.com/Barbatos-Labs/Barbatos.Wpf/blob/main/src/Barbatos.Wpf.Core/API-REFERENCE.md)

</td>
</tr>
<tr>
<td width="72" align="center">
<a href="https://github.com/Barbatos-Labs/Barbatos.Wpf/blob/main/src/Barbatos.Wpf.Aquarius/README.md">
<img src="https://github.com/Barbatos-Labs/Barbatos.Wpf/blob/main/build/aquarius-logo.png?raw=true" width="64" height="64" alt="Barbatos.Wpf.Aquarius" />
</a>
</td>
<td>

**[Barbatos.Wpf.Aquarius](https://github.com/Barbatos-Labs/Barbatos.Wpf/blob/main/src/Barbatos.Wpf.Aquarius/README.md)**
&nbsp;
[![NuGet](https://img.shields.io/nuget/v/Barbatos.Wpf.Aquarius.svg)](https://www.nuget.org/packages/Barbatos.Wpf.Aquarius)
[![Downloads](https://img.shields.io/nuget/dt/Barbatos.Wpf.Aquarius.svg)](https://www.nuget.org/packages/Barbatos.Wpf.Aquarius)
[![Stars](https://img.shields.io/github/stars/Barbatos-Labs/Barbatos.Wpf?style=social)](https://github.com/Barbatos-Labs/Barbatos.Wpf/stargazers)

Reactive state and composition-style bindings for WPF ViewModels and XAML: `Ref<T>`/
`Computed<T>`/`Watch`, lifecycle hooks, structural and custom directives (`Directives.Model`/
`Show`/`Event`/`Class`/`Style`), `Teleport`, `Transition`/`TransitionGroup`, `Provide`/
`Inject`, `Suspense` - built directly on CommunityToolkit.Mvvm. No dependency on Core -
install it standalone or alongside.

[README](https://github.com/Barbatos-Labs/Barbatos.Wpf/blob/main/src/Barbatos.Wpf.Aquarius/README.md) · [API Reference](https://github.com/Barbatos-Labs/Barbatos.Wpf/blob/main/src/Barbatos.Wpf.Aquarius/API-REFERENCE.md)

</td>
</tr>
<tr>
<td width="72" align="center">
<a href="https://github.com/Barbatos-Labs/Barbatos.Wpf/blob/main/src/Barbatos.Wpf.AquariusRouter/README.md">
<img src="https://github.com/Barbatos-Labs/Barbatos.Wpf/blob/main/build/aquariusrouter-logo.png?raw=true" width="64" height="64" alt="Barbatos.Wpf.AquariusRouter" />
</a>
</td>
<td>

**[Barbatos.Wpf.AquariusRouter](https://github.com/Barbatos-Labs/Barbatos.Wpf/blob/main/src/Barbatos.Wpf.AquariusRouter/README.md)**
&nbsp;
[![NuGet](https://img.shields.io/nuget/v/Barbatos.Wpf.AquariusRouter.svg)](https://www.nuget.org/packages/Barbatos.Wpf.AquariusRouter)
[![Downloads](https://img.shields.io/nuget/dt/Barbatos.Wpf.AquariusRouter.svg)](https://www.nuget.org/packages/Barbatos.Wpf.AquariusRouter)
[![Stars](https://img.shields.io/github/stars/Barbatos-Labs/Barbatos.Wpf?style=social)](https://github.com/Barbatos-Labs/Barbatos.Wpf/stargazers)

A Vue Router-style navigation system for WPF, built directly on Aquarius: path matching with
params/optional/repeatable segments/custom regex, nested routes, named outlets via
`RouterView`, navigation guards (`IOnBeforeRouteEnter`/`Update`/`Leave`), redirect/alias, and
`RouterLink` with live active-state styling.

[README](https://github.com/Barbatos-Labs/Barbatos.Wpf/blob/main/src/Barbatos.Wpf.AquariusRouter/README.md) · [API Reference](https://github.com/Barbatos-Labs/Barbatos.Wpf/blob/main/src/Barbatos.Wpf.AquariusRouter/API-REFERENCE.md)

</td>
</tr>
<tr>
<td width="72" align="center">
<a href="https://github.com/Barbatos-Labs/Barbatos.Wpf/blob/main/src/Barbatos.Wpf.AquariusValee/README.md">
<img src="https://github.com/Barbatos-Labs/Barbatos.Wpf/blob/main/build/aquariusvalee-logo.png?raw=true" width="64" height="64" alt="Barbatos.Wpf.AquariusValee" />
</a>
</td>
<td>

**[Barbatos.Wpf.AquariusValee](https://github.com/Barbatos-Labs/Barbatos.Wpf/blob/main/src/Barbatos.Wpf.AquariusValee/README.md)**
&nbsp;
[![NuGet](https://img.shields.io/nuget/v/Barbatos.Wpf.AquariusValee.svg)](https://www.nuget.org/packages/Barbatos.Wpf.AquariusValee)
[![Downloads](https://img.shields.io/nuget/dt/Barbatos.Wpf.AquariusValee.svg)](https://www.nuget.org/packages/Barbatos.Wpf.AquariusValee)
[![Stars](https://img.shields.io/github/stars/Barbatos-Labs/Barbatos.Wpf?style=social)](https://github.com/Barbatos-Labs/Barbatos.Wpf/stargazers)

A vee-validate-style form-validation system for WPF, built directly on Aquarius: reactive
`Field`/`Form` state (touched/dirty/valid/pending), `System.ComponentModel.DataAnnotations` as
the schema mechanism, `INotifyDataErrorInfo`-native error display, and
`Valee.Field`/`Valee.Form`/`Valee.For` binding sugar.

[README](https://github.com/Barbatos-Labs/Barbatos.Wpf/blob/main/src/Barbatos.Wpf.AquariusValee/README.md) · [API Reference](https://github.com/Barbatos-Labs/Barbatos.Wpf/blob/main/src/Barbatos.Wpf.AquariusValee/API-REFERENCE.md)

</td>
</tr>
</table>

All packages share the same `Barbatos.Wpf` root C# namespace and target .NET 8, 9, 10 and 11.
`Barbatos.Wpf.Aquarius`, `Barbatos.Wpf.AquariusRouter` and `Barbatos.Wpf.AquariusValee` target
`net8.0-windows`/`net9.0-windows`/`net10.0-windows`/`net11.0-windows`. `Barbatos.Wpf.Core`
targets the SDK-suffixed `net8.0-windows10.0.17763.0`/`net9.0-windows10.0.17763.0`/
`net10.0-windows10.0.17763.0`/`net11.0-windows10.0.17763.0`, and an app that references it must
use the suffixed form too (`net10.0-windows10.0.17763.0`): the bare
`net10.0-windows` resolves to the `windows7.0` baseline, which has no WinRT projections (Core's
toast notifications need them) and no Core asset, so restoring Core fails (`NU1202` through a
`PackageReference`, `NU1201` through a `ProjectReference`).
Each target framework gets the `Microsoft.Extensions.*` line built for it: `net11.0` depends on
the 11.0 packages (and on none of those .NET 11 already ships in its shared framework, such as
`DependencyInjection.Abstractions` and `Options`), while `net8.0`-`net10.0` stay on the 10.0
line, because the 11.0 packages no longer ship `net8.0`/`net9.0` builds.
`Barbatos.Wpf.AquariusRouter` and `Barbatos.Wpf.AquariusValee` both additionally depend on
`Barbatos.Wpf.Aquarius` itself (the same way `vue-router`/`vee-validate` each depend on `vue`) -
install Aquarius alongside either one.

```powershell
dotnet add package Barbatos.Wpf.Core
dotnet add package Barbatos.Wpf.Aquarius
dotnet add package Barbatos.Wpf.AquariusRouter
dotnet add package Barbatos.Wpf.AquariusValee
```

## Templates

Scaffold new code instead of typing every `DataContext`/`PackageReference` line by hand -
`dotnet new` templates for these packages live in [`templates/`](https://github.com/Barbatos-Labs/Barbatos.Wpf/blob/main/templates/README.md).

Install once, from the repo root:

```powershell
dotnet new install ./templates/Barbatos.Wpf.Aquarius/item-templates/aquarius-view
dotnet new install ./templates/Barbatos.Wpf.AquariusValee/item-templates/valee-form
dotnet new install ./templates/Combined/project-templates/barbatos-wpf-app
```

Then use from the CLI - this works identically inside Visual Studio 2022's or JetBrains
Rider's own integrated terminal, or a plain terminal:

```powershell
# A whole new starter app - tick the modules you want, or take the defaults
# (Barbatos.Wpf.Core + Barbatos.Wpf.Aquarius + Barbatos.i18n):
dotnet new barbatos-wpf-app -n MyApp

# ...or with page navigation and form validation switched on too:
dotnet new barbatos-wpf-app -n MyApp --IncludeAquariusRouter true --IncludeValee true

# A View + ViewModel pair inside an existing project:
dotnet new aq-view -n Dashboard --namespace MyApp.Features.Dashboard

# A validated form (View + ViewModel + model) inside an existing project:
dotnet new aqv-form -n Checkout --namespace MyApp.Features.Checkout
```

Both Visual Studio 2022 and Rider also index installed `dotnet new` templates into their
own GUI dialogs:
- **Visual Studio 2022**: the project template shows up under **File > New > Project** -
  search for "Barbatos.Wpf" or its short name, `barbatos-wpf-app` - and its per-module
  checkboxes are rendered natively there. The item templates should appear under
  **Add > New Item** (right-click a project in Solution Explorer) the same way - search for
  "Aquarius", `aq-view`, or `aqv-form`.
- **Rider**: **File > New Solution** lists installed project templates alongside Rider's
  own; an installed item template is reachable via right-clicking a folder and choosing
  **New**, which lists templates by name.

GUI discovery can vary by IDE version - if a template doesn't show up in either picker, the
CLI form above always works, including from each IDE's own integrated terminal.

See [`templates/README.md`](https://github.com/Barbatos-Labs/Barbatos.Wpf/blob/main/templates/README.md) for the full list, folder layout, and
per-template details (including why `--namespace` has to be passed explicitly for the item
templates, and why the project template references the published NuGet.org packages rather
than a path into this repo, so a generated app restores anywhere).

## Repository layout

- `src/` - the libraries, one folder per package.
- `samples/` - one complete sample application per package.
- `tests/` - one unit test project per package.

See each package's own README (linked above) for everything else: quick start, full
feature walkthroughs, and a link to its detailed API reference.

---

## Community

### Maintainers

- Pham The Hung ([@StHung](https://github.com/StHung))

### Support

For support, please open a [GitHub issue](https://github.com/Barbatos-Labs/Barbatos.Wpf/issues/new). We welcome bug reports, feature requests, and questions.

### License

This project is licensed under the terms of the **MIT** open source license. Please refer to the [LICENSE](https://github.com/Barbatos-Labs/Barbatos.Wpf/blob/main/LICENSE.md) file for the full terms.

You can use it in private and commercial projects. Keep in mind that you must include a copy of the license in your project.
