# Microsoft Store Package Downloader Skill

[English](README.md) | [简体中文](README.zh-CN.md)

A Codex skill for downloading complete, original Microsoft Store packages
instead of the small Store Installer bootstrapper.

It resolves a Microsoft Store Product ID through Microsoft's catalog and
update services, downloads the matching signed package files from Microsoft's
Delivery Optimization CDN, verifies their Authenticode signatures, and writes
SHA-256 hashes plus an offline installation script.

## Features

- Downloads `.msix`, `.msixbundle`, `.appx`, and `.appxbundle` files.
- Includes architecture-neutral dependencies when Microsoft returns them.
- Supports `x64`, `x86`, `arm64`, `arm`, or all architectures.
- Restricts package downloads to `*.delivery.mp.microsoft.com`.
- Verifies package signatures before reporting success.
- Generates `package-manifest.json` and a portable `install.ps1`.
- Defaults to the OpenAI Codex Product ID: `9PLM9XGG6VKS`.

## Install The Skill

Clone this repository into your Codex skills directory:

```powershell
git clone https://github.com/hanyu1212/microsoft-store-package-downloader-skill.git `
  "$env:USERPROFILE\.codex\skills\microsoft-store-package-downloader"
```

Restart Codex after installation.

## Use In Codex

```text
Use $microsoft-store-package-downloader to download the complete Codex x64 MSIX package.
```

For another Store application:

```text
Use $microsoft-store-package-downloader to download the complete package for Product ID 9XXXXXXXXXXX.
```

## Run Directly

```powershell
powershell -NoProfile -ExecutionPolicy Bypass `
  -File .\scripts\download-store-package.ps1 `
  -ProductId 9PLM9XGG6VKS `
  -Architecture x64 `
  -OutputDirectory .\microsoft-store-downloads
```

The output directory contains the signed package files, a JSON manifest, and
`install.ps1`. Review the files before installing:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass `
  -File .\microsoft-store-downloads\install.ps1
```

## Important Notes

- This skill is Windows-only. Microsoft Store packages use the Windows
  MSIX/APPX distribution system. It does not download macOS `.dmg` or `.pkg`
  installers.
- This project does not download the approximately 1 MB Store Installer
  bootstrapper. It downloads the complete application package exposed by
  Microsoft's update service.
- Package availability, account entitlement, regional restrictions, and
  application licensing still apply.
- Microsoft can change undocumented Store and FE3 service behavior without
  notice.
- This project is not affiliated with Microsoft or OpenAI.

## Attribution

The FE3 request templates and device token handling are derived from
[StoreDev/StoreLib](https://github.com/StoreDev/StoreLib), licensed under the
Mozilla Public License 2.0. The corresponding source reference and license are
kept in `references/storelib/`.

## License

Mozilla Public License 2.0. See [LICENSE](LICENSE).
