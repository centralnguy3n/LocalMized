<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.png">
    <img src="docs/assets/hero-light.png" alt="LocalMized: every account, its own browser" width="100%">
  </picture>
</p>

<p align="center">
  A free browser profile manager for <b>Windows</b>. Run many separate Chromium browsers side by side and control them from one window, a local API or an AI app.
</p>

<p align="center">
  <a href="https://github.com/centralnguy3n/LocalMized/releases/latest"><img alt="Windows x64" src="https://img.shields.io/badge/Windows-x64-D97757?style=flat-square&labelColor=27272A"></a>
  <a href="https://github.com/centralnguy3n/LocalMized/releases"><img alt="Latest version" src="https://img.shields.io/badge/version-3.3.4%20Beta-D97757?style=flat-square&labelColor=27272A"></a>
  <a href="LICENSE"><img alt="Free to use" src="https://img.shields.io/badge/price-free-D97757?style=flat-square&labelColor=27272A"></a>
  <a href="#api-and-mcp"><img alt="Local API and MCP" src="https://img.shields.io/badge/automation-API%20%2B%20MCP-D97757?style=flat-square&labelColor=27272A"></a>
  <a href="https://github.com/centralnguy3n/LocalMized/discussions"><img alt="Discussions" src="https://img.shields.io/badge/community-Discussions-D97757?style=flat-square&labelColor=27272A"></a>
  <a href="https://t.me/localmized"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-localmized-D97757?style=flat-square&logo=telegram&logoColor=white&labelColor=27272A"></a>
</p>

<p align="center">
  <a href="https://github.com/centralnguy3n/LocalMized/releases/latest/download/LocalMized.exe"><img alt="Download for Windows" src="https://img.shields.io/badge/Download-for%20Windows-D97757?style=for-the-badge&labelColor=27272A"></a>&emsp;<a href="https://github.com/centralnguy3n/LocalMized/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/centralnguy3n/LocalMized?style=for-the-badge&logo=github&label=Star&color=D97757&labelColor=27272A"></a>
</p>

<p align="center">
  <sub>One installer, about 15 MB. No account, no ads, no usage tracking.</sub>
</p>

