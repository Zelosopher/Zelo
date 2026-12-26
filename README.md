<p align="center"><img src="assets/zelo.png" width="82" alt="Zelo 春风图标"></p>

<h1 align="center">Zelo Workspace</h1>
<p align="center">专注当下，看见积累。</p>
<p align="center"><a href="https://zelo-workspace.a451759609z.chatgpt.site/">打开网页版</a>　·　<a href="https://github.com/Zelosopher/Zelo/releases/tag/v1.0.0-beta.9">下载 1.0.0 Beta 9</a>　·　<a href="https://zelo-workspace.a451759609z.chatgpt.site/#guide">使用指南</a>　·　<a href="https://github.com/Zelosopher/Zelo/issues">反馈问题</a></p>

![今日计划与专注计时器，使用示例数据](assets/today-light-1280.webp)

Zelo 是一个个人工作台。你可以用它计划工作、专注学习，也可以只记录习惯、健康和生活。默认从「今日」开始，首页、侧栏和手机快捷导航都可以自己调整。

## 选择平台

| 平台 | 入口 | 使用方式 |
| --- | --- | --- |
| Web | [Zelo Workspace](https://zelo-workspace.a451759609z.chatgpt.site/) | 用 ChatGPT 登录，按账户保存记录 |
| Windows 10 / 11 x64 | [EXE 安装包](https://github.com/Zelosopher/Zelo/releases/download/v1.0.0-beta.9/Zelo-Workspace-Setup-1.0.0-beta.9.exe) | 当前用户安装，支持离线使用 |
| Android 10 及以上 | [APK 安装包](https://github.com/Zelosopher/Zelo/releases/download/v1.0.0-beta.9/Zelo-Workspace-1.0.0-beta.9.apk) | 独立签名，支持离线使用 |

[全部发行版与 SHA-256 校验值](https://github.com/Zelosopher/Zelo/releases) · [更新日志](CHANGELOG.md) · [后续计划](ROADMAP.md)

这是独立的公开测试版。旧产品和 Zelo 可同时安装，历史记录不会自动迁入。Windows 安装包暂未使用发布者证书签名，系统可能提示未知发布者。请核对下载地址和校验值。Android 用户请从此仓库的 Releases 下载已签名的 APK。

## 从一天开始

- **今日**　选一件事，直接开始或先做五分钟。计时结束后等你确认，再手动开始休息。
- **项目和目标**　先写名称，再按需添加任务、阶段和下一步。重复规则可在任务编辑时设置，也可在「习惯」里集中管理。
- **习惯和健康**　记录饮食、体重、训练、睡眠和每日状态。用七日均重对照摄入，手机使用时长手动填写。
- **回顾与复盘**　按时间范围查看投入和变化，记录自己的想法。日复盘可以独立导出为 Markdown，保留 Obsidian 工作流。

| 习惯 | 数据回顾 |
| :---: | :---: |
| ![习惯打卡示例](assets/habits-light-1280.webp) | ![数据回顾示例](assets/insights-dark-1280.webp) |

<details><summary>查看手机与深色界面</summary>
<p><img width="31%" alt="手机今日" src="assets/today-dark-390.webp"> <img width="31%" alt="手机健康记录" src="assets/health-light-390.webp"> <img width="31%" alt="手机数据回顾" src="assets/insights-dark-390.webp"></p>
</details>

页面截图均来自独立示例数据。

## 同步和备份

在「设置 → 账户、计时规则与数据管理 → 账户」里连接 ChatGPT 账户，在系统浏览器确认配对码。使用同一个账户即可同步已保存的记录。运行中的计时与休息始终留在原设备。遇到同一记录的冲突，请核对两端内容后选择保留的版本。

在「数据」中导出完整工作区 JSON。换设备、卸载或恢复前请妥善保存备份。已配对的设备请先在网页版恢复，确认后再从客户端使用网页记录。恢复时会替换原有记录，不会自动合并两份备份。

## 反馈与隐私

[数据与隐私](https://zelo-workspace.a451759609z.chatgpt.site/data-privacy) · [报告问题与建议](https://github.com/Zelosopher/Zelo/issues/new)

请描述平台、版本和复现步骤。公开的 Issue 中不要粘贴个人记录、配对码、备份文件或含有身份信息的截图。

此仓库提供产品资料和官方安装包。应用源码未随仓库公开。详见[使用说明](NOTICE.md)。
