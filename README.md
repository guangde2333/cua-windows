# DSH Windows CUA Legacy Compat

面向旧版 Windows 10 x64 的 **DSH Computer Use 兼容插件**：保留官方 provider 和权限模型，只在需要旧系统回退的场景把桌面 helper 指向本地构建的兼容版本。

> **非官方项目。** 本项目是独立维护的兼容分支，不是 DeepSeek 官方发布物，也未获得 DeepSeek 背书。兼容 helper 未做 Authenticode 签名，Windows 可能显示“未知发布者”。

## 当前版本

| 项目 | 值 |
| --- | --- |
| Bundle | `@local/dsh-cua-windows-legacy` **1.1.0** |
| DSH 兼容范围 | **仅精确版本 `0.3.0-rc.5`** |
| 目标平台 | Windows x64；Windows 10 build **17763–19040** 使用 GDI 回退 |
| 实机验证 | Windows 10 Enterprise LTSC 2019 **10.0.17763.9625 x64** + DSH 0.3.0-rc.5 |
| 运行时前提 | .NET Framework 4.8；不能只取 EXE，必须保留 helper 目录内的全部 39 个文件 |
| 发布归档 | `DSH-CUA-Windows-Legacy-v1.1.0-dsh-0.3.0-rc.5.zip`，2,109,801 字节 |
| 归档 SHA-256 | `ff3c7c53a35474810cbef6fc7f799c40c12f9c07a89b8b210028cb2dd2b4f171` |

完整兼容性说明、源码差异、构建与端到端验证记录、安装、重定位和回滚步骤见 [技术文档](docs/TECHNICAL.md)。

## 文件清单

- [发布归档](dist/DSH-CUA-Windows-Legacy-v1.1.0-dsh-0.3.0-rc.5.zip) 与 [SHA-256 校验文件](dist/DSH-CUA-Windows-Legacy-v1.1.0-dsh-0.3.0-rc.5.zip.sha256)：归档内共 51 个文件，其中 39 个 helper 运行文件、8 个 bundle 文件、补丁、安装脚本、技术文档及逐文件清单 `SHA256SUMS.txt`。
- [技术文档](docs/TECHNICAL.md)：部署、限制、兼容性核查、回滚及验证证据。
- [安装脚本](release/install.ps1)：仅在指定目录解出 bundle/helper 并把**副本**的 `helperPath` 改写为该目录的绝对路径；不直接改 DSH profile。
- [源码补丁](release/patches/cua-windows-rc5-legacy-compat.patch)：相对上游 `dsh-v0.3.0-rc.5` 的三个 native 文件改动。
- [许可](LICENSE)、[非官方与许可说明](NOTICE.md)、[第三方声明](THIRD_PARTY_NOTICES.md) 以及 [随附许可文本](licenses/)。
- `release/` 是已校验归档的解压内容，便于审阅文本、补丁和运行安装脚本。

## 快速开始

建议从本仓库的 GitHub Releases 下载归档和 `.zip.sha256`，并先校验完整性。以下命令假定已把归档下载到当前目录：

```powershell
$zip = 'DSH-CUA-Windows-Legacy-v1.1.0-dsh-0.3.0-rc.5.zip'
$actual = (Get-FileHash -LiteralPath $zip -Algorithm SHA256).Hash.ToLowerInvariant()
$expected = ((Get-Content -LiteralPath "$zip.sha256" -Raw).Trim() -split '\s+')[0].ToLowerInvariant()
if ($actual -ne $expected) { throw 'SHA-256 不匹配，请停止使用该文件。' }

Expand-Archive -LiteralPath $zip -DestinationPath C:\Temp\dsh-cua-pkg
powershell -NoProfile -ExecutionPolicy Bypass -File C:\Temp\dsh-cua-pkg\install.ps1 -Destination 'D:\DSH\plugins\cua-legacy'
```

然后在 DSH 的 Plugins 页面把 `D:\DSH\plugins\cua-legacy\dsh-cua-windows-legacy` 添加/选择为本地 bundle，或按技术文档通过有权限的插件管理器装配。安装脚本不会直接修改 DSH profile。

## 边界与安全

- 仅用于精确匹配的 DSH `0.3.0-rc.5`。不要为其他 DSH 版本改版本号、删除引擎检查或申请版本豁免；应重新核对上游源码、构建并回归后再发新版本。
- GDI `PrintWindow` 是旧系统回退，不等价于 Windows Graphics Capture。受 DRM、部分 GPU/硬件加速直绘、游戏、特殊遮挡等影响，截图可能失败或为黑图；最小化窗口会被拒绝。
- 保留官方 provider、应用同意、前台规则、审计及权限模型；不要关闭系统安全功能。
- 归档由原作者使用 rc.5 官方源码重新构建并实机验证。仓库中的 `release/` 仅是该归档的展开内容；未重新编译或替换二进制。

## 许可与第三方依赖

上游 DeepSeek Harness 的 native 源码采用 MIT 许可，本兼容分支保留其版权与许可声明，并按 MIT 提供修改。helper 还随附第三方运行时库（Humanizer、json-everything、WindowsAPICodePack 和多个 Microsoft .NET 包）。其中 **Json.More.Net、JsonPointer.Net、JsonSchema.Net 的 NuGet 二进制附带 `OSMFEULA.txt`（Open Source Maintenance Fee Agreement）**，并非单纯的 MIT 文本；其对符合条件的高营收商业使用提及维护费。再分发或商业使用前请阅读 [第三方声明](THIRD_PARTY_NOTICES.md) 和随附许可原文，必要时自行向上游确认。本项目不提供法律意见。

本项目自身不附加限制 MIT 权利的额外 EULA。再分发时请保留 [LICENSE](LICENSE)、[NOTICE.md](NOTICE.md)、[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 及 [licenses/](licenses/)。
