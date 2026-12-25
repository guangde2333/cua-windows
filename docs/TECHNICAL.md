# DSH Windows CUA 旧系统兼容插件 v1.1.0 技术文档

文档日期：2026-12-25（Asia/Shanghai）  
适用发行包：`DSH-CUA-Windows-Legacy-v1.1.0-dsh-0.3.0-rc.5.zip`  
性质：本地自建、**非官方**的配置覆盖 bundle 与未签名 native helper，不是 DeepSeek 官方发布物。

## 1. 结论摘要

| 问题 | 结论 |
| --- | --- |
| DSH 升级到 0.3.0-rc.5 后，原插件是否需要升级？ | **需要。** 原 v1.0.0 的 `engines.dsh` 精确固定为 `0.3.0-rc.4`，在当前 rc.5 被插件管理器以 `incompatible-version` 拒绝。直接使用官方 helper 的基线调用还返回了 `NATIVE_IO`。 |
| 是协议不兼容还是声明过期？ | **两者都要分别处理。** `cua-windows` 的 rc.4→rc.5 官方源码没有协议或实现差异，原声明是过期门槛；但官方随 rc.5 重新打包的 helper 二进制哈希变了，因此本次没有只改版本号，而是用 rc.5 源码重新发布兼容 helper 并重新端到端验证。 |
| 交付的版本是什么？ | `@local/dsh-cua-windows-legacy` **v1.1.0**，`engines.dsh` 精确为 **`0.3.0-rc.5`**。当前 desktop profile 已通过插件管理器重新装配并实测可用。 |
| 改了多少官方 native 源码？ | 只有 3 个文件：`Program.cs`、`WindowCapture.cs`，以及新增的 `LegacyWindowCapture.cs`。其余 rc.5 native 源文件未改；不修改官方安装目录、官方签名 helper 或官方 TypeScript provider。 |
| 哪些系统可用？ | 本包为 Windows x64、.NET Framework 4.8 的 native helper，面向 Windows 10 x64 build **17763 及以上**；build 17763–19040 走 GDI 回退。已在 Windows 10 Enterprise LTSC 2019 10.0.17763.9625 x64 实测。更低版本、x86、原生 ARM64、macOS/Linux/WSL 不在本包支持范围。 |

## 2. DSH 0.3.0-rc.5 兼容性核查

### 2.1 运行环境现场

- DSH 运行目录中的 `@deepseek-ai/dsh/package.json`：`0.3.0-rc.5`。
- Host `Runtime.getVersion` 现场返回：`0.3.0-rc.5`。
- 安装目录中的 `@deepseek-ai/dsh-cua-windows/package.json`：`0.3.0-rc.5`，`native/bin/win-x64/dsh-cua-windows.exe` 大小 808,432 字节，SHA-256 `155EA54DAC1120A497B1F49A3BA3BC3F6BE4C2E5FB63E5EDCB326C34269372A7`。
- 升级前 `plugin_manager.list_bundles`：`@local/dsh-cua-windows-legacy` 为 v1.0.0、`enabled:true`、`source:link:D:\DSH\plugins\computer use\release\dsh-cua-windows-legacy`，但带 `incompatible-version`，要求为 `engines.dsh:"0.3.0-rc.4"`，运行时为 rc.5，`rows:[]`。
- 升级前通过当前 `cua_run_code` 调 `cua.getCapabilities()`：`NATIVE_IO: Writing a helper request failed`。这是 17763 上官方 helper 的基线故障，不是新插件正常工作的证据。

Desktop 安装包的 ASAR 未包含独立的 `docs/` 目录，因此升级指南采用官方仓库的**精确发行 tag** 核验，而非其他版本的文档副本。

### 2.2 官方源码逐文件比较

比较对象是 `deepseek-ai/deepseek-harness` 的两个精确 tag，GitHub 树对象未截断：

| 版本 | tag | commit | git tree |
| --- | --- | --- | --- |
| rc.4 | `dsh-v0.3.0-rc.4` | `22a53e17f6b4c38096bfa655da76c46f2f9887b3` | `c3a6ea175ea2e34870ed22edac4b77df06467397` |
| rc.5 | `dsh-v0.3.0-rc.5` | `42235f1263a2e7bd2e07617d27f498dcbb77a261` | `eeda5a52162f877e505fb195361f0f3798a7da30` |

