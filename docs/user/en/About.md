# About Secluse
Last Reviewed: 2026-11-30

## Why Secluse exists

I built Secluse so my everyday information could stay private, on my own devices, without
depending on outside services. I also wanted one place to build small apps of my own, like the
Agenda, without having to find and install a new app on Windows and Android each time.

*Mike Nichols*

## What it stands for

- **Your data stays yours.** It lives only on your own devices and travels only across your
  own home network, encrypted. Secluse never sends it to OneDrive, Google Drive, Dropbox or any
  other cloud service; where you keep your backups is up to you. See the
  [Privacy Statement](Privacy_Statement.md).
- **Nothing to sign up for.** No account, no cloud, no analytics and no ads.
- **Free.** There's no paid version and nothing held back.
- **You decide when to update.** Secluse only checks for a new version when you ask it to.
- **Everything is in the app.** Anything you need, from pairing a device to restoring a
  backup, is in Settings or on a screen, never a script or a command line.

## How it was built

Secluse was built by Mike Nichols, a retired global information technologist, together with
Claude (Anthropic), using the Claude desktop app and Claude Code. Mike set the direction, made
the decisions and tested every release; Claude wrote most of the code and the first drafts of
this guide.

Mike's own data has lived in Secluse since September 2026, so every release is used day to day
on his Windows PCs and Android phone before it's published.

## Built with

- **Flutter and Dart:** one code base for Windows and Android.
- **SQLite** stores your data, with a sync layer that merges changes field by field.
- **QuickJS** runs scripts, **TrinaGrid** draws the grid, and **Inno Setup** builds the
  Windows installer.

**Settings → General → About and updates → Open-source licences** lists every component and
its licence.

## Version and updates

**Settings → General → About and updates** shows the version you have, with **Check for
updates**. What changed in each version is in its release notes, on the
[Releases](https://github.com/Mike134/secluse/releases) page. Secluse Hub has the
same **About and updates** in its own window.

## Help and contact

- **Questions and ideas:** [Discussions](https://github.com/Mike134/secluse/discussions).
- **Bugs and feature requests:** [open an issue](https://github.com/Mike134/secluse/issues/new/choose).
- **Security problems:** report them privately, as described in the
  [Security Policy](Security_Policy.md).
- **What to expect:** [Support](Support.md).
- **No GitHub account?** Email contact@secluse.app.

## Copyright and supporting Secluse

© 2026 Mike Nichols, doing business as SCEARP. See
[Copyright and trademarks](README.md#copyright-and-trademarks) for what you may do with
Secluse, and [Supporting Secluse](README.md#supporting-secluse) if you'd like to say thanks.
