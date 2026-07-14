# orca-dist

Orca desktop 构建产物发布仓库。仅托管 Release 产物，供 `electron-updater` 自动更新使用。
源码在内部 Codebase。macOS Apple Silicon 自签构建。

- 自动更新：`electron-updater` 读取各 Release 的 `latest-mac.yml`。
- 手动安装：下载对应 Release 的 `orca-macos-arm64.dmg`，首次打开若被拦，`xattr -dr com.apple.quarantine "/Applications/Orca.app"`。
