# 第三方组件与许可声明

本文档由发布归档的内容与构建所用 NuGet 缓存核对整理，用来补充归档中 bundle 的 MIT `LICENSE`。它不是法律意见；条款以各上游项目的原始许可文本为准。

## 随二进制发布的运行时包

下表只列实际随 helper 发布的库。`Microsoft.NETFramework.ReferenceAssemblies`、`Polyfill`、`PolySharp`、`Microsoft.Windows.SDK.Contracts` 等是构建期依赖或引用，不作为单独的运行时程序集列入。发布程序集映射与版本来自 `CuaWindows.csproj` / `packages.lock.json` 和 NuGet 包元数据。

| NuGet 包 | 版本 | 随附程序集/资源 | 包元数据中的许可 |
| --- | --- | --- | --- |
| Humanizer.Core | 3.0.10 | `Humanizer.dll` | MIT（表达式） |
| Json.More.Net | 3.0.1 | `Json.More.dll` | `OSMFEULA.txt` |
| JsonPointer.Net | 7.0.2 | `JsonPointer.Net.dll` | `OSMFEULA.txt` |
| JsonSchema.Net | 9.4.0 | `JsonSchema.Net.dll` | `OSMFEULA.txt` |
| Microsoft.Bcl.AsyncInterfaces | 11.0.0 | `Microsoft.Bcl.AsyncInterfaces.dll` | MIT（表达式） |
| System.Buffers | 4.6.1 | `System.Buffers.dll` | MIT（表达式） |
| System.Collections.Immutable | 10.0.5 | `System.Collections.Immutable.dll` | MIT（表达式） |
| System.CommandLine | 2.0.14 | `System.CommandLine.dll`、各语言资源 DLL | MIT（表达式） |
| System.ComponentModel.Annotations | 5.0.0 | `System.ComponentModel.Annotations.dll` | MIT（文件 `LICENSE.TXT`） |
| System.IO.Pipelines | 11.0.0 | `System.IO.Pipelines.dll` | MIT（表达式） |
| System.Memory | 4.6.3 | `System.Memory.dll` | MIT（表达式） |
| System.Numerics.Vectors | 4.6.1 | `System.Numerics.Vectors.dll` | MIT（表达式） |
| System.Runtime.CompilerServices.Unsafe | 6.1.2 | `System.Runtime.CompilerServices.Unsafe.dll` | MIT（表达式） |
| System.Text.Encodings.Web | 11.0.0 | `System.Text.Encodings.Web.dll` | MIT（表达式） |
| System.Text.Json | 11.0.0 | `System.Text.Json.dll` | MIT（表达式） |
| System.Threading.Tasks.Extensions | 4.6.3 | `System.Threading.Tasks.Extensions.dll` | MIT（表达式） |
| WindowsAPICodePack | 8.0.15.2 | `Microsoft.WindowsAPICodePack*.dll`（6 个） | MIT（文件 `License.md`） |

`dsh-cua-windows.exe`、`dsh-cua-windows.exe.config`、`CuaProtocol.dll`、`CuaProtocol.pdb` 及其余 native 代码来自 DeepSeek Harness rc.5 的 MIT 源码/本分支构建，见根 [LICENSE](LICENSE) 和 [NOTICE.md](NOTICE.md)。

## MIT 组件

上表中标注 MIT（表达式）的 NuGet 包在其 `.nuspec` 中声明 `MIT`。其版权元数据为：

- Humanizer.Core 3.0.10：`Copyright (c) .NET Foundation and Contributors`；作者 Claire Novotny、Mehdi Khalili。
- Microsoft.Bcl.AsyncInterfaces 11.0.0、System.Buffers 4.6.1、System.Collections.Immutable 10.0.5、System.CommandLine 2.0.14、System.IO.Pipelines 11.0.0、System.Memory 4.6.3、System.Numerics.Vectors 4.6.1、System.Runtime.CompilerServices.Unsafe 6.1.2、System.Text.Encodings.Web 11.0.0、System.Text.Json 11.0.0、System.Threading.Tasks.Extensions 4.6.3：NuGet 元数据版权为 `© Microsoft Corporation. All rights reserved.`。

这些组件所适用的 MIT 许可全文及相应版权声明集中保存在 [MIT-runtime-dependencies.txt](licenses/MIT-runtime-dependencies.txt)。

System.ComponentModel.Annotations 5.0.0 的原始 [LICENSE.TXT](licenses/System.ComponentModel.Annotations-5.0.0-LICENSE.TXT) 与随包 [THIRD-PARTY-NOTICES.TXT](licenses/System.ComponentModel.Annotations-5.0.0-THIRD-PARTY-NOTICES.TXT) 一并保留。WindowsAPICodePack 8.0.15.2 的原始 [License.md](licenses/WindowsAPICodePack-LICENSE.md) 也已原样保留，其中版权为 Microsoft Corporation 及 Peter William Wagner 的修改。

## json-everything 的 OSMF 二进制协议

Json.More.Net 3.0.1、JsonPointer.Net 7.0.2、JsonSchema.Net 9.4.0 均来自 json-everything。三者 NuGet 包中的 `OSMFEULA.txt` 内容相同，原文见 [json-everything-OSMFEULA.txt](licenses/json-everything-OSMFEULA.txt)。需要特别注意：

- 这是针对 **Binary Release** 的 Open Source Maintenance Fee Agreement，不是普通的 MIT 许可全文。协议自述：源代码按 MIT 许可；年毛收入达到或超过 10,000 美元且从事创收活动的用户可能需支付维护费；EULA 同时明确不额外限制按 MIT/OSI 许可再分发或自行编译的权利。
- 归档中放置的是上游 **预编译 DLL**，不是本项目自行从这些项目源码重编译的版本。本仓库无法替使用者判断是否触发该费用。
- 如果您的部署或再分发政策不接受该协议，应在发布/使用前自行评估并从 json-everything 的 MIT 源码重建相应依赖；这会改变 helper 的二进制及校验值，需要重新测试并发布新版本。本次上传保留原归档哈希，未重新编译这些 DLL。
- 本仓库只转录上游随包提供的许可文本，不对您的费用、税务或再分发合规作保证。

## 完整性

辅助许可文件不改变 `dist/` 中原归档的字节内容。归档的 SHA-256 仍以 `.zip.sha256` 为准，归档内逐文件哈希以 `SHA256SUMS.txt` 为准。
