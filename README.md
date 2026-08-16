# DeepSeek Harness Desktop

<p align="center">
  <img src="https://img.shields.io/badge/Desktop-App-47848F?style=flat" alt="Desktop application">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2EA44F?style=flat" alt="MIT License"></a>
  <img src="https://img.shields.io/badge/macOS%20%7C%20Windows-4493F8?style=flat-square" alt="Supported platforms: macOS and Windows">
</p>

<p align="center"><sub>中文 · <a href="README.en.md">English</a></sub></p>

<h3 align="center">把 DeepSeek Harness 装进桌面窗口</h3>

<h4 align="center">
  DeepSeek Harness 官方通过命令行启动本地 Web UI。本项目把服务启动、运行管理和桌面窗口整合为开箱即用的桌面应用，无需配置 Node.js 或手动执行命令。
</h4>

<p align="center">
  <img src="assets/desktop-preview.png" alt="DeepSeek Harness Desktop 界面预览" width="100%">
</p>

## 这是什么

基于 [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) 构建的桌面封装。Harness 的核心能力、插件系统和 Web UI 全部来自官方项目，本仓库在此基础上提供：

- **桌面应用外壳**：Electron 窗口承载官方 Web UI
- **服务生命周期管理**：自动启动并守护本地 Harness 服务，窗口关闭后常驻系统托盘
- **原生桌面体验**：托盘菜单、窗口恢复、退出时优雅关闭 Host 进程

## 开发

桌面端代码位于 `apps/desktop`。安装依赖并启动开发版：

```sh
pnpm install
pnpm run dev:desktop
```

`dev:desktop` 会先构建 Host、client 包和 Web 前端，再启动 Electron 窗口。关闭窗口只会隐藏应用，从托盘菜单可以恢复窗口或彻底退出。

## 打包

生成当前平台的 .app（macOS）或 unpacked 应用（Windows / Linux）：

```sh
pnpm run package:desktop
```

产物位于 `apps/desktop/dist/`。该命令会完成整仓库构建、stage 生产依赖树并调用 electron-builder，无需预先手动构建。

> macOS 签名与公证需要 Apple Developer ID，本地打包默认不做签名。需要签名 DMG 时参见 `apps/desktop/README.md`。

## 环境要求

- Node.js `^22.19.0 || >=24.0.0`
- pnpm `11.7.0`（仓库通过 `packageManager` 字段锁定）

## 与官方项目的关系

本项目基于 [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) 构建，桌面封装代码与官方上游保持同步演进。如果你希望通过命令行运行 Harness，或参与核心功能开发，请优先查看官方仓库。

## 社区交流

扫码添加微信，交流使用问题与项目进展。

<table>
  <tbody>
    <tr>
      <td align="center"><img src="assets/community-wechat-personal.png" alt="微信二维码" width="180" height="180"></td>
    </tr>
  </tbody>
</table>

## License

本项目遵循 [MIT License](LICENSE)。

> 本项目是基于 DeepSeek Harness 构建的社区桌面版本，并非 DeepSeek 官方产品。