重点目录 `packages/computer-use/cua-windows/` 的 Git blob SHA 比对：

- rc.4 与 rc.5 各有 **113** 个 blob；**112** 个完全相同。
- 唯一变化是 `package.json`，`diff` 只有一行：`"version": "0.3.0-rc.4"` → `"version": "0.3.0-rc.5"`。构建脚本和依赖声明在两 tag 间未变。
- `native/`：77/77 个 blob 完全相同（其中 `native/entry/` 42/42）；`src/`：8/8 完全相同。协议 schema、native C#、provider TypeScript 均无差异。
- 安装版 rc.5 的 `src/`、`locale/`、README 等 17 个对应文本文件与 rc.5 tag 的 Git blob 哈希一致；安装后的 `package.json` 是发布时把 `workspace:` 依赖规范化为具体版本的正常重写，不是源码变更。

同一 tag 间全仓库树差异为 472 项，其中 450 项是 `package.json`（版本/内部依赖引用刷新），其余 22 项涉及 `packages/shell/tool-pwsh` 的一处实现、终端卡片 UI、测试、fixture 与文档；没有 `computer-use`、插件管理器或 loader 的实现改动。两 tag 都不存在 `docs/upgrade-guide/v0.3.0-rc.4/` 或 `v0.3.0-rc.5/` 指南目录；最新 CUA 迁移指南停在更早版本，rc.4 已在应用范围内。**rc.4→rc.5 没有适用于本 bundle 的额外迁移步骤。**

### 2.3 为什么仍要重新构建，而不是只改 `engines.dsh`

官方 rc.4 签名 helper（前次报告记录）与本次安装的 rc.5 helper 同为 808,432 字节，但 SHA-256 从 `FC1740AF4F1D96B1C04FABA891275AF3DE2B11E5C3ECEFC4D269C2DE36508B1E` 变为 `155EA54DAC1120A497B1F49A3BA3BC3F6BE4C2E5FB63E5EDCB326C34269372A7`。源码相同而制品不同，说明发布链重新构建/签名了二进制。兼容 fork 的正确做法是从 rc.5 源码重新发布自己的 helper，并重新做 rc.5 的加载与调用实测；不是把旧 helper 的兼容声明当成对任何未来版本的保证。

## 3. 本次交付与当前部署

当前 desktop profile 仍通过本地链接使用原路径，升级在**原工作区原位完成**，没有手改 profile 的依赖或 bundle 列表：

- bundle：`D:\DSH\plugins\computer use\release\dsh-cua-windows-legacy`
- helper：`D:\DSH\plugins\computer use\release\cua-windows-legacy-win-x64`
- 发行压缩包：`D:\DSH\plugins\computer use\release\DSH-CUA-Windows-Legacy-v1.1.0-dsh-0.3.0-rc.5.zip`
- 校验文件：压缩包旁的 `.zip.sha256`；压缩包内部的 `SHA256SUMS.txt` 覆盖包内每个文件（除自身）。

发行包是可直接解压的目录布局：

```text
dsh-cua-windows-legacy/           # 可被 DSH 识别为本地 bundle 的目录
  package.json                    # @local/dsh-cua-windows-legacy v1.1.0; engines.dsh=0.3.0-rc.5
  cordis.patch.yml                # 只覆盖内置 cua-windows 行
  locale/{en,zh}.json             # 插件管理器显示文案
  icon.svg
  README.md
  LICENSE
  docs/TECHNICAL.md               # 本文件
cua-windows-legacy-win-x64/       # 完整 39 个运行文件；不能只取 EXE
  dsh-cua-windows.exe
  *.dll, dsh-cua-windows.exe.config, 语言资源子目录
TECHNICAL.md                      # 本文件的包根副本
patches/cua-windows-rc5-legacy-compat.patch
install.ps1                       # 仅复制文件、改写绝对路径；不直接改 DSH profile
SHA256SUMS.txt
```

