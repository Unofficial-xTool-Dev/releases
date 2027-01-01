## Latest update — 3.4.4 preview (December 31, 2026)

**[Download the latest Mac Apple Silicon installer (.dmg)](https://github.com/Unofficial-xTool-Dev/releases/releases/download/v3.4.4-rc.1/Unofficial-xTool-Dev-3.4.4-Mac-AppleSilicon-Installer.dmg)** | [Full release notes](https://github.com/Unofficial-xTool-Dev/releases/releases/tag/v3.4.4-rc.1)

- Improved OmniMask coin inner-face detection around reflective rims.
- AI scans, aligns, resizes and fills missing circles on each coin.
- Solid varnish-only circles with output verification and preview before printing.
- Local artwork resolution/PPI checks instead of generating unwanted SVGs.
- Retains accessibility fixes for Appearance, scaled dropdowns and shared editor menu.
- Graphical upgrade installer refreshes extension caches while preserving projects and original Studio.

**Official xTool Studio required first.** Mac 3.4.4 supports Apple Silicon with Studio 1.12.9 or 1.11.13; isolated install and upgrade passed. Windows 3.4.4 setup is pending native build verification; use the [Windows 3.4.2 installer](https://github.com/Unofficial-xTool-Dev/releases/releases/download/v3.4.2-rc.1/Unofficial-xTool-Dev-3.4.2-Windows-x64-Setup.exe) for now. The Windows build ZIP is not an installer. No automatic updates or new physical-print validation yet. Read the disclaimer below before downloading.

---

# Unofficial xTool Dev
## ⚠️ IMPORTANT DISCLAIMER — UNOFFICIAL SOFTWARE
> [!CAUTION]
> **THIS IS NOT OFFICIAL xTOOL SOFTWARE. DOWNLOAD, INSTALL, AND USE AT YOUR OWN RISK.**
>
> Unofficial xTool Dev is an independent community development project. It is not developed, authorized, endorsed, supported, or affiliated with xTool. Although it is designed to work with familiar xTool Studio workflows, compatibility and identical operation are not guaranteed.
>
> This software is experimental and provided **AS IS**, without express or implied warranties, including warranties of performance, compatibility, merchantability, or fitness for a particular purpose. Bugs or incompatibilities may result in failed prints, wasted materials, lost projects or data, device malfunction, equipment damage, or other losses.
>
> **To the fullest extent permitted by applicable law, the developers, maintainers, and contributors are not responsible or liable for damages, losses, injury, equipment or printer problems, warranty consequences, or other issues arising from downloading, installing, or using this software.** Nothing in this notice excludes rights or liability that cannot legally be excluded.
>
> Users are responsible for verifying compatibility, backing up their projects and settings, following the manufacturer's safety instructions, reviewing all print settings and placements before processing, and stopping operation if anything behaves unexpectedly. Never bypass printer safety features. If you are unwilling to accept the risks, do not download or use this software.
---
A community development project focused on making creative workflows with xTool equipment more accessible and efficient. This is an independent project, not affiliated with or endorsed by xTool.
## Downloads
**[Download Unofficial xTool Dev 3.4.2 — Mac & Windows preview](https://github.com/Unofficial-xTool-Dev/releases/releases/tag/v3.4.2-rc.1)**
- [Windows x64 setup (.exe)](https://github.com/Unofficial-xTool-Dev/releases/releases/download/v3.4.2-rc.1/Unofficial-xTool-Dev-3.4.2-Windows-x64-Setup.exe) — requires official Studio 1.12.9 x64.
- [Mac Apple Silicon graphical installer (.dmg)](https://github.com/Unofficial-xTool-Dev/releases/releases/download/v3.4.2-rc.1/Unofficial-xTool-Dev-3.4.2-Mac-AppleSilicon-Installer-1.12.9.dmg) — requires official Studio 1.12.9 or 1.11.13. Open the DMG, open the installer, and click **Install and Open**. No separate Node.js or Terminal commands. The previous Mac ZIPs are superseded.
Read the release notes and disclaimer before downloading. These preview installers create a separate local copy from a compatible official Studio installation. The Windows installation and both native profile launches passed; the Mac build and isolated profiles passed verification. Clean-Mac GUI launch, live printer tests and automatic updates remain unverified. Windows setup is unsigned; Mac is not notarized. Intel Mac is not supported in this preview.

> [!IMPORTANT]
> **Mac users: download the DMG linked above, not either of the legacy command ZIPs in release assets.** Install compatible official xTool Studio first. The 3.4.2 preview has reported accessibility issues with Appearance and enlarged dropdowns; a corrected installer is being tested.

## Uninstall (no commands required)
Save your projects and quit Unofficial xTool Dev first. Your original xTool Studio, projects and settings are separate.

**Mac:** In Finder, choose Go → Go to Folder and enter `~/Applications`. Move only `Unofficial xTool Dev.app` to Trash. Then go to `~/Library/Application Support/Unofficial xTool Dev` and move only the `Studio` folder to Trash. Keep the official `/Applications/xTool Studio.app`, `~/Library/Application Support/OmniStudio-Test`, `~/Library/Application Support/OmniStudio-Local` and project files. If you used an older command ZIP, save any files from that kit and move only the extracted kit to Trash.

**Windows:** In File Explorer, enter `%LOCALAPPDATA%\Unofficial xTool Dev` and move only the `Studio` folder to the Recycle Bin. Remove the Unofficial xTool Dev desktop shortcut and its shortcuts folder under `%APPDATA%\Microsoft\Windows\Start Menu\Programs`. Keep official xTool Studio, `%APPDATA%\OmniStudio-Test`, `%APPDATA%\OmniStudio-Local`, and your projects. The current Windows preview may need assistance reinstalling with preserved profiles.

Do not empty Trash or Recycle Bin until you have confirmed your projects and original Studio are intact.

## Development focus
- OmniMask: precise object masking, circular artwork placement, and batch placement.
- Accessibility: larger controls and adaptable interface themes.
- AI assistance: design and workflow guidance with user-selected providers.
- Local workflows and an online/offline profile switch.
- Versioned updates with signed release manifests and verified downloads (in development).
Features are under development; hardware and platform compatibility will be confirmed in the release notes.
## Feedback
Use [Issues](https://github.com/Unofficial-xTool-Dev/releases/issues) for feature requests and bug reports. Please do not include credentials, personal information, or private project files. This repository is intended for release information and project downloads, not redistribution of third-party application binaries.
[Support the project on Ko-fi](https://ko-fi.com/unofficialxtooldev).
