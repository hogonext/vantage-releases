# Vantage Releases

Signed desktop releases and updater manifest for **Vantage by HogoNext**.
Source code is private; this repository distributes binaries, `latest.json`, and the Windows MSIX Build button helpers.

## Latest release: v1.0.0

Released January 1, 2027 — [Vantage v1.0.0 release page](https://github.com/hogonext/vantage-releases/releases/tag/v1.0.0)

| Platform | Download |
|---|---|
| Windows 10/11 x64 (NSIS installer) | [Vantage_1.0.0_x64-setup.exe](https://github.com/hogonext/vantage-releases/releases/download/v1.0.0/Vantage_1.0.0_x64-setup.exe) |
| Linux x64 (.deb) | [Vantage_1.0.0_amd64.deb](https://github.com/hogonext/vantage-releases/releases/download/v1.0.0/Vantage_1.0.0_amd64.deb) |
| Linux x64 (AppImage) | [Vantage_1.0.0_amd64.AppImage](https://github.com/hogonext/vantage-releases/releases/download/v1.0.0/Vantage_1.0.0_amd64.AppImage) |
| Updater manifest | [latest.json](https://github.com/hogonext/vantage-releases/releases/latest/download/latest.json) |
| Checksums | [SHA256SUMS](https://github.com/hogonext/vantage-releases/releases/download/v1.0.0/SHA256SUMS) |
| All releases | [Latest assets](https://github.com/hogonext/vantage-releases/releases/latest) |

Vantage checks `latest.json` for in-place updates. Both the Linux AppImage and Windows NSIS installer are signed for the built-in updater (separate from OS Authenticode signing; the Windows installer may trigger SmartScreen). The manifest lists both `linux-x86_64` and `windows-x86_64`.

## Windows MSIX Build button

1. Download the latest helpers from this release:
   - [build-msix.cmd](https://github.com/hogonext/vantage-releases/releases/latest/download/build-msix.cmd)
   - [build-msix.ps1](https://github.com/hogonext/vantage-releases/releases/latest/download/build-msix.ps1)
   - [msix.config.example.json](https://github.com/hogonext/vantage-releases/releases/latest/download/msix.config.example.json)
2. Put `build-msix.cmd` and `build-msix.ps1` in Vantage's `scripts/` folder. Optionally copy `msix.config.example.json` to `msix.config.json` and adjust the Partner Center identity if needed (defaults use `HoDang.HogoNextVantage`, publisher `CN=880FAEA6-3E0B-496E-B55F-7F7A4AE76040`, display name `Ho Dang`, app name `HogoNext Vantage`; legacy configs migrate automatically).
3. Double-click `build-msix.cmd`. It requests elevation, checks/auto-installs missing prerequisites with winget (Node.js LTS, Rustup, Visual Studio C++ Build Tools, Windows SDK / MakeAppx, WebView2 Runtime), builds Vantage with Tauri, stages resources/icons, and packs `target\msix\output\Vantage_<version>_x64.msix` using MakeAppx.

`build-msix.ps1` self-updates from this repository's latest release: when the remote `$BuildScriptVersion` is newer than the local copy (v1.0.0 ships script version **7**, unchanged from v0.8.0 and including the microphone capability for local voice typing), it replaces itself and restarts. `build-msix.cmd` is the stable launcher and stays as downloaded. The v1.0.0 release keeps all three helpers attached so Windows Build buttons keep working against the latest release.

## Version history

- **v1.0.0** — Voice-first Command Mode on by default: prompt-box HUD, natural Vietnamese/English requests, AI planner, push-to-talk/continuous listening, auto-run or review, inline Edit/Retry/Open Log actions, suggestions/autocomplete/history and a filterable command log. Controls Vantage, the controlled browser, Excel and PowerPoint (Windows COM), native Windows apps via UI Automation, any installed app by name, allowlisted system actions, a generic app agent and an opt-in vision agent. Also includes local VietNote streaming dictation (Vietnamese + English), floating HUD, optional final accuracy pack, deterministic cleanup, replacements, audio-file transcription, optional AI polish, the OpenCode AI provider, editable Editor tables, media crop/compress/relink, offline spellcheck with Telex/VNI suggestions, inline AI actions, Canvas ELK auto-layout, F8 Properties and the compact multi-select toolbar. This release rolls up all changes since v0.8.0.
- **v0.8.0** — Local realtime voice typing in English and Vietnamese (Whisper Small + PhoWhisper Small, Voice typing settings panel), Linked pairs, Canvas links, Backlinks diagrams group, Linked documents panel, Send snapshot to Editor, Create diagram from outline in the selection menu, tab reordering, complete Command Palette actions, search match reveal, all Canvas toolbar tools visible, 30 Color Themes restored, Distraction Mode and Canvas Create decision brief removed, MSIX microphone capability.
- **v0.7.0** — Relationship Maps and connectors, in-app media/PDF viewers, paste attachments at cursor, Obsidian-style clickable wikilinks, Ctrl+T Templates, image zoom/pan, Editor AI Action dialog, simplified Preview/export presets.
- **v0.6.0** — Active model footer, slash-menu writing actions, quick Clarify/Brief, refreshed dialogs, 8192-token Local AI context.
- Earlier releases are available on the [Releases page](https://github.com/hogonext/vantage-releases/releases).