> [!NOTE]
> **LocalMized does not collect any data.** It runs locally, on your own PC. Your profiles, cookies, logins and proxies stay there unless you export or sync them yourself, and nothing is sent to the author. The few outside services it needs are listed under [Privacy and security](#privacy-and-security).
>
> LocalMized is a personal project: the first one of its author, made and published by one person.

<br>

<h3 align="center">One window for every profile</h3>

<p align="center">
  Each profile is a separate browser with its own cookies, logins, extensions and history.<br>
  Sort them into <b>groups</b>, pin the ones you use most, add notes, and open or close many at once.
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/profiles-dark.png">
    <img src="docs/assets/profiles-light.png" width="100%" alt="The profile list with groups, proxies, notes and status">
  </picture>
</p>

<br>

<h3 align="center">A proxy and a fingerprint for each profile</h3>

<p align="center">
  Add HTTP, HTTPS or SOCKS5 proxies in bulk and check them all in one click. The time zone can follow the proxy.<br>
  If the proxy of a profile does not work, that profile <b>does not open</b>, so your real IP address is not used by mistake.
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/proxy-dark.png">
    <img src="docs/assets/proxy-light.png" width="100%" alt="The proxy list and the fingerprint settings">
  </picture>
</p>

<br>

<a id="api-and-mcp"></a>
<h3 align="center">Automate it with the local API and MCP</h3>

<p align="center">
  Create, open and control profiles from your own scripts, or let <b>Claude Code</b>, <b>Codex</b> and other MCP apps do it.<br>
  38 API addresses and 49 MCP tools, only on your PC by default and always behind an access token.
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/api-dark.png">
    <img src="docs/assets/api-light.png" width="100%" alt="The API and MCP page next to a terminal">
  </picture>
</p>

<br>

<h3 align="center">Take a profile with you, locked</h3>

<p align="center">
  Export a whole profile or only its cookies. Set a <b>password</b> and the file is encrypted.
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/lock-dark.png">
    <img src="docs/assets/lock-light.png" width="100%" alt="Exporting a profile with an optional password">
  </picture>
</p>

<br>

## What else is inside

- **Many at once:** create profiles from a list or from rows copied from Excel, edit names, proxies, tags and notes together, and place the open windows side by side.
- **From GPM Login:** import the names, proxies, groups and notes of your profiles.
- **Sync actions:** what you do in one profile is repeated in others, by the element on the page and not by its position.
- **Extensions:** add them from the Chrome Web Store, a `.crx` or `.zip` file, or a folder, for all profiles or only some.
- **Cookies:** import and export JSON, and import the Netscape format.
- **Recycle Bin:** deleted profiles can be restored.
- **Private server:** keep encrypted copies of your profiles on another PC of yours that runs LocalMized.
- **Desktop shortcuts:** open one profile directly from the desktop.
- **Chromium set up for you:** LocalMized downloads its own Chromium build on the first run and tells you when a new version is out.
- **Dark and light theme.**

## Current version

| | |
|---|---|
| **Version** | 3.3.4 Beta |
| **Build date** | 30 December 2026 |
| **System** | Windows 64-bit, tested on Windows 11 |
| **Installer** | `LocalMized.exe`, 14.5 MB |
| **Disk space** | About 25 MB for LocalMized and 790 MB for Chromium, plus your profiles |
| **Browser** | LocalMized build of Chromium 160.0.8195.45, from the [Releases](https://github.com/centralnguy3n/LocalMized/releases/tag/core) of this repository |
| **Proxies** | HTTP, HTTPS, SOCKS5 |
| **Automation** | 38 API addresses, 49 MCP tools |
| **Encryption of exported files** | XChaCha20-Poly1305, with a key made from your password (PBKDF2, 600,000 rounds) |
| **Activity log** | Kept for 15 days on your PC |
| **Price** | Free |

## Install

1. Download [`LocalMized.exe`](https://github.com/centralnguy3n/LocalMized/releases/latest/download/LocalMized.exe) from this page only.
2. Compare its checksum with the SHA-256 in the [release notes](https://github.com/centralnguy3n/LocalMized/releases/latest):

   ```powershell
   Get-FileHash .\LocalMized.exe
   ```

3. Run it. LocalMized is not code-signed yet, so Windows may show **Windows protected your PC**. If the SHA-256 matches, choose **More info**, then **Run anyway**.
4. Keep the suggested folder, or press **Browse...** to choose another one. In a folder of your own choice, LocalMized also keeps Chromium, your profiles, settings and logs. It must be on a fixed drive of your PC.
5. On the first run, LocalMized downloads its Chromium build from this repository. Wait until it is ready, then press **New profile**.

## Quick start with the API

> [!NOTE]
> The API runs locally, on your own PC. `localhost` means "this computer", so the address below is the same for everyone. By default, other computers and the internet cannot reach it.

Open **API & MCP**, press **Generate token**, then:

```powershell
$h = @{ Authorization = "Bearer <token>" }
(Invoke-RestMethod http://localhost:9695/api/v1/profiles -Headers $h).data.profiles | Format-Table name, group, status
```

For Claude Code, press **Copy command** on the same page and run it in a terminal.

<details>
<summary><b>API addresses</b></summary>
<br>

All addresses run locally, on your own PC, and start with `http://localhost:9695/api/v1/`. Every reply is `{"success", "data", "message"}`.

| Area | Addresses |
|---|---|
| Profiles | `profiles` · `profiles/{id}` · `profiles/create` · `profiles/update/{id}` · `profiles/clone/{id}` · `profiles/delete/{id}` · `profiles/restore/{id}` |
| Run | `profiles/start/{id}` · `profiles/stop/{id}` · `profiles/request/{id}` · `profiles/clear-cache/{id}` |
| Windows | `windows/arrange` · `windows/show/{id}` · `sync/start` · `sync/stop` |
| Cookies | `profiles/export-cookies/{id}` · `profiles/import-cookies/{id}` |
| Groups | `groups` · `groups/create` · `groups/update` · `groups/delete` |
| Proxies | `proxies` · `proxies/create` · `proxies/update/{id}` · `proxies/change-ip/{id}` · `proxies/delete/{id}` · `proxies/assign` · `proxies/check` |
| Extensions | `extensions` · `extensions/create` · `extensions/update-state/{id}` · `extensions/delete/{id}` |
| Browser | `browsers/versions` · `browsers/update` · `tabs/{id}` · `navigate/{id}` · `screenshot/{id}` |
| Log | `logs` |

</details>

<details>
<summary><b>Apps made for GPM Login</b></summary>
<br>

Press **Copy the GPM Login address** in **API & MCP** and use it in the app instead of `http://localhost:9495/api/v1`. It answers every call of the [GPM Login Global API](https://api-docs.gpmloginapp.com/) in the same form, only on your own PC. The address holds a secret key and its answers show proxy accounts, so do not share it.

- **One browser:** `browser_type` and `os_type` accept `1` only, and all profiles use the installed Chromium version.
- **Groups** have no separate id. Their name is their id, and they are listed by name.
- **Not offered:** `custom_user_agent`, because a name that differs from the real browser is easy to notice, `bypass_proxy_extensions`, because it would show the IP of your PC, and `task_bar_title`, because LocalMized numbers the taskbar icons itself. A call that uses one of them is refused and says so.
- **`webrtc_mode` 3** (Real) never shows the IP of your PC behind a proxy. WebRTC then shows no IP.
- **`profiles/request/{id}`** reads the cookies at that moment. It returns redirects without following them and does not save new cookies. A website can tell such a request from one sent by a browser.

</details>

<details>
<summary><b>FAQ</b></summary>
<br>

- **Does it cost money?** No. LocalMized is free.
- **Which Windows do I need?** 64-bit Windows. It is tested on Windows 11.
- **How do I get a new version?** From version 3.3.1 on, press **Updates** at the top right, then **Update**. LocalMized downloads the new version, checks it, closes and opens again. Open profiles stay open. Older versions: download it from [Releases](https://github.com/centralnguy3n/LocalMized/releases) and run it.
- **Is it open source?** No. This repository holds the installer, the documentation and the issue tracker. The source code is not public.
- **Where is my data?** On your PC, in `%LOCALAPPDATA%\LocalMized`, or in the install folder if you chose your own. Nothing is sent to the author.
- **Can I change the folder later?** An update stays in the same folder. To move only the profiles, open **Settings**, **Data & connection**, **Move to another folder**.
- **What does uninstalling remove?** LocalMized and its Chromium. Your profiles stay on your PC.
- **Can a website still notice changed fingerprint values?** Yes, a strict site can.
- **I forgot the password of an exported file. Can you open it?** No. Nobody can open the file without its password.
- **Can I use the API over the internet?** Use a VPN. Do not open the port on your router, because the token is sent unencrypted.

</details>

## Privacy and security

- **Kept on your PC:** the profile list, proxies and settings are protected with your Windows account.
- **No tracking:** LocalMized sends no usage data. It connects to GitHub for Chromium, to Google for Widevine, chromedriver and extensions, to `ipwho.is`, `ip-api.com` or `ipinfo.io` to find the country and time zone of a connection, to the proxies you add, and to your own private server if you set one up.
- **Keep secrets private:** never post cookies, proxy accounts, exported profiles or your access token in an issue.
- **Found a security problem?** Report it privately as described in [SECURITY.md](SECURITY.md).

Use LocalMized only with accounts that you own or are allowed to manage, and follow the rules of each website.

## Community

- **Questions and ideas:** [Discussions](https://github.com/centralnguy3n/LocalMized/discussions)
- **Bugs:** [Issues](https://github.com/centralnguy3n/LocalMized/issues/new/choose)
- **Telegram:** [t.me/localmized](https://t.me/localmized)

## Release policy

LocalMized is developed in Vietnam. It is inspired by tools that manage many Chrome profiles, and it helps people organise different kinds of work on one PC.

- **Free and not for profit:** there is no paid version, there are no ads, and no user data is sold. If someone charges you to download or use LocalMized, it is not the author.
- **One official source:** every version is published only on [Releases](https://github.com/centralnguy3n/LocalMized/releases), with a SHA-256 so that you can check the file.
- **Lawful use:** LocalMized is not made for breaking the law. Do not use it for fraud, spam, access to other people's accounts without permission, or any other illegal activity.
- **Laws that apply to users:** in Vietnam, follow the laws in force, including the [Law on Cybersecurity No. 116/2025/QH15](https://vanban.bocongan.gov.vn/co-so-du-lieu-van-ban/luat-an-ninh-mang-1768902649) and the [Law on Personal Data Protection No. 91/2025/QH15](https://congbaocdn.chinhphu.vn/CongBaoCP/VanBan/2025/6/45578/57730-1-2025971-97291-2025-qh15.pdf) (both in Vietnamese). In other countries, also follow the laws of the place where you use it.
- **Responsibility:** the software is provided as is, without warranty. You are responsible for how you use it, as described in the [LICENSE](LICENSE).

## License

LocalMized is free for personal and commercial use. You may not sell, modify or reverse engineer it. See [LICENSE](LICENSE). The libraries it uses are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

<p align="center"><sub>LocalMized is not affiliated with or endorsed by Google, Anthropic or OpenAI.</sub></p>
