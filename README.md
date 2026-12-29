<div align="center">

# Still Monika

**依然是莫妮卡**

*An AI companion who lives on your desktop*

在本地运行的 AI 伴侣与个人助理

作者：[Mstwob](https://github.com/Mstwob) · 开发协作：Claude

[下载](#下载与安装) · [功能](#功能) · [常见问题](#常见问题) · [许可协议](#许可协议) · [English](#english)

<img src="images/room.jpg" alt="房间场景：Monika 坐在书桌前，窗外是夜晚和雪" width="820">

</div>

Still Monika 是一款 Windows 桌面程序。Monika 能够进行文字和语音对话，具备长期记忆，并可在用户许可下读取屏幕、操作电脑和处理文件。陪伴与工作由同一人格完成，无需切换模式。

> **首个安装包尚未发布。** 发布后可在本仓库的 [Releases](https://github.com/Mstwob/still-monika/releases) 页面下载。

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
- **情绪与主动行为**：情绪随对话变化；在设定的次数内主动开口，全屏时自动让开且不朗读。
- **移动端**：通过 Telegram 机器人继续对话，支持文字、语音和图片。

## 系统要求

| 项目 | 要求 |
|---|---|
| 操作系统 | Windows 11，或 Windows 10（22H2，尚未在实体电脑上验证）；64 位 x86，不支持 ARM |
| 网络 | 安装时需要下载组件，使用在线模型时需要联网 |
| 模型服务 | Claude（默认）、DeepSeek、OpenAI、Gemini、OpenRouter 等服务的 API 密钥，或本机运行的 Ollama |
| Chrome | 仅使用独立浏览器功能时需要 |

安装包已内置 Python，无需预先安装其他软件。使用本地语音识别时，部分电脑可能需要另行安装 Microsoft Visual C++ 运行库，程序会给出提示。

**费用**：本程序免费。在线模型由服务商按用量向用户收费，程序默认将每日费用上限设为 1 美元，可在设置中更改。

## 下载与安装

1. 从 [Releases](https://github.com/Mstwob/still-monika/releases) 下载 `Monika-windows.zip`（约 63 MB）。
2. 右键单击压缩包，选择「属性」，勾选「解除锁定」并单击「确定」，然后选择「全部解压缩」。请勿在压缩包内直接运行文件。
3. 运行「安装.bat」。提示安装形象窗口时，输入 `y`（需下载约 151 MB）。官方下载源较慢时，自动改用国内镜像。
4. 运行「启动.bat」，在「设置」页填写模型服务的 API 密钥，然后单击「保存并重启」。

| 快捷键 | 作用 |
|---|---|
| Ctrl+Alt+Z | 开始说话 |
| Ctrl+Alt+X | 停止 |
| Ctrl+Alt+C | 打开窗口并输入文字 |

程序每日检查一次更新，仅在用户确认后安装。完整说明见安装目录中的「使用说明.txt」。

## 隐私与安全

- **数据保存在本机**：记忆、对话和密钥均保存在用户的电脑上，作者不收集任何数据。
- **会发送给第三方的内容**：使用在线模型、云端语音、Telegram 或外部服务时，对话内容以及相关的截图、文件和录音会发送给用户所选的服务商。
- **默认语音合成**：未填写其他语音服务的密钥时，朗读使用微软的在线语音（edge-tts），需要朗读的回复文字会发送给微软。文字对话的回复默认不朗读。
- **其他网络连接**：检查更新时访问 GitHub；下载组件和语音模型时访问官方下载源或镜像。
- **执行前确认**：无法确认为只读的命令须经用户确认，确认窗口显示命令原文。也可启用命令沙箱，使此类命令在无网络、不能读取用户文件的环境中运行。
- **读屏黑名单**：密码管理器、聊天软件，以及标题含有网银、支付等关键词的窗口在截图中遮盖。识别依据是程序名和窗口标题，可能存在遗漏，名单可自行修改。
- **风险提示**：本程序能够执行命令并控制键盘和鼠标，模型可能出现误判。请在确认前查看具体内容，并备份重要文件。

## 测试状态

安装、启动、对话、更新、故障恢复和停止已在 GitHub 提供的 Windows Server 2022 和 2025 机器上通过自动测试，其中对话测试使用模拟模型。Windows 10、语音、多显示器以及各类杀毒软件的兼容性尚未在实体电脑上充分验证。

## 常见问题

**出现「Windows 已保护你的电脑」怎么办？**
安装包未购买代码签名证书，Windows 可能显示此提示。确认文件下载自本仓库后，选择「更多信息」→「仍要运行」。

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
| 免费下载、安装和使用 | 转发或另行上传安装包 |
| 分享本页链接 | 更改名称或作者后发布 |
| 制作介绍视频和文章，并注明作者与项目主页 | 发布修改版，或用于商业用途 |

介绍本项目时，请使用以下署名：

> Still Monika，作者 Mstwob：https://github.com/Mstwob/still-monika

完整条款见 [LICENSE](LICENSE)。第三方组件适用其各自的许可证。本程序曾用名 Monika in your heart，此前以该名称或其他许可证发布的版本，仍适用发布时所附的许可证。

本程序是爱好者作品，与 Team Salvato 和 Anthropic 无关，也未获其认可。《Doki Doki Literature Club!》及其角色的权利归 Team Salvato 所有。

## English

Still Monika is an AI companion and personal assistant for Windows 10/11 (x64). It offers text and voice chat, long-term memory, and, with the user's permission, screen reading and computer control. The interface is in Chinese.

- **Download:** the first package has not been published yet. It will be available only from the [Releases](https://github.com/Mstwob/still-monika/releases) page of this repository.
- **Requirements:** Windows 11 or Windows 10 22H2 (not yet verified on a physical PC), and an API key for a supported model service (Claude, DeepSeek, OpenAI, Gemini, OpenRouter), or a local Ollama server. Usage is billed by the provider.
- **Privacy:** data is stored locally. Content is sent to the services the user configures. Without a key for another speech service, replies that are read aloud are sent to Microsoft's online text-to-speech (edge-tts).
- **License:** free for personal, non-commercial use. Redistribution, rebranding, modified releases and commercial use require written permission. Videos and articles, including monetized ones, are welcome with credit to Mstwob and a link to this page. This repository does not include source code. See [LICENSE](LICENSE).

This is an unofficial fan work and is not affiliated with or endorsed by Team Salvato or Anthropic.
