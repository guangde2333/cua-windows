# 非官方声明与许可说明

本仓库是面向旧版 Windows 10 x64 的独立社区兼容分支，**不是 DeepSeek 官方发布物**。DeepSeek、DSH 等名称仅用于说明兼容对象和来源，不表示官方认可、赞助或背书。

## 上游与修改

- 兼容对象为 `deepseek-ai/deepseek-harness` 的发行 tag `dsh-v0.3.0-rc.5`，重点是 `packages/computer-use/cua-windows/`。
- 上游 native 源码采用 MIT 许可。本仓库保留原 [LICENSE](LICENSE)（`Copyright (c) 2026 DeepSeek`）及适用声明，并按同一 MIT 许可提供本兼容分支的修改；没有改写官方安装目录、官方签名 helper 或官方 TypeScript provider。
- 三个 native 源文件（`Program.cs`、`WindowCapture.cs` 及新增的 `LegacyWindowCapture.cs`）的兼容修改由 [补丁](release/patches/cua-windows-rc5-legacy-compat.patch) 记录。其余 native 源文件沿用同一 rc.5 tag。
- 发布归档中的 `dsh-cua-windows.exe` 为本兼容分支自行构建的未签名二进制，不是 DeepSeek 签名发布的 helper。

## 使用条款

本仓库及本分支自身不另设限制 MIT 许可权利的专有最终用户协议（EULA），也不对原 MIT 许可增加限制。软件按“现状”提供，不附带任何明示或默示担保；具体免责声明见 [LICENSE](LICENSE)。

但发布归档还包含独立的第三方运行时库，它们各自保留自己的许可条款；这些条款不因本仓库的 MIT 声明而改变。尤其是 Json.More.Net、JsonPointer.Net、JsonSchema.Net 的 NuGet 二进制以 `OSMFEULA.txt` 发布，详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 及 [licenses/](licenses/)。如需商业部署或再次分发，请先确认这些条款和您的实际使用场景。本说明不是法律意见。

## 再分发时应保留的材料

请同时保留本仓库的 [LICENSE](LICENSE)、[NOTICE.md](NOTICE.md)、[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 和 [licenses/](licenses/)；发布归档内部还保留了 bundle 自带的 `LICENSE` 与 `SHA256SUMS.txt`。不要删除第三方 DLL、许可文本或更改作者/来源标识来误导接收者。
