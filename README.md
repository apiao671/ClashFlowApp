# ClashFlow 安装包

本仓库分发 ClashFlow 原生 macOS 安装包，应用源码由 Gitee 仓库维护。

原生 Mac 当前版本：**0.1.5-alpha.15**（预览版，构建号 191）。

[下载 Apple Silicon 安装包](https://github.com/apiao671/ClashFlowApp/releases/download/v0.1.5-alpha.15/ClashFlow-0.1.5-alpha.15-arm64.dmg) · [下载 Intel 安装包](https://github.com/apiao671/ClashFlowApp/releases/download/v0.1.5-alpha.15/ClashFlow-0.1.5-alpha.15-x86_64.dmg) · [查看发行说明](https://github.com/apiao671/ClashFlowApp/releases/tag/v0.1.5-alpha.15)

本版新增自定义统计布局，优化配置操作、节点筛选和日志清空确认，改善小窗口下的规则与连接列表。Intel 版本在 Apple Silicon Mac 上通过 Rosetta 验证，尚未在 Intel Mac 实机验收。

需要 macOS 13 或更新版本，实际支持架构以发行附件为准。DMG 用于手动安装，ZIP 用于应用内更新；SHA-256 校验值保存在公开 `latest.json` 中，无需单独下载校验附件。

从仍使用 Gitee 更新源的旧版本迁移时，需要手动安装一次 GitHub 更新源版本；之后可在“设置 → 更新”中检查、下载并安装重启，无需登录 GitHub 或填写令牌。

当前安装包使用本地签名，尚未经过 Apple 公证。