### 3.1 v1.0.0 → v1.1.0 的实际变更

| 项目 | v1.0.0 | v1.1.0 |
| --- | --- | --- |
| bundle 版本 | 1.0.0 | **1.1.0** |
| `engines.dsh` | `0.3.0-rc.4` | **`0.3.0-rc.5`** |
| 兼容 helper 来源 | rc.4 native 源码 + 三个兼容修改 | **rc.5 native 源码 + 同一组三个兼容修改，重新 publish** |
| 兼容 helper EXE | 800,768 bytes，SHA-256 `BBC1CC8C890AE12F32D9ED205E80DCDEBD3A60D2412BE12C9BB5857DE2158551` | 新构建产物仍为 800,768 bytes，SHA-256 仍为 `BBC1CC8C890AE12F32D9ED205E80DCDEBD3A60D2412BE12C9BB5857DE2158551` |
| bundle 文案 | 写死 rc.4 / Windows 10 17763 | 更新为精确 rc.5、Windows 10 x64 build 17763+；新增本技术文档、许可与源码补丁 |
| 行为代码 | 三个 native 兼容修改 | **与 v1.0.0 无新增行为差异**；rc.4→rc.5 官方 native 源码本来也完全相同，因此重新构建得到相同二进制是预期的确定性结果 |

helper 的 39 个文件逐一与本次全新发布目录做 SHA-256 比较，全部一致；旧 helper 目录里多出的 `dsh-cua-windows.log` 是运行时日志，不进入发行包。

## 4. 相对官方插件所作的改动

### 4.1 配置层：独立 bundle，定向覆盖一行

没有复制或改写官方 `@deepseek-ai/dsh-cua-windows` 的 JS/TS provider。bundle 的 `cordis.patch.yml` 为：

```yaml
- id: cua-windows
  name: '@deepseek-ai/dsh-cua-windows'
  config:
    agentPreset: ptc
    helperPath: 'D:\DSH\plugins\computer use\release\cua-windows-legacy-win-x64\dsh-cua-windows.exe'
```

DSH 的定向 patch 会**整体替换**目标行的 `config`，不是深合并。因此这里显式保留原 `agentPreset: ptc`，只增加官方支持的 `helperPath` 绝对路径。rc.5 provider 的 Config schema 与 rc.4 相同，其他限制沿用默认值。当前 profile 的 `package.json` 原本已有 `@local/dsh-cua-windows-legacy` 的 `link:` 依赖，本次未改该文件；插件管理器重装配返回 `enabled:true, application:"applied", warnings:[]`，随后 list_bundles 显示本地 v1.1.0、`enabled:true, installed:true, overrides:["cua-windows"]` 且无 error。

这一层保留官方 `cua_run_code`/`cua` 对象 API、应用同意卡片、权限页、审计路径与默认 `systemInput:false`（仍由用户在 Computer Use 插件详情页决定是否允许系统键鼠）。

### 4.2 Native：从官方公开 MIT 源码构建的 fork

上游源码为 `packages/computer-use/cua-windows/native/`，rc.5 与 rc.4 的 77 个 native blob 完全相同。除以下三文件外，其余 native 源文件与官方 rc.5 逐字节相同。统一 diff 见发行包 `patches/cua-windows-rc5-legacy-compat.patch`。

| 文件（相对 `native/entry/`） | 官方 rc.5 SHA-256 | 改动后 SHA-256 | 改动概述 |
| --- | --- | --- | --- |
| `Program.cs` | `9131C0F78AAAE05F38FF351A58335CE4EE82F8D26A57732277664030BCFEFA44` | `F067D7D3F3ACAA68ED74D697FF6FD8C10ED4317E25527AA66559DE59011A4946` | 最低系统门槛 19041 → **17763**；低于 17763 仍抛 `UNSUPPORTED`，错误文案说明兼容构建要求 |
| `WindowCapture.cs` | `6CF31438E1B7BA2925C36672DFBA9AF14279F2AB3122F5198616E99976AD5BC5` | `A3A0FAB861B81CA88984414E64F56E07F374F3CF2C62E8A9F4A1DB6A5F2582B4` | 引入 `UseModernCapture`：只在 build ≥19041 且 WGC `IsSupported()` 为真时走上游 WGC；否则走 legacy；`IsSupported` 改为现代或旧版后端可用；`Capture` 按同一选择分派 |
| `LegacyWindowCapture.cs` | 上游不存在 | `12AE14B9C8DC9440C6FCE311730A1C31F5044A3F323FE0F7356587DDCBE7B477` | 新增约 128 行旧系统截图后端 |

