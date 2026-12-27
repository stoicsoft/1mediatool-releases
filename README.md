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
**Latest: [v1.0.0-beta.8](https://github.com/stoicsoft/1mediatool-releases/releases/tag/v1.0.0-beta.8)**, released December 27, 2026.

| Platform | Download | Size |
|---|---|---|
| macOS, Apple silicon | [`1MediaTool_1.0.0-beta.8_aarch64.dmg`](https://github.com/stoicsoft/1mediatool-releases/releases/download/v1.0.0-beta.8/1MediaTool_1.0.0-beta.8_aarch64.dmg) | 258 MB |
| macOS, Intel | [`1MediaTool_1.0.0-beta.8_x64.dmg`](https://github.com/stoicsoft/1mediatool-releases/releases/download/v1.0.0-beta.8/1MediaTool_1.0.0-beta.8_x64.dmg) | 273 MB |
| Windows installer | [`1MediaTool_1.0.0-beta.8_x64-setup.exe`](https://github.com/stoicsoft/1mediatool-releases/releases/download/v1.0.0-beta.8/1MediaTool_1.0.0-beta.8_x64-setup.exe) | 218 MB |
| Linux, AppImage | [`1MediaTool_1.0.0-beta.8_amd64.AppImage`](https://github.com/stoicsoft/1mediatool-releases/releases/download/v1.0.0-beta.8/1MediaTool_1.0.0-beta.8_amd64.AppImage) | 328 MB |
| Linux, Debian and Ubuntu (.deb) | [`1MediaTool_1.0.0-beta.8_amd64.deb`](https://github.com/stoicsoft/1mediatool-releases/releases/download/v1.0.0-beta.8/1MediaTool_1.0.0-beta.8_amd64.deb) | 277 MB |
<!-- /release:download -->

On a Mac, pick the `aarch64` DMG for Apple silicon or the `x64` DMG for Intel; both are signed and notarized. On Windows, use the x64 setup `.exe`. It is not Authenticode-signed, so SmartScreen warns on first run: choose **More info**, then **Run anyway**. On Ubuntu or Debian the `.deb` is the simpler install; on other 64-bit distributions use the AppImage, which on Ubuntu 24.04 and later needs the `libfuse2t64` package first. The `.app.tar.gz` files are what the in-app updater downloads.

Older versions are on the [Releases](https://github.com/stoicsoft/1mediatool-releases/releases) page.

<!-- release:notes -->
## What's new in 1.0.0-beta.8

- **A posting queue for your clips, in Video.** Clipping now plans when each clip goes out on TikTok, Reels and Shorts.
- **Take the approved posts along as one folder.** Export package makes a folder for each post, with the video, its cover, its words and its subtitles, and a `schedule.csv` with every time.
- **See how your clips did.** Results shows views, the share watched, likes, shares and comments beside each clip's score.
- **An agent can fix one clip.** The edit tools take a `clip`, so an agent can change its crop or captions and leave the rest alone.
- **Settings → MCP access names the agents that only know an older app.** Installing 1MediaTool doesn't change your agents' settings, so an agent set up for 1DesignTool keeps using it until you connect 1MediaTool.
- **Capture says what it can do on your computer.** Where the screen can't be recorded as video, the first-run choice says "Screenshots", and a run an agent asks for says it takes a picture of each…

[Full release notes](https://github.com/stoicsoft/1mediatool-releases/releases/tag/v1.0.0-beta.8)
<!-- /release:notes -->

## Updates

1MediaTool updates itself. It reads `latest.json` from the latest release and verifies each update's `.sig` signature before installing. Only published releases are served; drafts are not.

## Support

- **Bugs and requests:** [GitHub Issues](https://github.com/stoicsoft/1mediatool-releases/issues)
- **Feedback:** [feedback.stoicsoft.com](https://feedback.stoicsoft.com)

---

<p align="center">Made by <a href="https://stoicsoft.com">StoicSoft</a> · This repository hosts installers and the update feed; the source code lives elsewhere.</p>
