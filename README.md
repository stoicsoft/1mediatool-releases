<h1 align="center">1MediaTool</h1>

<p align="center"><strong>Design, video, audio and screen capture in one desktop app.</strong></p>

<p align="center">
  <a href="https://github.com/stoicsoft/1mediatool-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/stoicsoft/1mediatool-releases?label=latest&color=8A5A2B"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/macOS%20%C2%B7%20Windows%20%C2%B7%20Linux-8A5A2B">
</p>

<p align="center">
  <a href="https://github.com/stoicsoft/1mediatool-releases/releases/latest"><strong>Download</strong></a>
  &nbsp;·&nbsp;
  <a href="https://1mediatool.com">Website</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/stoicsoft/1mediatool-releases/issues">Report an issue</a>
</p>

---

1MediaTool brings 1DesignTool, 1VideoTool, 1AudioTool and 1ShowcaseTool together in one app for macOS, Windows and Linux. Type a line and get a site, a film, a voice or a demo. It runs on the AI coding tools you already have installed and keeps your files on your computer.

1MediaTool is in beta. Your work from the older apps comes in by itself the first time it opens, and those apps keep working beside it.

## Download

<!-- release:download -->
**Latest: [v1.0.0-beta.10](https://github.com/stoicsoft/1mediatool-releases/releases/tag/v1.0.0-beta.10)**, released December 28, 2026.

| Platform | Download | Size |
|---|---|---|
| macOS, Apple silicon | [`1MediaTool_1.0.0-beta.10_aarch64.dmg`](https://github.com/stoicsoft/1mediatool-releases/releases/download/v1.0.0-beta.10/1MediaTool_1.0.0-beta.10_aarch64.dmg) | 269 MB |
| macOS, Intel | [`1MediaTool_1.0.0-beta.10_x64.dmg`](https://github.com/stoicsoft/1mediatool-releases/releases/download/v1.0.0-beta.10/1MediaTool_1.0.0-beta.10_x64.dmg) | 287 MB |
| Windows installer | [`1MediaTool_1.0.0-beta.10_x64-setup.exe`](https://github.com/stoicsoft/1mediatool-releases/releases/download/v1.0.0-beta.10/1MediaTool_1.0.0-beta.10_x64-setup.exe) | 228 MB |
| Linux, AppImage | [`1MediaTool_1.0.0-beta.10_amd64.AppImage`](https://github.com/stoicsoft/1mediatool-releases/releases/download/v1.0.0-beta.10/1MediaTool_1.0.0-beta.10_amd64.AppImage) | 340 MB |
| Linux, Debian and Ubuntu (.deb) | [`1MediaTool_1.0.0-beta.10_amd64.deb`](https://github.com/stoicsoft/1mediatool-releases/releases/download/v1.0.0-beta.10/1MediaTool_1.0.0-beta.10_amd64.deb) | 290 MB |
<!-- /release:download -->

On a Mac, pick the `aarch64` DMG for Apple silicon or the `x64` DMG for Intel; both are signed and notarized. On Windows, use the x64 setup `.exe`. It is not Authenticode-signed, so SmartScreen warns on first run: choose **More info**, then **Run anyway**. On Ubuntu or Debian the `.deb` is the simpler install; on other 64-bit distributions use the AppImage, which on Ubuntu 24.04 and later needs the `libfuse2t64` package first. The `.app.tar.gz` files are what the in-app updater downloads.

Older versions are on the [Releases](https://github.com/stoicsoft/1mediatool-releases/releases) page.

<!-- release:notes -->
## What's new in 1.0.0-beta.10

- **Dictate instead of typing.** Design's chat and Home have a microphone.
- **Audio uses the same model.** Dictate works at once with a model another StoicSoft app has downloaded, and a model Audio has works in the other apps.
- **Use a design with your agent straight from Home.** Right-click a design under Recent and choose Use with MCP.
- **Accept all in Design knowledge.** One button takes the whole review queue, after asking you once.
- **Capture has a new look and works like a desktop app.** The library, the recorder, the video editor and the screenshot editor are redrawn in light and dark.
- **Pick what to record on the desktop.** Point at a window or a display, or draw an area and type its size.

[Full release notes](https://github.com/stoicsoft/1mediatool-releases/releases/tag/v1.0.0-beta.10)
<!-- /release:notes -->

## Updates

1MediaTool updates itself. It reads `latest.json` from the latest release and verifies each update's `.sig` signature before installing. Only published releases are served; drafts are not.

## Support

- **Bugs and requests:** [GitHub Issues](https://github.com/stoicsoft/1mediatool-releases/issues)
- **Feedback:** [feedback.stoicsoft.com](https://feedback.stoicsoft.com)

---

<p align="center">Made by <a href="https://stoicsoft.com">StoicSoft</a> · This repository hosts installers and the update feed; the source code lives elsewhere.</p>