`LegacyWindowCapture.cs` 的实现边界：

- 在 worker 线程执行同步 GDI，以免阻塞 helper 的异步消息循环与取消/期限处理；线程临时切到 PerMonitorV2 并在 `finally` 恢复。
- 用 `GetWindowRect` 建全窗口 GDI 位图，调用 `PrintWindow(PW_RENDERFULLCONTENT)`；再裁切到 DWM visible extended-frame bounds，使 PNG 像素和窗口几何/输入坐标一一对应。
- 返回与官方相同的 native 响应形状：PNG、`pixelWidth/pixelHeight`、`windowId`、`bounds`、`coordinateSpace:"window-pixels"`；成功捕获后调用 `window.Observe`。
- 保留最小化窗口 `WINDOW_MINIMIZED` 拒绝、不可用/变化尺寸的 `WINDOW_CHANGED`、会话交互/锁定检查、取消检查、最大响应字节上限与响应大小检查。
- 临时 GDI/Graphics/Stream/位图等资源均有释放路径；非 19041 路径不使用 WGC。

未改动的关键部分：`CuaProtocol` schema/协议、窗口/应用枚举、UIA、输入、授权、剪贴板、官方 TS provider、DSH 安装目录、官方签名 helper 及 profile 的自定义设置。兼容 helper 不是官方 rc.4/rc.5 已签名二进制的替代签名版。

## 5. 适用操作系统、架构与 DSH 版本

| 维度 | 支持/验证状态 |
| --- | --- |
| 已实机验证 OS | **Windows 10 Enterprise LTSC 2019，10.0.17763.9625，x64** |
| 设计适用的旧系统区间 | Windows 10 x64 **build 17763–19040**：显式门槛通过，选择 GDI `PrintWindow` 兼容后端 |
| build ≥19041 的 x64 Windows | helper 继续走上游 Windows Graphics Capture 路径；不是本包的主要用途，本次没有在另一台新系统上做端到端复测 |
| 低于 build 17763 | **不支持**：helper 明确抛 `UNSUPPORTED`，不会退回更老的 GDI 路径 |
| 架构 | 仅打包了 **win-x64**。x86、原生 ARM64 不支持；不要混用其他架构 DLL/EXE。Win11 ARM64 上的 x64 仿真未验证 |
| 运行时前提 | **.NET Framework 4.8**（本机 Release `528049`、版本 `4.8.03761`）；helper 为 net48 framework-dependent 发布，目录内依赖文件必须齐全 |
| macOS / Linux / WSL | 不支持本兼容包。官方 provider 的普通 Linux/macOS 与 WSL 路径不等同于原生 Windows x64；特别是 WSL 的 helper 缓存机制只保留 EXE，多文件发布不能靠它工作 |
| DSH 版本 | **仅精确的 `0.3.0-rc.5`**（Desktop 实际运行版）。`engines.dsh` 精确固定，rc.4、rc.6、0.3.0 正式版、0.4.0 等都会在未重验前被自动拒绝 |

截图能力边界：17763 等旧系统是 GDI PrintWindow 回退，不等价于 WGC。已实测 Electron/DSH 窗口；受 DRM/保护内容、部分 GPU/硬件加速直绘/Composition 表面、游戏、特殊遮挡窗口可能失败或得到黑图；最小化窗口明确拒绝。UAC 安全桌面、锁屏、跨完整性级别操作仍按官方安全模型拒绝。本包不提供绕过这些边界的机制。

## 6. 安装、重定位、验证与回滚

### 6.1 当前机器

