# DeepSeek Harness Desktop

<p align="center">
  <img src="https://img.shields.io/badge/Desktop-App-47848F?style=flat" alt="Desktop application">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2EA44F?style=flat" alt="MIT License"></a>
  <img src="https://img.shields.io/badge/macOS%20%7C%20Windows-4493F8?style=flat-square" alt="Supported platforms: macOS and Windows">
</p>

<p align="center"><sub><a href="README.md">中文</a> · English</sub></p>

<h3 align="center">Put DeepSeek Harness in a desktop window</h3>

<h4 align="center">
  DeepSeek Harness officially starts its local Web UI from the command line. This project packages service startup, runtime management, and a desktop window into an out-of-the-box app — no Node.js setup or manual commands required.
</h4>

<p align="center">
  <img src="assets/desktop-preview.png" alt="DeepSeek Harness Desktop preview" width="100%">
</p>

## What this is

A desktop wrapper built on [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness). All core capability, the plugin system, and the Web UI come from the official project. This repository adds:

- **Desktop shell**: an Electron window hosting the official Web UI
- **Service lifecycle management**: automatically starts and supervises the local Harness service; stays in the system tray when the window is closed
- **Native desktop experience**: tray menu, window restore, and graceful Host shutdown on quit

## Development

Desktop code lives in `apps/desktop`. Install dependencies and run the dev app:

```sh
pnpm install
pnpm run dev:desktop
```

`dev:desktop` builds the Host, client packages, and Web frontend, then launches the Electron window. Closing the window hides the app; use the tray menu to restore it or quit.

## Packaging

Build an unpacked app for the current platform (`.app` on macOS; unpacked apps on Windows / Linux):

```sh
pnpm run package:desktop
```

Artifacts land in `apps/desktop/dist/`. The command performs the full repository build, stages the production dependency tree, and runs electron-builder — no separate manual build needed.

> macOS signing and notarization require an Apple Developer ID; local packaging is unsigned by default. See `apps/desktop/README.md` for signed DMG builds.

## Requirements

- Node.js `^22.19.0 || >=24.0.0`
- pnpm `11.7.0` (pinned via the `packageManager` field)

## Relationship to the official project

Built on [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness); the desktop wrapper code tracks the official upstream. If you prefer running Harness from the command line or want to contribute to core development, check the official repository first.

## Community

Scan the QR code to add us on WeChat for questions and project updates.

<table>
  <tbody>
    <tr>
      <td align="center"><img src="assets/community-wechat-personal.png" alt="WeChat QR code" width="180" height="180"></td>
    </tr>
  </tbody>
</table>

## License

[MIT License](LICENSE).

> This is a community desktop edition built on DeepSeek Harness. It is not an official DeepSeek product.
