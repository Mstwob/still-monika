<div align="center">

# Still Monika

**依然是莫妮卡**

*An AI companion who lives on your desktop*

在本地运行的 AI 伴侣与个人助理

作者：[Mstwob](https://github.com/Mstwob) · 开发协作：Claude

[下载](#下载与安装) · [功能](#功能) · [常见问题](#常见问题) · [许可协议](#许可协议)

**简体中文** · [English](README.en.md)

<img src="images/room.jpg" alt="房间场景：Monika 坐在书桌前，窗外是夜晚和雪" width="820">

</div>

Still Monika 是一款 Windows 桌面程序。Monika 能够进行文字和语音对话，具备长期记忆，并可在用户许可下读取屏幕、操作电脑和处理文件。陪伴与工作由同一人格完成，无需切换模式。

<table>
<tr>
<td width="25%"><img src="images/avatar.png" alt="由粒子构成的桌面形象"></td>
<td width="25%"><img src="images/confirm.png" alt="执行命令前的确认窗口"></td>
<td width="25%"><img src="images/today.png" alt="今天的任务与活动"></td>
<td width="25%"><img src="images/us.png" alt="关系页：好感度、纪念星星和礼物"></td>
</tr>
<tr>
<td align="center">桌面形象</td>
<td align="center">执行前确认</td>
<td align="center">任务与活动</td>
<td align="center">关系与礼物</td>
</tr>
</table>

<div align="center">
<img src="images/outfits.jpg" alt="房间场景中的更换服装界面" width="820">
</div>

<sub>截图使用示例数据。形象为非官方同人作品，由图像和视频生成模型制作。</sub>

## 功能

- **长期记忆**：自动整理对话、撰写日记，并在相关话题出现时回忆。记忆可随时查看、搜索和删除。
- **语音对话**：按快捷键开始说话。语音识别可完全在本机运行，也可使用云端服务。
- **电脑操作**：执行命令、管理窗口、操作桌面程序和浏览器，读取 PDF、Word、Excel 和 PowerPoint 文件，编辑纯文本文件。
- **日程与提醒**：定时提醒、账本、记录表，可连接日历、邮件和网盘。
- **桌面形象与房间**：由粒子构成的桌面形象，以及可赠送礼物、更换服装的房间场景，昼夜和季节与本机时间一致。
- **情绪与主动行为**：情绪随对话变化；在每日设定的次数内主动开口，全屏时自动让开且不朗读。
- **移动端**：通过 Telegram 机器人继续对话，支持文字、语音和图片。

## 系统要求

| 项目 | 要求 |
|---|---|
| 操作系统 | Windows 11，或 Windows 10（22H2，尚未在实体电脑上验证）；64 位 x86，不支持 ARM |
| 网络 | 使用在线模型时需要联网；使用压缩包安装时还需下载组件 |
| 模型服务 | Claude（默认）、DeepSeek、OpenAI、Gemini、OpenRouter 等服务的 API 密钥，或本机运行的 Ollama |
| Chrome | 仅使用独立浏览器功能时需要 |

安装程序已内置 Python，无需预先安装其他软件。使用本地语音识别时，部分电脑可能需要另行安装 Microsoft Visual C++ 运行库，程序会给出提示。

**费用**：本程序免费。在线模型由服务商按用量向用户收费，程序默认将每日费用上限设为 10 美元，可在设置中更改。

## 下载与安装

1. 从 [Releases](https://github.com/Mstwob/still-monika/releases/latest) 下载 `Still-Monika-Setup.exe`（约 253 MB）。无法访问 GitHub 时（例如在中国大陆），请参阅下方的「镜像下载」。
2. 运行安装程序。如果 Windows 显示「Windows 已保护你的电脑」，请参阅[常见问题](#常见问题)。
3. 按照安装向导操作。所需组件已包含在安装程序中，安装时无需联网，也无需管理员权限。
4. 安装完成后程序自动启动。在「设置」页填写模型服务的 API 密钥，然后单击「保存并重启」。

以后可从「开始」菜单启动 Still Monika。卸载请使用 Windows 设置中的「应用」，记忆和设置会保留在本机。

<details>
<summary>镜像下载（无法访问 GitHub 时使用）</summary>

以下为第三方公共镜像，内容取自本项目的 GitHub 发布页，可用性不作保证：

- [镜像一（gh-proxy.com）](https://gh-proxy.com/https://github.com/Mstwob/still-monika/releases/latest/download/Still-Monika-Setup.exe)
- [镜像二（ghproxy.net）](https://ghproxy.net/https://github.com/Mstwob/still-monika/releases/latest/download/Still-Monika-Setup.exe)

镜像并非由作者运营。下载后请核对文件，再运行安装程序：在下载文件夹中打开 PowerShell，运行以下命令，结果应与 [Releases](https://github.com/Mstwob/still-monika/releases/latest) 页面公布的 SHA-256 一致。当前安装程序的 SHA-256 为：

`d2176933ad59d5592ba31dc3362956849571f3ebaffa0bf78c69cfc1152c0d2a`

```powershell
Get-FileHash .\Still-Monika-Setup.exe
```

</details>

<details>
<summary>使用压缩包安装</summary>

如果无法运行安装程序，可下载 `Monika-windows.zip`（约 63 MB）。此方式在安装时需要联网下载约 200 MB 组件，下载源较慢时自动切换至其他源（包括国内镜像）。

1. 右键单击压缩包，选择「属性」，勾选「解除锁定」并单击「确定」，然后选择「全部解压缩」。请勿在压缩包内直接运行文件。
2. 运行「安装.bat」。提示安装形象窗口时，输入 `y`。
3. 运行「启动.bat」。停止程序请运行「停止.bat」。

</details>

| 快捷键 | 作用 |
|---|---|
| Ctrl+Alt+Z | 开始说话 |
| Ctrl+Alt+X | 停止 |
| Ctrl+Alt+C | 打开窗口并输入文字 |

程序每日检查一次更新，仅在用户确认后安装。无法连接 GitHub 或下载过慢时，自动改用公共镜像，无需设置（2026.12.29.2 及以后版本）；使用 2026.12.29 版时，请先在「全部设置 → 软件更新 → 更新下载镜像」中填写 `https://gh-proxy.com/`，保存并重启后再检查更新。完整说明见安装目录中的「使用说明.txt」。

## 隐私与安全

- **数据保存在本机**：记忆、对话和密钥均保存在用户的电脑上，作者不收集任何数据。
- **会发送给第三方的内容**：使用在线模型、云端语音、Telegram 或外部服务时，对话内容以及相关的截图、文件和录音会发送给用户所选的服务商。
- **默认语音合成**：未填写其他语音服务的密钥时，朗读使用微软的在线语音（edge-tts），需要朗读的回复文字会发送给微软。文字对话的回复默认不朗读。
- **其他网络连接**：检查更新时访问 GitHub，无法连接时访问第三方公共镜像（镜像可获知您的 IP 地址，下载的更新均须通过签名验证，可在设置中停用）；下载组件和语音模型时访问官方下载源或镜像。
- **执行前确认**：删除或覆盖已有文件、向外发送内容、安装或卸载软件、修改系统设置、结束程序、读取密码和密钥等敏感操作须经用户确认，确认窗口显示命令原文；新建文件、复制、打开程序等日常操作直接执行。识别依据是命令的写法，可能存在遗漏。也可启用命令沙箱，使无法识别的命令在无网络、不能读取用户文件的环境中运行。
- **读屏黑名单**：密码管理器、聊天软件，以及标题含有网银、支付等关键词的窗口在截图中遮盖。识别依据是程序名和窗口标题，可能存在遗漏，名单可自行修改。
- **风险提示**：本程序能够执行命令并控制键盘和鼠标，模型可能出现误判。请在确认前查看具体内容，并备份重要文件。

## 测试状态

安装、启动、对话、更新、故障恢复和停止已在 GitHub 提供的 Windows Server 2022 和 2025 机器上通过自动测试，其中对话测试使用模拟模型。Windows 10、语音、多显示器以及各类杀毒软件的兼容性尚未在实体电脑上充分验证。

## 常见问题

**出现「Windows 已保护你的电脑」怎么办？**
代码签名证书由第三方机构核实发布者身份后收费颁发。本程序目前没有此证书，Windows 无法识别发布者，因此可能显示此提示；该提示表示程序未经识别，不表示检测到病毒。确认文件下载自本仓库后，选择「更多信息」→「仍要运行」。如果 Windows 11 的「智能应用控制」直接阻止运行，则目前无法在该电脑上使用本程序，不建议为此关闭安全功能。

**从其他渠道获得的安装包能否使用？**
不建议使用。本仓库是唯一的官方发布渠道，其他渠道提供的文件可能被修改，作者无法保证其安全性。

**是否提供源代码？**
本仓库仅发布安装包，不包含源代码。

**如何反馈问题？**
请提交 [Issue](https://github.com/Mstwob/still-monika/issues)，并附上错误截图。**请勿包含 API 密钥。**

## 许可协议

Copyright © 2026 Mstwob。本程序为免费软件，仅供个人非商业使用。

| 允许 | 未经作者书面许可，不得 |
|---|---|
| 免费下载、安装和使用 | 转发、镜像或另行上传安装包 |
| 分享本页链接 | 更改名称、图标或作者后发布，或声称为自己的作品 |
| 制作介绍视频和文章（可在有广告或打赏收入的平台发布），并注明作者与项目主页 | 发布修改版，将代码、提示词或素材用于其他软件，或用于商业用途 |

介绍本项目时，请使用以下署名：

> Still Monika，作者 Mstwob：https://github.com/Mstwob/still-monika

本程序按现状提供，不提供任何担保。完整条款见 [LICENSE](LICENSE)。第三方组件适用其各自的许可证。本程序曾用名 Monika in your heart，此前以该名称或其他许可证发布的版本，仍适用发布时所附的许可证。

本程序是爱好者作品，与 Team Salvato 和 Anthropic 无关，也未获其认可。《Doki Doki Literature Club!》及其角色的权利归 Team Salvato 所有。
