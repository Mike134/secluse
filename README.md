<img src="docs/user/images/secluse_icon_flat.png" alt="Secluse" width="160">

# Secluse

Updated: 2026-12-14

**Secluse is a database app that runs only on your devices.** Build tables your way (contacts, books, expenses, appointments, anything), view them as a grid, list, Kanban board or calendar,
and keep them in sync across your Windows PCs and Android phones, **without any cloud
service**.

**[⬇ Download Secluse](https://github.com/Mike134/secluse/releases/latest)**: Windows 11 installer, Linux app and Android app, free.

*Secluse* is pronounced seh-KLOOS.

- **Private by design.** No account, no cloud, no analytics. Your data stays on your own
  devices and travels only across your own home network, encrypted. See the
  [privacy statement](docs/user/en/Privacy_Statement.md).
- **Works on one device, or many.** Secluse runs the same on a single PC or Android device as it does on multiple. To keep
  several devices in sync, install the optional **Secluse Hub** on one Windows PC.
- **Design your own tables.** Many field types, including dates, dropdowns, links between
  tables, formulas, ratings, images, barcodes and timers. Also recurring reminders,
  scripts, full-text search, CSV import and export, and templates.
- **Your data is safe.** Automatic daily backups, one-step restore, and a Health screen that
  explains any problem in plain words.

![How Secluse devices sync through the hub](docs/user/images/secluse_overview_image.png)

## Download

Get the newest version from **[Releases](https://github.com/Mike134/secluse/releases/latest)**:

| File                          | For                                                                 |
| ----------------------------- | ------------------------------------------------------------------- |
| `Secluse-Setup-<version>.exe` | Windows 11 (64-bit). Installs Secluse and, optionally, Secluse Hub. |
| `Secluse-<version>.apk`       | Android 10 or later.                                                |
| `Secluse-<version>-x86_64.AppImage` | Linux (64-bit Intel and AMD).                                       |
| `Secluse-<version>-x86_64.flatpak`  | Linux, the same app as a Flatpak, for those who prefer it.          |
| `SHA256SUMS.txt`              | Checksums, to confirm a download is intact.                         |

On the download page, pick the file for your device from **Assets**. Ignore **Source code
(zip)** and **Source code (tar.gz)**: GitHub adds them to every release, and here they only
contain these documents, not the app.

Early versions are not code-signed yet, so Windows SmartScreen may say the publisher is
unknown. Choose **More info → Run anyway** if you downloaded it from here. On Android,
allow installing from your browser when asked.

**Android only?** Secluse works fully on a single phone or tablet. But two or more Android
devices can't share data with each other on their own: syncing always goes through a 
**Secluse Hub**, and the Hub runs only on a Windows PC.

Once installed, **Settings → General → About and updates → Check for updates** tells you when a
newer version is out.

## Documentation

- **[Secluse User Guide](docs/user/en/Secluse_User_Guide.md)**: This is your starting point for the user guide.
- **[Advanced Topics](docs/user/en/Advanced_Topics.md)**: less common setups, such as private off-device
  backups or running two hubs.
- **[Privacy Statement](docs/user/en/Privacy_Statement.md)**
- **[Getting help](SUPPORT.md)** and **[Security Policy](SECURITY.md)**
- **[Third-party notices](https://github.com/Mike134/secluse/blob/main/THIRD-PARTY-NOTICES.txt)**: the open-source software Secluse is
  built with.

## Getting help and giving feedback

- **Questions and ideas:** start with the [User Guide](docs/user/en/Secluse_User_Guide.md), and
  **Settings → General → Health** in Secluse if something seems wrong. Then ask in [Discussions](https://github.com/Mike134/secluse/discussions).
- **Bugs and feature requests:** [open an issue](https://github.com/Mike134/secluse/issues/new/choose). See [SUPPORT.md](SUPPORT.md) for what to expect.
- **Security problems:** report them privately, as described in [SECURITY.md](SECURITY.md).

## Supporting Secluse

Secluse is free, with no ads and no paid version. If it's useful to you and you'd like to say
thanks, or help with its ongoing development and support, you can: 

[![Buy Me a Coffee](https://img.shields.io/badge/Buy_Me_a_Coffee-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/scearp)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/secluse)
[![PayPal](https://img.shields.io/badge/PayPal-003087?logo=paypal&logoColor=white)](https://www.paypal.com/donate/?hosted_button_id=WA2YZSKGV4LZ6)

It's never expected, and it doesn't change what you get.

## About

Secluse was built by Mike Nichols, an Information Technologist, in
collaboration with Claude (Anthropic). It is written in Flutter and Dart, with one code
base for Windows, Linux and Android. It is not available for Apple devices.

This repository holds releases and documentation only.

## Copyright and trademarks

© 2026 Mike Nichols, doing business as SCEARP. All rights reserved.

- You may download, install, use and share the **unmodified** Secluse installers and app,
  free of charge.
- The app, this documentation and the images here are otherwise not licensed for copying,
  modification or redistribution. If Secluse's source code is published later, it will come
  with its own license.
- **Secluse™** and the Secluse logo are trademarks of Mike Nichols (SCEARP). No license, now
  or later, grants the right to use them, so a modified or redistributed version must use a
  different name and logo.
- Secluse includes open-source software, each part under its own license; see
  [THIRD-PARTY-NOTICES.txt](https://github.com/Mike134/secluse/blob/main/THIRD-PARTY-NOTICES.txt).
