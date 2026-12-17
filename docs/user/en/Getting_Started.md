# Getting Started with Secluse
Updated: 2026-12-16

**First, choose your setup:** Secluse on one device, or several devices syncing through a hub
on a Windows PC or a Linux computer, or everything on Linux. [Choosing your setup](Choosing_Your_Setup.md) helps you
pick, then takes you through it step by step. This page has the details for each step.

## System Requirements

##### Secluse App
- Windows 11 x64
- Android 10 or later
- Linux x64 with a desktop: Ubuntu 24.04, Linux Mint 22 or later, and other current
  distributions (see [Installing on Linux](#installing-on-linux))
##### Secluse Hub
- Windows 11 x64, or
- Linux on x64 or ARM64: with systemd (Ubuntu, Debian, Raspberry Pi OS, Fedora and most others),
  or in Docker (see [Hub on Linux](Hub_on_Linux.md))

*Secluse Hub is not designed to run on any version of Android.*

## Downloading

Download Secluse from its [latest release](https://github.com/Mike134/secluse/releases/latest),
under **Assets**: `Secluse-Setup-<version>.exe` for Windows, `Secluse-<version>.apk` for Android,
`Secluse-<version>-x86_64.AppImage` or `Secluse-<version>-x86_64.flatpak` for Linux (see
[Installing on Linux](#installing-on-linux)). All are free. The Windows setup also installs
Secluse Hub.

## Installing on Windows

Run `Secluse-Setup-<version>.exe`. It installs for your Windows account only, into
`%LOCALAPPDATA%\Programs\Secluse`, so it needs no administrator rights.

- **What to install.** Choose *Secluse and Secluse Hub*, *Secluse only*, *Secluse Hub only*,
  or *Custom*. You only need the Hub on **one** PC: the one that is on your home network the
  most. Every other device just runs Secluse. See [Hub and Sync](Hub_and_Sync.md).
- **Options.**
  - *Create a desktop shortcut for Secluse* (off by default).
  - *Start Secluse Hub when you sign in to Windows* (Hub only).
  - *Allow Secluse Hub through Windows Firewall on private networks* (Hub only). This asks
    for administrator permission for that one change. Your other devices can't reach the
    Hub without it.

  You can change the last two later on the Hub's **Windows setup** card.
- **Start menu.** Secluse and Secluse Hub each get a Start menu entry. Pin those entries
  rather than the `.exe` files: a pinned `.exe` shows its file name instead of the app's name.
- **Installing without the wizard** (for scripts): `Secluse-Setup-<version>.exe /VERYSILENT`
  installs **Secluse only** on a PC that doesn't have it, and on a PC that does, updates what's
  installed (with the Hub, if it's there). Add `/TYPE=full` to include the Hub on a new PC: it
  asks for administrator permission for the firewall rule.
- **Windows SmartScreen.** Early versions aren't code-signed, so Windows may warn that the
  publisher is unknown. Choose **More info → Run anyway** if you downloaded Secluse from its
  release page.

## Installing on Linux

There are two ways; choose the AppImage if you're not sure. Secluse isn't in Flathub or your
Software Manager's list: both files come from the release page.

- **The AppImage:** a single file that runs as it is. Download
  `Secluse-<version>-x86_64.AppImage`, put it where you keep programs (a folder such as
  `~/Applications`), then allow it to run: right-click it → **Properties → Permissions →
  Allow executing file as program**. Open it to start Secluse. The first time, Secluse offers
  to add itself to your app menu (also in **Settings → General → Show Secluse in the app
  menu**). Its data is in `~/.local/share/Secluse`.
- **The Flatpak:** Secluse in Flatpak's sandbox, for those who prefer it. Download
  `Secluse-<version>-x86_64.flatpak`, then install it from a terminal, in the folder you
  downloaded it to: `flatpak install --user Secluse-<version>-x86_64.flatpak`. (Double-clicking
  the file usually doesn't install it: software managers such as Linux Mint's open Flatpak
  links, not files.) Ubuntu doesn't include Flatpak: install it once first with
  `sudo apt install flatpak`. The first time, it also downloads the GNOME runtime it runs on,
  from Flathub. Secluse is then in your app menu. Its data is in
  `~/.var/app/app.secluse.Secluse/data/Secluse`.

Use one or the other on a computer, not both: each keeps its own data.

**On Ubuntu, and others with the GNOME desktop,** an app pinned to the Dock isn't repeated in
**Show Apps**. If Secluse seems to be missing there, look in the Dock, or type its name in the
search box.

**Your keyring.** Secluse keeps a few secrets in your desktop's keyring (GNOME Keyring or
KWallet), unlocked when you sign in: your backup password, and with encryption the copies of
its key for **Unlock with fingerprint** and **Let the keyring hold the key for background
tasks**. If your computer signs you in automatically, without your password, the keyring stays
locked. The AppImage then asks for your password to unlock it; the Flatpak can't, so Secluse
can't remember your backup password or use those options. To avoid that, sign in with your
password.

**On a tablet or touchscreen,** the desktop's on-screen keyboard opens over the bottom of the
window. When you tap a text box with a finger, Secluse leaves that part free and moves what
you're typing above it. Secluse works best maximized there: double-tap its title bar. If your
touchscreen computer has a real keyboard, turn this off in **Settings → General → Make room for
the on-screen keyboard**.

**While Secluse is closed,** reminders and scheduled scripts need **Settings → Automation →
Background processes → Run scheduled events while Secluse is closed** (see
[Scripts and Events](Scripts_and_Events.md#running-in-the-background)). The Flatpak asks your
desktop for permission to run in the background.

## Installing on Android

Install `Secluse-<version>.apk`. Android asks you to allow installing apps from the browser
or file manager you opened it with.

**Google Play Protect** asks to scan the app first, because it doesn't come from the Play
Store, and won't install it until it has. Let it scan; if you downloaded Secluse from its
release page, it's safe to install when the scan finishes.

**Android only?** Secluse works fully on a single phone or tablet. But two or more Android
devices can't share data with each other on their own: syncing always goes through
**Secluse Hub**, which runs on a Windows PC or a Linux computer.

## Updating

**Settings → General → About and updates** shows the version you have. **Check for updates**
compares it with the newest published release. Secluse Hub has the same card.

- The check runs **only when you press the button.** Secluse never checks, downloads or
  installs anything by itself.
- It makes one request to GitHub, where releases are published, and sends nothing about you,
  your device or your data.
- If a newer version exists, you see what's new, with **Download** (opens the file in your
  browser) and **Release page**.
- **Windows:** run the downloaded setup file. It closes Secluse and the Hub if they're
  running, updates them, and leaves your data alone.
- **Android:** open the downloaded app file. It installs over the old version and keeps your
  data.
- **Linux, the Flatpak:** close Secluse, then install the downloaded file as you did the first
  time: `flatpak install --user Secluse-<version>-x86_64.flatpak`. It installs over the old
  version and keeps your data. Reminders while Secluse is closed run on the old version until
  you next sign in.
- **Linux, the AppImage:** allow the downloaded file to run as a program (its Properties →
  Permissions), open it, then delete the old file. Your data stays where it was. If Secluse is
  in your app menu (**Settings → General → Show Secluse in the app menu**, also offered the
  first time you open the AppImage), the menu starts the new file from then on.
- **After a change to how devices sync,** a device and the Hub may both need the new version
  before they sync again. Secluse says which one to update. See
  [Health and Troubleshooting](Health_and_Troubleshooting.md#versions-and-updates).

## Uninstalling

**Windows:** Settings → Apps → Installed apps → Secluse → Uninstall. Your data is **kept**,
in `%LOCALAPPDATA%\Secluse` (and `%LOCALAPPDATA%\Secluse Hub` on the Hub PC); delete those
folders yourself if you don't need the data. Uninstalling also removes Secluse's background
task, its remembered window size and the Hub's start-with-Windows setting, but **not** the
firewall rule.

**Android:** uninstalling the app deletes its data, so make a backup first.

**Linux:** first turn off **Run scheduled events while Secluse is closed** and **Show Secluse
in the app menu** (AppImage), so nothing is left starting Secluse. Then remove the Flatpak in
your Software Manager, or delete the AppImage file. Your data is **kept**, in
`~/.var/app/app.secluse.Secluse/data/Secluse` (Flatpak) or `~/.local/share/Secluse` (AppImage);
delete that folder yourself if you don't need the data.

## The first screen

A new install opens to the **welcome card** (so does any device with no tables yet):

- **Start from a template pack:** ready-made tables with their fields, forms and views set up.
  - **Start from a template…** lists the templates that come with Secluse, from simple ones
    such as Contacts and Books to six bigger packs such as Agenda and Projects, and any you've
    saved; pick one and name the table.
  - **Browse template packs** opens the list of reviewed packs on GitHub, where Secluse is
    published, to download.
  - **Import a pack…** adds a pack file someone gave you, after showing you everything in it.
  See [Templates](Templates.md) and [Template packs](Templates.md#template-packs).
- **Build your own table:** start from scratch, choosing every field yourself.
- **Explore with sample data:** adds three sample tables in a sidebar group called
  **Demo Group**, so you can try things before building your own:
  - *Demo All Fields* has one field of every kind, with three sample records. Its
    **Say hello** button runs a small script.
  - *Demo Child* holds the children of *Demo All Fields* records: each belongs to one parent
    through its *Parent* field, and *Parent name* shows that parent's name. *Children total*
    in *Demo All Fields* adds up its children's amounts.
  - *Demo Lookup* is the list behind the *Category* dropdown.

  They're ordinary tables: change them freely, and delete them when you're done
  (**Settings → Tables and fields → Manage tables**). Deleted tables move to the **Deleted**
  section at the bottom of that screen, where you can restore them or delete them
  permanently. Deleting the tables leaves the button's script behind: delete it too, under
  **Scripts** in the sidebar, named *Demo: say hello*.
- **Connect to a hub…:** join devices you already keep in sync.
- **Restore from a backup file…:** bring back data you backed up earlier.

**On Windows and Linux, Secluse remembers its window:** it opens at the size and position it had
when you last closed it, maximized if it was. If that screen is no longer connected, it opens at
the standard size instead. On Linux desktops that use Wayland, the desktop chooses where it
opens; the size is still kept. Each table also remembers its own window size (see
[A table's own window size](Tables_and_Records.md#a-tables-own-window-size)).

## Your first table

**The easiest way to learn is to build one:** [Build your first tables](Build_Your_First_Tables.md)
takes you through a small club's membership tracker, button by button. In short:

1. **Plan it.** Think about which other tables your new one belongs to (for example, a
   *Tasks* table whose tasks each belong to a project in a *Projects* table), and create those
   first (see [Relating tables](Tables_and_Records.md#relating-tables-parents-and-children)).
2. **Create it:** **Settings → Tables and fields → New table**. Give it a name, add fields,
   and choose a field type for each: text, date, number, dropdown, a parent record and so
   on (see [Field Types](Field_Types.md)). Or choose **Start from a template** for a
   ready-made table such as Contacts, Books or Expenses (see [Templates](Templates.md)), or
   **Browse template packs** for packs other people have shared. To add a pack file you have,
   choose **Import template pack**, next to **New table**.
   Fields can be added, renamed and reordered later.
3. **Add records.** Pick the table in the sidebar (Windows and Linux) or the drawer (Android), then
   **Add Record** <img src="../images/new_record.png" alt="" width="22" align="absmiddle"> in the title bar. Records can be edited in the form or directly in the grid. Then try
   the other views, such as List, Kanban and Calendar (see [Views](Views.md)).

## Adding more devices (optional)

Devices sync through a hub, on a Windows PC or a Linux computer. [Choosing your
setup](Choosing_Your_Setup.md) takes you through setting one up and pairing your devices:
the device with your data first, so its data becomes the hub's, then the others, which take a
copy. Details are in [Hub and Sync](Hub_and_Sync.md#pairing-a-device).

## Protecting your data

- **When you are using a hub,** backups happen on the Hub: its daily backups hold every device's changes.
  Keep them on another disk or in a synced folder (OneDrive, for example: that's your choice;
  Secluse itself never uploads anything). Your devices' own backup buttons are
  switched off.
- **With no hub,** in the app turn on **Settings → Backup and restore → Automatic backups**. Backups are
  then the only copy of your data other than the device itself.

See [Backup and Restore](Backup_and_Restore.md).

**If something seems wrong,** open **Settings → General → Health** (see
[Health and Troubleshooting](Health_and_Troubleshooting.md)).
