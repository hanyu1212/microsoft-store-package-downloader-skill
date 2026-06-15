# Microsoft Store 完整安装包下载 Skill

[English](README.md) | [简体中文](README.zh-CN.md)

这是一个 Codex Skill，用于从微软官方服务下载 Microsoft Store 应用的完整原始安装包，而不是约 1 MB 的 Store Installer 在线引导器。

它会根据 Microsoft Store Product ID 查询微软目录与更新服务，从微软 Delivery Optimization CDN 下载签名包，验证 Authenticode 数字签名，并生成 SHA-256 哈希和离线安装脚本。

## 功能

- 下载微软 FE3 服务返回的 `.msix`、`.msixbundle`、`.appx` 和 `.appxbundle` 文件。
- 保留返回结果中的 neutral 包和与所选架构匹配的包，但不保证自动解析或补齐全部依赖。
- 可按 `x64`、`x86`、`arm64`、`arm` 筛选，或选择 `all`；实际可用架构由应用发布者决定。
- 仅从 `delivery.mp.microsoft.com` 及其子域名下载安装包文件。
- 下载后要求 `Get-AuthenticodeSignature` 返回 `Valid`，并计算 SHA-256；这不等于单独确认签名者一定是 Microsoft 或 OpenAI。
- 生成 `package-manifest.json` 和 `install.ps1`；移动使用时应保持整个输出目录及其中的包文件不变。
- 默认使用 OpenAI Codex Product ID `9PLM9XGG6VKS`，也可以通过 `-ProductId` 覆盖。

## 安装 Skill

将仓库克隆到 Codex Skills 目录：

```powershell
git clone https://github.com/hanyu1212/microsoft-store-package-downloader-skill.git `
  "$env:USERPROFILE\.codex\skills\microsoft-store-package-downloader"
```

安装后重启 Codex。

## 在 Codex 中使用

```text
使用 $microsoft-store-package-downloader 下载 Codex x64 完整 MSIX 安装包。
```

下载其他 Microsoft Store 应用：

```text
使用 $microsoft-store-package-downloader 下载 Product ID 为 9XXXXXXXXXXX 的完整安装包。
```

## 直接运行脚本

```powershell
powershell -NoProfile -ExecutionPolicy Bypass `
  -File .\scripts\download-store-package.ps1 `
  -ProductId 9PLM9XGG6VKS `
  -Architecture x64 `
  -OutputDirectory .\microsoft-store-downloads
```

输出目录会包含官方签名安装包、JSON 清单和 `install.ps1`。检查文件后运行：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass `
  -File .\microsoft-store-downloads\install.ps1
```

## 平台范围

- 本 Skill **仅支持 Windows**。
- Microsoft Store 使用 Windows 的 MSIX/APPX 分发体系。
- 本 Skill 不能下载 macOS 的 `.dmg` 或 `.pkg` 文件。
- 若需要下载 Mac 版应用，应从该产品的 macOS 官方发布渠道获取，并单独建立一个 macOS 下载 Skill。

## 重要说明

- 本项目不会下载约 1 MB 的 Store Installer 引导器，而是下载微软更新服务提供的完整应用包。
- 应用可用性、账户授权、地区限制和软件许可仍然有效。
- 微软可能随时调整未公开的 Store 或 FE3 服务行为。
- 本项目与 Microsoft、OpenAI 均无隶属或官方合作关系。

## 来源与署名

FE3 请求模板和设备令牌处理来自 [StoreDev/StoreLib](https://github.com/StoreDev/StoreLib)，使用 Mozilla Public License 2.0。对应参考源码和许可证保留在 `references/storelib/`。

## 许可证

Mozilla Public License 2.0，详见 [LICENSE](LICENSE)。
