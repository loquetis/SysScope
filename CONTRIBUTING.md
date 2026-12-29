# Contributing to SysScope

Thanks for helping improve SysScope. Please follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Report bugs and suggest features

Use [GitHub Issues](https://github.com/loquetis/SysScope/issues):

- **Bugs:** open a bug report. Include the SysScope version, Windows version, steps to reproduce, expected and actual behavior, and any logs or screenshots that help.
- **Features:** open a feature request. Describe the problem, the change you want, and any alternatives you considered.

Do not open a public issue for a security problem. Follow [SECURITY.md](SECURITY.md) instead.

## Development workflow

1. Fork [loquetis/SysScope](https://github.com/loquetis/SysScope) and clone your fork.
2. Create a branch from `main` for your change.
3. Make the change, then build and test (see below).
4. Push the branch to your fork and open a pull request against `main`.
5. Fill in the pull request template: summary, related issue, type of change, and testing done.

Keep pull requests focused. Match the existing C# style in the file you edit.

## Build, run, and test

SysScope is a .NET 8 solution (`SysScope.sln`) with:

- `src/SysScope.Core` — inventory, parsing, and export logic (`net8.0`)
- `src/SysScope.App` — Windows Forms desktop app (`net8.0-windows`)
- `tests/SysScope.Core.Tests` — xUnit tests

Install the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0). Building the Windows Forms app on a non-Windows OS needs Windows targeting enabled (the app project already sets `EnableWindowsTargeting`). Running the app requires Windows 10 or Windows 11, 64-bit.

From the repository root:

```bash
dotnet test -c Release
dotnet publish src/SysScope.App/SysScope.App.csproj -c Release -r win-x64 --self-contained -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:EnableCompressionInSingleFile=true -p:EnableWindowsTargeting=true -o artifacts/publish
```

The published executable is `artifacts/publish/SysScope.exe`. On Windows you can also run the published app, or start it with demo data:

```text
SysScope.exe
SysScope.exe --demo
```

`--demo` fills the window with fictional machines and does not query a real PC.

## Coding style

- Target .NET 8 with nullable reference types and implicit usings enabled.
- Treat warnings as errors (`TreatWarningsAsErrors` is set on every project).
- Keep changes consistent with nearby code: file-scoped namespaces, clear type names, and xUnit facts in `tests/SysScope.Core.Tests`.
- Prefer a failing test when you fix parsing, formatting, or collection behavior in `SysScope.Core`.

## Code of Conduct

This project follows the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md). By participating, you agree to uphold it.
