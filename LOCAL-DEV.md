# DeepSeek Harness Desktop — 本地开发使用说明

本仓库是 [anywhere-labs/deepseek-harness-desktop](https://github.com/anywhere-labs/deepseek-harness-desktop)
（基于官方 [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) 的 Electron 桌面封装）。
本机为 macOS 15.7.7 (Intel x86_64)，Node v24.13.0，pnpm 11.7.0（corepack 激活）。

## 环境

- 项目要求 Node `^22.19.0 || >=24.0.0`、pnpm `11.7.0`（见根 `package.json` 的 `packageManager`）。
- 本机若 pnpm 版本不对，用 corepack 切换：

  ```sh
  corepack prepare pnpm@11.7.0 --activate
  ```

## 常用命令（在仓库根目录执行）

| 命令 | 作用 |
| --- | --- |
| `pnpm install` | 安装全部 workspace 依赖 |
| `pnpm run dev:desktop` | 构建 + 启动开发版桌面应用（会先跑完整构建，约 1–2 分钟） |
| `pnpm run package:desktop` | 完整构建 + staging Host 运行时 + electron-builder 打包出未签名的 `.app` |
| `pnpm run dist:desktop` | 打包（目标格式随平台） |
| `pnpm run build` | 只构建 lib + web + desktop |

开发版与打包版行为一致：关窗口只是隐藏，应用驻留系统托盘；从托盘菜单可恢复窗口或退出。

## 打包产物位置

```
apps/desktop/dist/mac/DeepSeek Harness.app
```

本地打包默认不做代码签名（没有 Apple Developer ID），首次启动时若 Gatekeeper 拦截，
右键 → 打开，或执行：

```sh
xattr -cr "apps/desktop/dist/mac/DeepSeek Harness.app"
```

需要签名 + 公证 DMG（需 Apple 开发者证书），见 `apps/desktop/README.md` 的
「Signed macOS DMG」章节，或直接执行 `pnpm run dist:mac:desktop`。

## 本地对仓库的修改

打包脚本 `apps/desktop/scripts/stage-runtime.ts` 有两处本地适配（上游仓库未含）：

1. deploy 命令增加了 `--config.allow-unused-patches=true`：
   根 workspace 的 `patchedDependencies` 里的 `app-builder-lib` 补丁在
   `@deepseek-ai/dsh-desktop-runtime` 的 prod 闭包中未使用，pnpm 11 会以
   `ERR_PNPM_UNUSED_PATCH` 硬失败，显式放行即可。
2. deploy 命令增加了 `--config.confirm-modules-purge=false`：
   无 TTY 环境下 pnpm 清理 modules 目录会中止（`ERR_PNPM_ABORTED_REMOVE_MODULES_DIR_NO_TTY`）。

另外运行打包命令时建议带上（避免 pnpm 11 在 run 前做依赖校验时强制重装）：

```sh
pnpm --config.verify-deps-before-run=false run package:desktop
```

## 已知坑（本机遇到并已解决）

- **Electron 二进制下载失败**：GitHub 下载慢/中断。已手动从 npmmirror 下载
  `electron-v43.4.0-darwin-x64.zip`（备份在 `.local-cache/`），解压到
  `node_modules/.pnpm/electron@43.4.0/node_modules/electron/dist/`，并用
  `printf`（不要用 `echo`，会带换行导致校验失败）写 `path.txt` 内容为
  `Electron.app/Contents/MacOS/Electron`。
- `pnpm install` 之后若 electron 的 `dist/` 与 `path.txt` 丢失，用 `.local-cache/`
  里的 zip 按上述方式重新解压即可。

## API Key

实际使用 Agent 需要配置 DeepSeek API Key：在应用设置（模型设置）里填入，
或根目录 `.env` 中设置 `DEEPSEEK_API_KEY`。
