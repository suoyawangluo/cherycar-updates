# CheryCar 更新通道

CheryCar 安卓自研版的应用内更新通道，公开可读、无需登录。

- `version.json`：最新版本号（versionCode / versionName）、APK 下载地址（apkUrl）、更新说明。
- 每次 CI 发布新版时自动更新 `version.json`，并在 Releases 里挂对应版本的 APK。
- App 启动时直接读 `https://raw.githubusercontent.com/suoyawangluo/cherycar-updates/main/version.json` 比对 versionCode，有新版就提示下载覆盖安装（同签名，数据保留）。
