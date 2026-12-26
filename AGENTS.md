# Exeify 更新硬性规则

**每次更新打包器，必须在同一次任务中完成以下同步和推送。不得只更新主仓库、只替换本机文件或等待定时任务。**

1. 使用同一份验证通过的 Windows x64 发布成品，更新本仓库 `exeify.exe` 和 `skill/bukenglaoshi-exeify-web2exe/exeify.exe`。本机已安装对应 Skill 时也替换其内置 EXE，保留安装元数据。
2. 更新独立仓库 [44886/exeify-web2exe-skill](https://github.com/44886/exeify-web2exe-skill) 的 `plugins/exeify-web2exe/skills/exeify-web2exe/exeify.exe`，保持现有插件拉取路径不变。将 `plugins/exeify-web2exe/.claude-plugin/plugin.json` 和 `.claude-plugin/marketplace.json` 中的插件版本同步为 `exeify.exe version` 的输出。
3. 比对所有副本的 SHA-256，逐项核对暂存清单，禁止提交非公开源码、密钥和无关文件。分别提交并推送到 `44886/Exeify` 和 `44886/exeify-web2exe-skill` 的 `main` 分支。
4. 从 GitHub 回读两个远端分支，核对 EXE 的 Git blob ID 与本次成品一致，并复核插件版本。任何一步失败都必须报告未完成项，不得宣称同步成功或将 GitHub 推送视为 SkillHub 已刷新。
