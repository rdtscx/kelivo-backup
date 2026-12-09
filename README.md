# Kelivo（镜像备份）

基于 Flutter 的跨平台 LLM 客户端（Android / iOS / macOS / Windows / Linux），一个 App 接入所有主流模型。

本仓库是 [Chevey339/kelivo](https://github.com/Chevey339/kelivo) 的个人镜像备份站：

- **源码**：每天由 [`.github/workflows/sync-upstream.yml`](.github/workflows/sync-upstream.yml) 从上游同步，只增不删，上游删除的文件在本仓库继续保留。
- **安装包**：上游每个正式 Release 的 Android APK 镜像到本仓库对应 Release，只增不删；桌面端、iOS、aab 与校验清单不入库。
- **下载站**：`index.html` 页尾下载区由 `scripts/build_downloads.py` 从本仓库 Release 生成，所有下载直链指向本仓库，上游仓库被删除后依然有效。

## 访问

- 下载站：<https://rdtscx.github.io/kelivo-backup/>
- 镜像仓库：<https://github.com/rdtscx/kelivo-backup>
- 上游仓库：<https://github.com/Chevey339/kelivo>

## 手动同步

在 Actions 页面用 `workflow_dispatch` 立即触发一次镜像；定时任务每天 08:00 / 20:00（北京时间）自动执行。

## 说明

本站只镜像 Android APK；桌面包（dmg / exe / AppImage）与 iOS 包不入库。
