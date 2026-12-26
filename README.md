# Quickstart WinUI 3

[![Release](https://github.com/fastforgedev/quickstart-winui3/actions/workflows/release.yml/badge.svg)](https://github.com/fastforgedev/quickstart-winui3/actions/workflows/release.yml)

Minimal [WinUI 3](https://learn.microsoft.com/windows/apps/winui/winui3/) (Windows App SDK / .NET) quickstart template preconfigured for building, packaging, and publishing with [Fastforge](https://fastforge.dev).

## What's Included

- WinUI 3 desktop app (`QuickstartWinUI3.csproj`, `Package.appxmanifest`, `App.xaml`, `MainWindow.xaml`)
- [`.fastforge/config.yaml`](.fastforge/config.yaml) project metadata & icon (`assets/icon.png`)
- [`.github/workflows/release.yml`](.github/workflows/release.yml) GitHub Actions workflow using `fastforgedev/actions/setup@main`, `fastforgedev/actions/package@main`, and `fastforgedev/actions/publish@main`

## Local Usage

```powershell
fastforge package `
  --platform windows `
  --targets exe,msix,zip `
  --flutter-build-args project=QuickstartWinUI3.csproj,configuration=Release,platform=x64,runtime-identifier=win-x64,self-contained=true
```

## CI/CD with GitHub Actions

- Every push to `main` and pull request builds and packages Windows `exe` (Inno Setup), `msix`, and `zip` artifacts on `windows-latest`.
- Pushing a version tag (`git tag v0.1.0 && git push origin v0.1.0`) automatically publishes all packaged artifacts to GitHub Releases.

## Documentation

- [Fastforge .NET Builder Guide](https://github.com/fastforgedev/fastforge/blob/main/docs/en/builders/dotnet.md)
- [Fastforge GitHub Actions](https://github.com/fastforgedev/actions)

## License

[MIT](LICENSE)
