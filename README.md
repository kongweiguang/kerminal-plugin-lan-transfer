<!-- @author kongweiguang -->

<p align="center">
  <img src="assets/readme/hero.svg" width="100%" alt="局域网文件传输 — 在 Kerminal 侧栏选中目录，局域网设备扫码或打开链接即可在浏览器中浏览、上传与下载文件">
</p>

<p align="center">
  <a href="#快速开始">快速开始</a> ·
  <a href="#核心功能">核心功能</a> ·
  <a href="#工作原理">工作原理</a> ·
  <a href="#安全边界">安全边界</a> ·
  <a href="#平台与兼容性">平台与兼容性</a> ·
  <a href="#从源码构建">从源码构建</a> ·
  <a href="SECURITY.md">安全说明</a>
</p>

**局域网文件传输（LAN File Transfer）** 是一款 [Kerminal](https://github.com/kongweiguang/Kerminal) 外部插件（Rust Sidecar）。在 Kerminal 原生侧栏选中本机目录后，插件会在本地启动一个轻量的局域网 HTTP 服务；同一网络下的手机、平板或其他电脑无需安装客户端，扫码或打开链接就能直接浏览、上传和下载文件。

---

## 快速开始

### 1. 安装插件

- **市场安装（推荐）**：打开 Kerminal，进入「设置 → 插件 → 市场」，搜索 **局域网文件传输** 并安装，重启 Kerminal 后生效。
- **手动安装**：从本仓库 [Releases](https://github.com/kongweiguang/kerminal-plugin-lan-transfer/releases/latest) 下载对应平台的 `.kplugin` 包，按 Kerminal 本地导入入口安装后重启。

### 2. 三步开始传文件

1. 在 Kerminal 右侧工具栏打开 **局域网文件传输** 面板。
2. 选择要共享的本机目录和监听地址，点击 **启动服务**。
3. 用另一台设备扫描面板上的二维码，或点击地址行尾的 **复制** 将链接发给对方，打开浏览器即可使用。

> 传输完成后点击 **停止服务**，所有已配对会话和下载票据会立即失效。

---

## 核心功能

| 端 | 能力 |
| --- | --- |
| **Kerminal 原生面板** | 选择共享目录与本机网卡（支持具体 IP、`127.0.0.1` 仅本机、`0.0.0.0` 所有 IPv4 网卡）；启动后展示实际目录、多 IP 平铺列表（支持切换当前 IP 与一键复制链接）、实时二维码和上传/下载计数。 |
| **浏览器端页面** | 无需额外依赖、自适应桌面与手机屏幕，支持浅色/深色/跟随系统与中英文切换；支持目录导航、拖放或点选上传、实时进度条与取消操作、浏览器原生下载。 |
| **文件写入保护** | 上传先写入内部暂存文件并刷盘，确认完整后再以「不覆盖」方式提交；遇到同名文件自动改名为 `name (n).ext`，不覆盖已有文件。 |
| **断点与范围请求** | 下载支持 `Accept-Ranges: bytes` 单区间 `Range` 请求与 `HEAD`，兼容浏览器单次下载续传；单文件上限 8 GiB，最多 4 路并发上传。 |

---

## 工作原理

<p align="center">
  <img src="assets/readme/workflow.svg" width="100%" alt="三步工作流程：选目录并启动、扫码或链接配对、安全双向传输">
</p>

插件控制面运行在 Kerminal 原生面板中，数据面是插件 Sidecar 进程内置的本地 HTTP 服务。选择 `0.0.0.0` 全网卡监听时，服务会在启动瞬间采样并冻结本机所有真实 IPv4 地址作为合法访问白名单，面板也会列出全部可用 IP，点击任意一条即可切换二维码和复制目标。

---

## 安全边界

> [!WARNING]
> **本插件使用 HTTP 明文传输**，局域网链路不加密，同网段中的其他设备可能看到传输内容或会话数据。**请只在可信局域网中使用。**

- **目录隔离**：只访问所选目录及其安全子目录，不跟随符号链接与 Windows 重解析点；隐藏项、内部暂存文件及特殊非法文件名不可见、不可写。
- **严格来源校验**：所有响应均附带 `Content-Security-Policy: frame-ancestors 'none'`、`X-Frame-Options: DENY`、`nosniff`、`no-referrer` 和 `no-store`；所有写请求必须与当前 `Host` 精确同源，不返回任何 CORS 放行头。
- **短期凭据**：配对接口每 60 秒限流 30 次；Bearer 令牌最长有效 12 小时，下载票据绑定单个文件与服务代次、有效 300 秒；停止服务会立刻撤销全部令牌与票据。
- **权限说明**：原生 Sidecar 以当前系统用户权限运行，清单里的 `permissions` 仅作声明而不构成 OS 沙箱，请只启用你信任的插件。
- **传输语义**：服务端显示「已发送」不代表对方浏览器已完整落盘（网络中断、取消或磁盘写满都可能导致文件不完整）。

完整威胁模型、各平台句柄级文件系统实现及已知边界，请阅读 [SECURITY.md](SECURITY.md)。

---

## 平台与兼容性

| 平台 | 分发包 | 说明 |
| --- | --- | --- |
| Windows x64 | `windows-x86_64.kplugin` | 已在 Windows 11 本地构建并完成协议与实窗验证 |
| Linux x64 | `linux-x86_64.kplugin` | CI 构建并通过协议一致性检查，待实机桌面验收 |
| macOS Intel | `macos-x86_64.kplugin` | 本地 ad-hoc 签名，未做 Apple 公证，待实机验收 |
| macOS Apple Silicon | `macos-aarch64.kplugin` | 本地 ad-hoc 签名，未做 Apple 公证，待实机验收 |

- **宿主 API 要求**：Kerminal 插件 API `>=1.1.0 <2.0.0`（更旧的 1.0 宿主会拒绝加载）。
- **权限声明**：`full-access`、`clipboard.write`（按需启动）。
- **已知使用限制**：
  - 网卡列表在插件启动时读取，切换新 Wi‑Fi 或 VPN 后重启 Kerminal 即可刷新选项；通配监听下新出现的网卡地址需重启服务后生效。
  - 共享目录当前需要具备创建文件权限；单个目录超过 `20,000` 条记录时会返回超限错误而非截断。
  - macOS 安装包仅使用 ad-hoc 签名，可能受系统 Gatekeeper 策略拦截。

---

## 从源码构建

安装插件的普通用户无需 Rust 环境。如需参与开发或本地构建，需要 Rust 工具链与对应提交的 `kerminal-plugin` CLI。

<details>
<summary>展开查看本地构建、测试与发布命令</summary>

### 目录结构

| 路径 | 职责 |
| --- | --- |
| `src/` | Rust Sidecar：配置、路径校验、跨平台文件系统、HTTP、会话、票据与视图 RPC |
| `resources/views/` | Kerminal 声明式原生面板视图（`panel.json`） |
| `resources/l10n/` | 面板中英文文案（`zh-CN.json`、`en.json`） |
| `web/` | 内嵌于 Sidecar 的零依赖浏览器页面（HTML / CSS / JS） |
| `tests/` | 后端 HTTP / Origin / RPC / 视图契约测试、前端行为测试与端到端脚本 |

### 1. 准备兼容的 Kerminal SDK

将 [Kerminal](https://github.com/kongweiguang/Kerminal) 检出到本仓库的 `.kerminal-sdk/`，并切换到与本仓库 `KERMINAL_SDK_REF` 一致的 40 位提交（同时包含 `sdk/cli`、`sdk/protocol`、`sdk/rust` 及强类型 Native UI 协议）。

> `Cargo.toml` 已通过 `[workspace] exclude = [".kerminal-sdk"]` 避免嵌套工作区冲突，无需修改 SDK 配置。

### 2. 运行测试

```powershell
$env:CARGO_TARGET_DIR = 'C:/tmp/klt-target'
$env:KERMINAL_CONFIG_ROOT = 'C:/tmp/klt-cfg'
cargo test --locked
```

### 3. 构建、校验与打包（以 Windows x64 为例）

```powershell
kerminal-plugin build --platform windows-x86_64
kerminal-plugin check .kerminal/build --platform windows-x86_64
kerminal-plugin package --platform windows-x86_64

$version = (Get-Content -LiteralPath 'kerminal-plugin.json' -Raw | ConvertFrom-Json).version
kerminal-plugin check ".kerminal/packages/kongweiguang.lan-transfer-$version-windows-x86_64.kplugin" --platform windows-x86_64
kerminal-plugin conformance .kerminal/build/bin/kerminal-plugin-sidecar.exe
python -I tests/sidecar_http_e2e.py --sidecar .kerminal/build/bin/kerminal-plugin-sidecar.exe
```

### 发布流程

推送与 `kerminal-plugin.json` 中 `version` 一致的 `v*` 标签后，[`.github/workflows/release.yml`](.github/workflows/release.yml) 会按 `KERMINAL_SDK_REF` 自动构建四平台 `.kplugin`，全部通过校验、协议一致性测试与上传回读比对后自动公开 Release，并在 Job Summary 中生成市场登记条目。

</details>

---

## 开源协议

本项目基于 **GPL-3.0-or-later** 开源，详见 [LICENSE](LICENSE)。
