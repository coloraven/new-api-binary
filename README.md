# new-api-builder

[English](#english) · [中文说明](#中文说明)

---

## English

Minimal repository that uses GitHub Actions to:

1. pull latest `QuantumNous/new-api`
2. build frontend assets (`web/dist`)
3. cross-compile `newapi` single binary for multiple OS/arch targets
4. package `.env.example` + startup helper scripts
5. publish all artifacts to a GitHub Release

### What this repository contains

- `.github/workflows/build-release.yml` (the only required automation file)

### How to use

1. Create a new GitHub repository and copy this folder contents.
2. Push to your default branch.
3. In GitHub Actions, run workflow **Build new-api Release** manually (`workflow_dispatch`), or push a tag.
4. Download artifacts from the generated GitHub Release.

GitHub Release **title** uses UTC date plus upstream short SHA: `newapi YYYY-MM-DD · <sha>` (tags remain `v*` or `build-<run_number>`).

### Produced artifacts

For each target:

- `newapi` / `newapi.exe`
- `.env.example`
- startup script:
  - Linux/macOS: `start.sh`
  - Windows: `start.ps1`

Release archives are named `newapi-<os>-<arch>.tar.gz` (folder inside matches).

Supported targets by default:

- `linux-amd64`
- `linux-arm64`
- `darwin-amd64`
- `darwin-arm64`
- `windows-amd64`
- `windows-arm64`

### Notes

- Workflow always fetches the latest upstream from `https://github.com/QuantumNous/new-api.git`.
- Frontend install uses `bun install` without `--frozen-lockfile`, because upstream `bun.lock` can disagree with the workflow’s Bun version and break CI.
- If upstream build requirements change (Go/Bun versions), update versions in the workflow.
- Default build sets `CGO_ENABLED=0` to improve cross-platform portability.

---

## 中文说明

本仓库体量很小，只依赖 **GitHub Actions**：自动拉取上游、构建前端、交叉编译多平台 **`newapi`** 单文件，并把产物打到 **GitHub Release**。

### 做什么

1. 拉取最新 [QuantumNous/new-api](https://github.com/QuantumNous/new-api)
2. 构建前端 `web/dist`（供 Go `go:embed` 打进二进制）
3. 交叉编译多平台 `newapi` 可执行文件
4. 每个平台包内附带 `.env.example` 与启动脚本（`start.sh` / `start.ps1`）
5. 发布到 GitHub Release

### 仓库里有什么

- `.github/workflows/build-release.yml`（核心只有这一份工作流）

### 怎么用

1. 在 GitHub 新建空仓库，把本目录内容推上去。
2. 打开 **Actions**，手动运行 **Build new-api Release**（`workflow_dispatch`），或推送 `v*` 标签触发。
3. 在仓库 **Releases** 页面下载对应平台的 `newapi-<os>-<arch>.tar.gz`。

### Release 标题与标签

- **Release 标题**：`newapi YYYY-MM-DD · <短 SHA>`（日期为 UTC）
- **Tag**：若推送 `v1.0.0` 这类标签则用该标签名；手动跑 workflow 时一般为 `build-<run号>`

### 每个压缩包里有什么

- `newapi` 或 `newapi.exe`
- `.env.example`
- `start.sh`（Linux/macOS）或 `start.ps1`（Windows）：若无 `.env` 会从 `.env.example` 复制一份再启动

### 默认构建的平台

- `linux-amd64` / `linux-arm64`
- `darwin-amd64` / `darwin-arm64`
- `windows-amd64` / `windows-arm64`

### 说明与排错

- 每次构建都会从上游仓库 **最新 main（depth=1）** 拉代码，不固定某一历史提交。
- 前端使用 `bun install`（**不加** `--frozen-lockfile`），避免上游 `bun.lock` 与 workflow 里 Bun 版本不一致导致 CI 失败。
- 若上游升级了 Go / Bun 要求，请在 workflow 里同步修改 `GO_VERSION`、`BUN_VERSION` 等。
- 编译使用 `CGO_ENABLED=0`，便于跨平台单文件分发。
