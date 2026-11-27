# Daisu UI 文档首页

访问 [Daisu UI](https://daissu-ui.github.io/)；国际化说明位于[设计系统 → 国际化](https://daissu-ui.github.io/#/internationalization)。

文档与示例在 [DaisSu-UI/daisu-ui](https://github.com/DaisSu-UI/daisu-ui) 维护。本仓库只负责将已验证的项目站发布到组织根地址，不维护另一份文档源码。

UI 仓库的 `main` 更新后，`Documentation` 工作流执行组件、Flutter 模板及根路径和子路径浏览器检查，通过后发布项目站。本仓库的 `Publish Daisu UI homepage` 工作流按计划检查项目站的 `site-manifest.json`，仅在版本产物发生变化时下载、校验 SHA-256 并部署根站。

GitHub 定时任务可能延迟。项目站更新而根站尚未更新时，可在本仓库 Actions 中手动运行 `Publish Daisu UI homepage`；本仓库 `main` 的推送也会触发同步。项目站工作流失败时应先修复对应门禁，npm 发布成功不代表文档已经部署。