已就地升级并装配，无需重复安装。要确认生效，可在 DSH Plugins 看「Windows 桌面助手旧系统兼容」为启用、版本 1.1.0、无版本不兼容错误，再由助手调用 `cua.getCapabilities()`。完整重装/更新文件时，建议先停用使 helper 退出、避免覆盖正在运行而被锁定的 EXE/DLL。

### 6.2 从压缩包部署到当前固定路径

发行包内 YAML 的 `helperPath` 已指向 `D:\DSH\plugins\computer use\release\cua-windows-legacy-win-x64\dsh-cua-windows.exe`。若希望原样部署到同一布局，把 ZIP 解压到 `D:\DSH\plugins\computer use\release`，保持目录名不变即可。不要只解压 EXE；`cua-windows-legacy-win-x64` 整个目录都是运行所需文件。

### 6.3 部署到其他路径（推荐用附带的 PowerShell 脚本）

在目标机器把 ZIP 解压到任意临时目录后，以普通用户运行：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File C:\Temp\dsh-cua-pkg\install.ps1 -Destination 'D:\DSH\plugins\cua-legacy'
```

脚本只做三件事：在 `Destination` 下复制出 `dsh-cua-windows-legacy` 与 `cua-windows-legacy-win-x64`；把**该副本**中 `cordis.patch.yml` 的 `helperPath` 改为副本 helper 的绝对路径（YAML 单引号内转义）；校验路径存在。它**不会**写 DSH 安装目录、profile、注册表、服务或当前进程。已存在的目标目录默认拒绝覆盖；确认不再使用后可加 `-Force` 替换那两个本地目录。路径支持空格；若手工改 YAML，请保持单引号字符串（路径里的单引号写成两个单引号），不要用相对路径。

随后在 DSH「Plugins」加入/选择本地目录：

```text
<Destination>\dsh-cua-windows-legacy
```

或由有权限的助手通过官方 `plugin_manager.install_bundle` 传入该绝对目录。若链接已指向该目录，重新启用以触发重装配；只有插件管理器改 profile。不要把本包复制进 DSH 安装目录的 `@deepseek-ai`，那是官方安装树，升级会被覆盖，也不是本包的支持方式。

### 6.4 安装注意

- 本 helper **未做 Authenticode 代码签名**，不是官方发布；Windows SmartScreen/杀软可能对未知发布者告警。请仅从受信任的本次交付归档取得，先核对哈希；不要为此关闭安全功能。
- 核对 helper EXE 应为 800,768 bytes、SHA-256 `BBC1CC8C890AE12F32D9ED205E80DCDEBD3A60D2412BE12C9BB5857DE2158551`。`Get-FileHash -Algorithm SHA256 -LiteralPath <path>` 可验证；归档可用 `Get-FileHash` 对照同目录 `.zip.sha256`，包内文件对照 `SHA256SUMS.txt`。
- `.NET Framework 4.8` 必须在目标机存在。无需另装 .NET SDK 才能运行已发布 helper；本工作区的 SDK 只用于构建，不进入发行包。/etc 不需要管理员权限、驱动、服务、注册表或计划任务。
- `engines.dsh` 精确 rc.5 是保护性固定，不要为在其他 DSH 版本加载而手动改版号、申请版本豁免或删除检查。应重新核对官方 delta、从目标版本源码重建、跑回归，再发布新 plug-in 版本。
- 只覆盖内置 `cua-windows` 行。若官方 provider 名/config 字段/协议后续改为新名字或删除 `helperPath`，本 bridge 会失效并被拒绝或报错，应停止使用并重新适配。

### 6.5 验证清单

1. 启用后检查插件管理器无 `incompatible-version`，本地 bundle enabled，覆盖 `cua-windows`。
2. 在一个新会话或重新调用时执行 `await cua.getCapabilities()`；当前机器应看到 `platform:"windows"`、`permissions:{accessibility:true, screenRecording:true}`、`sessionLocked:false`、`systemInput:false`、`keyboard:["window"]`，方法清单含 screenshot/typeText/click 等。
3. `cua.listApps()`/`getApp`/`getWindows` 成功；对明确授权窗口读 `getAccessibilityTree` 非空；`getScreenshot()` 返回 PNG，尺寸与 bounds 的像素尺寸一致。
4. 输入类功能首次使用仍遵守应用同意、系统输入偏好和前台规则；不要把 `dispatched:true` 当作实际生效，操作后重新观察目标。

### 6.6 回滚

1. 在 DSH Plugins 停用/移除「Windows 桌面助手旧系统兼容」，或由助手用 `plugin_manager.remove_bundle` 移除 `@local/dsh-cua-windows-legacy`。DSH 会回到内置官方 provider/签名 helper；但在本机 17763 上官方 helper 会恢复原先的 `NATIVE_IO` 不可用状态；回滚不是修复旧系统。
2. 停用后可删除自行解压的两目录。当前原位升级备份保存于工作区 `research\backups\v1.1.0-upgrade`（v1.0.0 bundle/helper 与升级前 profile 文件副本）。不建议整体覆盖已变化的 profile；优先插件管理器操作。v1.0.0 只适用于 rc.4，不能用于 rc.5。

## 7. 本次验证记录（2026-12-25）

### 7.1 构建

- 工具：工作区已解压的官方 .NET SDK **10.0.405**，`win-x64`，项目 `research/cua-windows-compat/native/entry/CuaWindows.csproj`，其 native 源与 rc.5 tag 逐文件核对（只差上表三文件）。NuGet/缓存均在 research 内，未安装系统 SDK/运行时。
- 命令要点：`dotnet publish ... --configuration Release --runtime win-x64 --no-restore --output research\artifacts\rc5 -p:EnableWindowsTargeting=true`；退出码 0，本次耗时 **27.91 s**。
- 新输出目录 39 个文件、4,938,354 bytes；EXE 800,768 bytes，SHA-256 `BBC1…8551`，与升级前 helper 完全相同。重新发布目录逐文件对照已部署 helper 的 39 个文件，无缺失、无差异（部署目录仅多一个运行时日志）。

### 7.2 rc.5 运行与端到端

- `plugin_manager.set_bundle` 启用 `@local/dsh-cua-windows-legacy`：`enabled:true, changed:false, application:"applied", warnings:[]`。
- 重新 list_bundles：`@local/dsh-cua-windows-legacy` version **1.1.0**、`enabled:true, installed:true, overrides:["cua-windows"]`，无 error。升级前同一项有 `incompatible-version` 且 rows 为空。
- 通过 rc.5 内置 provider 加载本兼容 helper 后，在新 PTC 环境实际调用：
  - `cua.getCapabilities()` 成功：见 6.5 预期值；不再出现 `NATIVE_IO`。
  - `cua.listApps()` 成功返回运行中应用（含 DeepSeek Harness、Explorer、Task Manager 等）。
  - `cua.getApp(<DeepSeek Harness.exe>)` 成功；`app.getWindows()` 返回当前 DSH 可见窗口，一例 title 为当前会话标题，bounds `{x:42,y:0,width:1282,height:729}`。
  - 对该窗口 `getAccessibilityTree({maxElements:80,maxDepth:5})` 成功返回非空 UIA 树，根为 focused Window，含预期标题及截断标记。
  - 对该窗口 `getScreenshot()` 返回真实 PNG 附件，宽 1282、高 729，与 bounds 一致；内存中的显示图确实包含完整 DSH 界面，不是全黑/空帧。未把含会话内容的截图放入公共文档或发行包。

### 7.3 范围与残余风险

- 本次 rc.5 端到端重新覆盖的是：加载/覆盖生效、能力查询、应用枚举/授权对象、窗口枚举、UIA 读、GDI PNG 截图。
- 未在 rc.5 重新逐项走查 `paste/scroll/drag/activate/show/launchApp` 等输入和前台动作，也未在另一台新 Windows 验证 WGC 路径。理由是 rc.5 `cua-windows` TS 源码与 rc.4 逐文件相同、native 源相同、重新发布 helper 的 EXE 哈希与 v1.0.0 相同；v1.0.0 报告中原生协议探测与 WinForms fixture 对 UIA/click/typeText/pressKey/screenshot 的既有证据仍对应同一 helper 二进制。此推论不等于对新版所有交互做了新一轮实机覆盖；首次在生产应用使用输入操作仍应小幅、可撤销并重新观察。
- 旧系统 GDI 固有限制、未签名及非官方性质不因本次升级消失；DSH 后续版本不自动保证兼容。

## 8. 升级工作量与费用估算

计价口径：DeepSeek 官方《模型 & 价格》页面（2026-12-25 查阅）。`deepseek-flash` 当前为 DeepSeek-V4.1-Flash-1214；**空闲（非高峰）**人民币刊例价：缓存命中输入 **¥0.02/百万 tokens**、缓存未命中输入 **¥1/百万 tokens**、输出 **¥4/百万 tokens**。高峰为北京时间周一至周五（不含法定节假日）9:00–12:00、14:00–18:00，其余含周末/法定节假日全天为空闲；本任务约 12:37 开始，按用户要求统一用非高峰价估算。价格来源：<https://api-docs.deepseek.com/zh-cn/quick_start/pricing>。

本次完整路径（核对两版官方源码、现场基线、重新构建、原位装配、rc.5 实测、文档/安装脚本/打包校验）从 2026-12-25 12:37:49 开始；截至本文档校核节点，实际模型用量与等效用费为：

<!-- USAGE_SNAPSHOT_START -->
日志快照时间：**2026-12-25 12:58:38（Asia/Shanghai）**，即任务开始后的 **20 分 49 秒**；本次会话已记录的 72 条 assistant 用量合计：

| 计费项 | 实际 tokens | 非高峰单价（¥/百万） | 小计（元） |
| --- | ---: | ---: | ---: |
| 缓存未命中输入 | 163,002 | 1.00 | 0.163002 |
| 缓存命中输入 | 10,315,520 | 0.02 | 0.2063104 |
| 输出（含思考/工具调用文本，由服务计费口径给出） | 73,676 | 4.00 | 0.294704 |
| **合计** | **10,552,198** | — | **0.6640164 ≈ ¥0.66** |

其中缓存命中输入占全部提示输入约 98.44%。这是**打包与最终归档校验之前**的会话日志计数快照，之后还会产生少量收尾、复核与交付消息 tokens，因此最终等效估算可表述为约 **¥0.7**；不是实际充值或账单金额。耗时量级约半小时，完整可复现升级加文档/打包的规划预算可四舍五入为 **¥1**。
<!-- USAGE_SNAPSHOT_END -->

计算方式：`未命中输入 tokens/1,000,000×¥1 + 缓存命中 tokens/1,000,000×¥0.02 + 输出 tokens/1,000,000×¥4`。这是按单次会话用量折算的模型 API 刊例价估算，不是 DeepSeek 账单截图，也不含可能另行计费的官方价格页 Search/Fetch 或账户折扣；缓存是否命中由服务实际记录决定。若采用“只改版本声明、不重建不复测”的捷径，约 10–15 分钟即可完成文件编辑，但不能覆盖官方二进制重建和 rc.5 回归风险，本交付没有采用该捷径。完整升级的规划量级约 **30–60 分钟、非高峰 Flash 约 ¥0.5–¥1.5**；上列本次会话实际数是更精确的参照。

## 9. 关键文件与审计来源

- 官方仓库精确 tag：<https://github.com/deepseek-ai/deepseek-harness/tree/dsh-v0.3.0-rc.5/packages/computer-use/cua-windows>；rc.4 将 tag 换为 `dsh-v0.3.0-rc.4`。
- 官方 DeepSeek Harness `cua-windows` README 的 Setup：`helperPath` 是既有绝对路径配置入口；签名 helper 仅由官方发布链产生，手工构建为未签名。
- 工作区证据：`research/release-tree-diff.json`（源码树/指南差异）、`research/upstream-releases/`（精确 tag 清单等）、`research/cua-windows-compat/native/entry/`（兼容源码）、`research/artifacts/rc5-build.log`（构建）、`research/backups/v1.1.0-upgrade/`（回滚备份）。这些是研发审计材料，不全部打入运行发行包。
- 包内 `SHA256SUMS.txt` 是 payload 的逐文件完整性清单；压缩包本身的 SHA-256 位于归档旁 `.zip.sha256`，并在交付消息中报告。
