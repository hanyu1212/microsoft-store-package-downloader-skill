---
name: microsoft-store-package-downloader
description: Download complete, original Windows Microsoft Store application packages and candidate dependency packages returned by Microsoft as signed MSIX, MSIXBundle, APPX, or APPXBundle files by Product ID, with OpenAI Codex Product ID 9PLM9XGG6VKS built in. Use when a Windows user cannot use the Microsoft Store client, explicitly wants the full or offline installer rather than a bootstrapper, provides an apps.microsoft.com URL or Product ID, or needs a transferable package installable with Add-AppxPackage. Do not use for macOS DMG or PKG downloads.
---

# Microsoft Store Package Downloader

Download complete application packages from Microsoft's Display Catalog, FE3 update service, and Delivery Optimization CDN. Do not use the small `get.microsoft.com` Store Installer bootstrapper.

This skill is Windows-only. If the user requests a macOS `.dmg` or `.pkg`, explain that Microsoft Store Product IDs and MSIX packages do not apply and use the product's official macOS distribution channel instead.

## Workflow

1. Extract the Product ID from the request or Store URL.
2. Default to Codex Product ID `9PLM9XGG6VKS` when the user asks for Codex without supplying an ID.
3. Run the bundled downloader:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/download-store-package.ps1 `
  -ProductId 9PLM9XGG6VKS `
  -Architecture x64 `
  -OutputDirectory "<output-directory>"
```

4. Keep all downloaded application and dependency packages together with `package-manifest.json` and `install.ps1`.
5. Report each package path, size, SHA-256, signer, and signature status.
6. Do not install unless the user explicitly requests installation. To install after confirmation:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "<output-directory>\install.ps1"
```

## Product ID Rules

- Standard Store IDs contain 12 letters or digits.
- IDs beginning with `XP` may contain 14 letters or digits.
- For `https://apps.microsoft.com/detail/9plm9xgg6vks`, use `9PLM9XGG6VKS`.

## Package Requirements

- Return actual `.msix`, `.msixbundle`, `.appx`, or `.appxbundle` files, never only an installer bootstrapper.
- Accept package URLs only from `*.delivery.mp.microsoft.com`.
- Require a valid Authenticode package signature and calculate SHA-256.
- Preserve publisher signatures. Never unpack, modify, repackage, re-sign, or bypass certificate checks.
- From the FE3 results, retain neutral packages and packages matching the requested architecture. Do not claim that this resolves every dependency. Default to `x64`, or use `arm64` on ARM64 Windows.
- Explain that some Store products require account entitlement or a license and may not support offline sideloading even when package files are available.

## Bundled Protocol Files

The FE3 request templates and device token are derived from StoreDev/StoreLib under MPL-2.0. Keep `references/storelib/LICENSE` and the attribution comment in the downloader when modifying this skill.
