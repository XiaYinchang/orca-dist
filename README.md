# orca-dist

Orca desktop **安装包 / 自动更新** 发布仓库。只托管 Release 产物，不托管 Orca 源码（源码在内部 Codebase）。

## 手动安装（请下这些）

- `orca-macos-arm64.dmg` — Apple Silicon
- `orca-macos-x64.dmg` — Intel
- 首次打开若被拦：`xattr -dr com.apple.quarantine "/Applications/Orca.app"`

## 应用内自动更新（无需手动下）

- `latest-mac.yml` — 更新清单
- `Orca-*-mac.zip` — electron-updater / Squirrel.Mac 需要的打包应用（**不是源码**）
- 对应 `.blockmap` — 差分更新

## 关于页面上的 “Source code”

GitHub Release 会固定显示 “Source code (zip/tar.gz)” 链接，**无法关闭**。本仓库用 `.gitattributes` 的 `export-ignore` 让这些归档为空，请忽略它们。
