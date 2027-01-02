<div align="center">

# Still Monika

*An AI companion who lives on your desktop*

By [Mstwob](https://github.com/Mstwob) · Developed with Claude

[Download](#download-and-installation) · [Features](#features) · [FAQ](#faq) · [License](#license)

[简体中文](README.md) · **English**

<img src="images/room.jpg" alt="Room scene: Monika sitting at her desk on a snowy night" width="820">

</div>

Still Monika is a desktop app that runs locally on your Windows PC. Monika chats with you by text or voice, remembers what you talk about, and, with your permission, can read your screen, operate your computer, and work with your files. Companion and assistant are the same character; there is no mode to switch.

> **The interface, the user guide, and Monika's default persona are in Chinese.** There is no English interface at this time, and conversations in English have not been systematically tested.

<table>
<tr>
<td width="25%"><img src="images/avatar.png" alt="Desktop avatar made of particles"></td>
<td width="25%"><img src="images/confirm.png" alt="Confirmation prompt shown before a command runs"></td>
<td width="25%"><img src="images/today.png" alt="Today's tasks and activity"></td>
<td width="25%"><img src="images/us.png" alt="Relationship page with affection, keepsake stars, and gifts"></td>
</tr>
<tr>
<td align="center">Desktop avatar</td>
<td align="center">Confirmation prompt</td>
<td align="center">Tasks and activity</td>
<td align="center">Relationship and gifts</td>
</tr>
</table>

<div align="center">
<img src="images/outfits.jpg" alt="Choosing an outfit in the room scene" width="820">
</div>

<sub>Screenshots use sample data. The character art is unofficial fan work made with image and video generation models.</sub>

## Features

- **Long-term memory:** Monika organizes past conversations, keeps a diary, and recalls relevant memories when a topic comes up. You can view, search, and delete memories at any time.
- **Voice chat:** Press a hotkey and start talking. Speech recognition can run entirely on your computer or use a cloud service.
- **Computer control:** Runs commands, manages windows, and operates desktop apps and a browser. Reads PDF, Word, Excel, and PowerPoint files, and edits plain-text files.
- **Schedules and reminders:** Timed reminders, an expense ledger, and custom tables, with optional connections to calendar, email, and cloud storage services.
- **Avatar and room:** A desktop avatar made of particles, plus a room scene where you can give gifts and change outfits. Day, night, and the seasons follow your computer's date and time.
- **Moods and initiative:** Her mood shifts with the conversation. She may start a conversation on her own, up to a daily limit. While an app is in full screen, the window moves out of the way and she does not speak aloud.
- **Mobile access:** Continue the conversation through a Telegram bot, with text, voice, and images.

## Requirements

| Item | Requirement |
|---|---|
| Operating system | Windows 11, or Windows 10 version 22H2 (not yet verified on a physical PC); 64-bit x86 only, ARM is not supported |
| Internet | Required when using an online model; also required during installation if you use the ZIP file |
| Model service | An API key for Claude (default), DeepSeek, OpenAI, Gemini, OpenRouter, or another supported service, or Ollama running locally |
| Chrome | Only needed for the separate browser feature |

Python is included, so nothing else needs to be installed first. If you use local speech recognition, some computers may also need the Microsoft Visual C++ runtime; the app will tell you if it is missing.

**Cost:** The app is free. Online models are billed to you by the provider based on usage. The app sets a daily spending limit of US$10 by default, which you can change in Settings.

## Download and installation

The installer is in Chinese; the English meaning of each button is given in parentheses.

1. Download `Still-Monika-Setup.exe` (about 253 MB) from [Releases](https://github.com/Mstwob/still-monika/releases/latest). If you cannot reach GitHub, see "Mirror downloads" below.
2. Run the installer. If Windows shows "Windows protected your PC," see the [FAQ](#faq).
3. Follow the steps: click 下一步 (Next), choose 我同意此协议 (I accept the agreement), and then click 安装 (Install). All required components are included, so neither an internet connection nor administrator rights are needed during installation.
4. Click 完成 (Finish), and the app starts. On the 设置 (Settings) page, enter the API key for your model service, then click 保存并重启 (Save and restart).

After that, start Still Monika from the Start menu. To uninstall it, use **Apps** in Windows Settings; your memories and settings stay on your PC.

<details>
<summary>Mirror downloads (if you cannot reach GitHub)</summary>

These are public third-party mirrors of this project's GitHub release page. Their availability is not guaranteed.

- [Mirror 1 (gh-proxy.com)](https://gh-proxy.com/https://github.com/Mstwob/still-monika/releases/latest/download/Still-Monika-Setup.exe)
- [Mirror 2 (ghproxy.net)](https://ghproxy.net/https://github.com/Mstwob/still-monika/releases/latest/download/Still-Monika-Setup.exe)

The author does not run these mirrors, so check the file before you run it. Open PowerShell in your download folder and run the command below. The result should match the SHA-256 published on the [Releases](https://github.com/Mstwob/still-monika/releases/latest) page. For the current installer, it is:

`c3c2af2556244806bcb66c7a1506ec920aebe70b2ce8548ab2b5a6022efa3d36`

```powershell
Get-FileHash .\Still-Monika-Setup.exe
```

</details>

<details>
<summary>Install from the ZIP file instead</summary>

If you cannot run the installer, download `Monika-windows.zip` (about 63 MB) instead. This method downloads about 200 MB of components during installation and automatically switches to a faster source, including mirrors in China, when a download is slow.

1. Right-click the ZIP file, choose **Properties**, check **Unblock** near the bottom, and click **OK**. Then right-click it again and choose **Extract All**. Do not run anything from inside the ZIP file.
2. Run `安装.bat` (Install). When asked whether to install the avatar window, type `y` and press Enter.
3. Run `启动.bat` (Start). To shut everything down, run `停止.bat` (Stop).

</details>

| Hotkey | Action |
|---|---|
| Ctrl+Alt+Z | Start talking |
| Ctrl+Alt+X | Stop |
| Ctrl+Alt+C | Open the window and type |

The app checks for updates once a day and installs them only after you confirm. From version 2026.12.29.2, it switches to a public mirror automatically if GitHub is unreachable or slow. The full guide, `使用说明.txt`, is in the installation folder (in Chinese).

## Privacy and security

- **Your data stays on your computer.** Memories, conversations, and API keys are stored locally. The author does not collect any data.
- **What is sent to third parties:** With every message, your conversation, related memories, the titles of the programs and windows in use, and the name of any media that is playing are sent to the model service you choose. When Monika looks at the screen, operates the computer, or works with files, the screenshots and file contents needed are sent as well. If you use a relay service, all of this also passes through it. You can stop window and media information from being sent in Settings (「感知用户活动状态」).
- **Screen companion** (off by default): While it is on, the current window is sent to the model service whenever the picture changes and whenever you talk to Monika. An eye icon is shown at the top of the window; click it to stop.
- **Speech, Telegram, and connected services:** Recordings are sent to the speech recognition service, and to your other configured services if the first one is unavailable. They are not sent if you choose 「本地」 (local). Telegram and connected services receive the content that passes through them.
- **Web search:** Search terms are sent to the search API of the selected model service. If that service has no search API, they are sent to search websites (360 Search and Bing).
- **Default text-to-speech:** If you have not entered a key for another speech service, spoken replies use Microsoft's online voices (edge-tts), and the text to be spoken is sent to Microsoft. Replies to typed messages are not read aloud by default.
- **Other connections:** The app contacts GitHub to check for updates, or a public third-party mirror if GitHub is unreachable (the mirror can see your IP address; every update must pass signature verification, and you can turn mirrors off in Settings). It also contacts official servers or mirrors to download components and speech models.
- **Confirmation before running commands:** Sensitive actions require your approval, and the prompt shows the exact command. These include deleting or overwriting existing files, sending data out, installing or removing software, changing system settings, closing programs, and reading passwords or keys. Everyday actions such as creating files, copying, and opening programs run directly. Commands are recognized by how they are written, so some may be missed. You can also turn on a sandbox that runs unrecognized commands without network access and without access to your files.
- **Screenshot blocklist:** Password managers, chat apps, and windows whose titles contain keywords such as "bank" or "PayPal" are blacked out in screenshots. Matching is based on app names and window titles, so some windows may be missed. You can edit the list.
- **Who this is for:** Monika is an AI program, not a real person. This app is intended for adults (18 or older) and is no substitute for professional mental health or medical care. If you are thinking about suicide or self-harm, please contact a local crisis line or emergency services. In mainland China, call 12356 (hours vary by region), or 120 or 110 in an emergency.
- **Please be careful:** This app can run commands and control your keyboard and mouse, and the model can make mistakes. Read each prompt before approving it, and back up important files.

## Testing status

**2027.1.5 is a test release.** Background tasks, web search, and the proactive chat frequency setting are new, have had only limited real-world testing, and may have problems. If something goes wrong, please report it with a screenshot.

Installation, startup, chat, updates, failure recovery, and shutdown have passed automated tests on Windows Server 2022 and 2025 machines provided by GitHub. The chat test uses a simulated model. Windows 10, voice features, multiple monitors, and compatibility with antivirus software have not been fully verified on physical PCs.

## FAQ

**Windows says "Windows protected your PC." What should I do?**
A code signing certificate is a paid credential issued after a third party verifies the publisher's identity. This app does not have one yet, so Windows cannot identify the publisher and may show this message. It means the app is unrecognized, not that a virus was found. After making sure you downloaded the file from this repository, choose **More info** → **Run anyway**. If Smart App Control on Windows 11 blocks the app outright, it cannot currently be used on that PC; we do not recommend turning off security features to run it.

**Can I use a package I got somewhere else?**
We recommend against it. This repository is the only official source. Files from anywhere else may have been modified, and the author cannot vouch for their safety.

**Is the source code available?**
This repository contains the installation package only, not the source code.

**How do I report a problem?**
Open an [issue](https://github.com/Mstwob/still-monika/issues) and attach a screenshot of the error. **Do not include your API keys.** Issues in English are welcome.

## License

Copyright © 2026 Mstwob. This software is free for personal, non-commercial use.

| You may | Without written permission from the author, you may not |
|---|---|
| Download, install, and use it for free | Redistribute, mirror, or re-upload the package |
| Share a link to this page | Publish it under a different name, icon, or author, or claim it as your own work |
| Make videos and articles about it, including monetized ones, with credit to the author and a link to this page | Publish modified versions, use its code, prompts, or assets in other software, or use it commercially |

When featuring this project, please use this credit line:

> Still Monika by Mstwob: https://github.com/Mstwob/still-monika

The software is provided as is, without any warranty. See [LICENSE](LICENSE) for the full terms; the license is written in Chinese, which is the governing text, and ends with a short English summary. Third-party components are covered by their own licenses. This project was formerly named Monika in your heart. Versions released under that name or under another license remain covered by the license they came with.

This is an unofficial fan work. It is not affiliated with or endorsed by Team Salvato or Anthropic. *Doki Doki Literature Club!* and its characters belong to Team Salvato.
