# EXV

EXV 是华东师范大学校园 VPN（ECNU VPN / aTrust 之外亦支持 Cisco 型 WebVPN）的
源码公开的客户端，提供 Windows 与 macOS 双平台桌面应用。

- **Windows**：Tauri 桌面应用 + 后台引擎服务，支持 TUN / 系统代理两种连接模式，
  内置校园分流路由与网关旁路。
- **macOS**：Tauri 桌面应用与 utun 隧道，支持校园 VPN 连接与认证。

本仓库为 4.x Rust 产品线。相关能力与已知限制见 `CHANGELOG.md`。

## 目录结构

```text
src/common/rust/            平台无关核心（协议、配置、运行时）
src/platform/win32/rust/    Windows 引擎/宿主/UI（Tauri）
src/platform/win32/windows_setup_rust/   安装器与载荷打包工具
src/platform/darwin/rust/   macOS 引擎/宿主/UI
proto/                      进程间与控制协议定义
runtime/win32-x64/          第三方运行时组件（Wintun）
scripts/                    构建与打包脚本
```

## 从源码构建（Windows）

前置环境（本仓库不代管工具链安装）：

- Rust（rustup，含 cargo）
- sccache（全部 Rust 构建使用）
- Node.js ≥ 20 与 npm
- CMake + Ninja（构建安装器与打包工具）
- PowerShell（Windows 自带）或 pwsh
- Python 3（载荷自检用）

一键构建安装包（在仓库根执行）：

```powershell
powershell -ExecutionPolicy Bypass -File scripts\build-release.ps1
```

脚本会在干净的临时 worktree 中完成 前端构建 → 三件套组装 → 安装器打包 →
载荷自检，成功后输出安装包路径、SHA256 与检验报告（默认位于仓库同级 `exv-artifacts`）。
脚本只构建已提交的内容，未提交的改动不会进入安装包。

开发调试（不打包）：

```powershell
cd src\platform\win32\rust\tauri\frontend
npm ci
cd ..
cargo check --workspace   # 核心与平台工作区按各自 Cargo.toml 分别检查
```

## 版本与 macOS 构建

产品版本由根 `release.json` 统一管理。运行 `python scripts/release.py version set 4.2.1` 同步两端配置与产品组件；发布前运行 `python scripts/release.py version check --notes`。用户更新摘要写在 `release-notes.json`，分别描述两端功能和体验。

macOS 在原生宿主准备 Rust、sccache、Node.js 与 npm，依次执行 `scripts/build-unsigned.sh`、`scripts/package-unsigned.sh`、`scripts/package-dmg.sh`。DMG 所需 Python 依赖由宿主提供；脚本会列出缺失项。

## 许可

EXV 自本次变更起采用 [MITNC-1.0](LICENSE) 许可。为支持独立开发者和研究者开展研究，项目保留对 Anthropic 及许可证第 2 节所列关联方的权利。其他使用者可按许可条款使用、修改和分发 EXV。第三方组件沿用各自的许可条款。

`runtime/win32-x64/wintun.dll` 为
Wintun 官方预编译签名组件，其分发条款见同目录 `README.txt`。
