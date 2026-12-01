# Getting Started with Secluse
Last Reviewed: 2026-11-30

## System Requirements

##### Secluse App
- Windows 11 x64
- Android 10 or later
##### Secluse Hub
- Windows 11 x64

*Secluse Hub is not designed to run on any version of Android.*

## Downloading

Download Secluse from its [latest release](https://github.com/Mike134/secluse/releases/latest),
under **Assets**: `Secluse-Setup-<version>.exe` for Windows, `Secluse-<version>.apk` for Android.
Both are free. The Windows setup also installs Secluse Hub.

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

## Installing on Android

Install `Secluse-<version>.apk`. Android asks you to allow installing apps from the browser
or file manager you opened it with.

**Google Play Protect** asks to scan the app first, because it doesn't come from the Play
Store, and won't install it until it has. Let it scan; if you downloaded Secluse from its
release page, it's safe to install when the scan finishes.

**Android only?** Secluse works fully on a single phone or tablet. But two or more Android
devices can't share data with each other on their own: syncing always goes through
**Secluse Hub**, and the Hub runs only on a Windows PC.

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

**On Windows, Secluse remembers its window:** it opens at the size and position it had when
you last closed it, maximized if it was. If that screen is no longer connected, it opens at the
standard size instead. Each table also remembers its own window size (see
[A table's own window size](Tables_and_Records.md#a-tables-own-window-size)).

## Your first table

1. **Plan it.** Think about which other tables your new one belongs to (for example, a
   *Tasks* table whose tasks each belong to a project in a *Projects* table), and create those
   first (see [Relating tables](Tables_and_Records.md#relating-tables-parents-and-children)).
2. **Create it:** **Settings → Tables and fields → New table**. Give it a name, add fields,
   and choose a field type for each: text, date, number, dropdown, a parent record and so
   on (see [Field Types](Field_Types.md)). Or choose **Start from a template** for a
   ready-made table such as Contacts, Books or Expenses (see [Templates](Templates.md)), or
   **Browse template packs** for packs other people have shared.
   Fields can be added, renamed and reordered later.
3. **Add records.** Pick the table in the sidebar (Windows) or the drawer (Android), then
   **Add Record** (`+`). Records can be edited in the form or directly in the grid. Then try
   the other views, such as List, Kanban and Calendar (see [Views](Views.md)).

## Adding more devices (optional)

1. On one Windows PC that is usually on, install **Secluse Hub**. On the installer's options
   page, tick **Start Secluse Hub when you sign in to Windows** and **Allow Secluse Hub through
   Windows Firewall on private networks**.
2. In the Hub window, choose **Pair a device**. It shows a code, an address and a QR code.
3. On your first device: **Settings → Hub and sync → Pair with a hub…**, and enter them (or
   scan the QR code on Android). Its data becomes the hub's starting data.
4. On each other device, do the same, and choose **Use the hub's data** to get a copy of
   everything.

Details are in [Hub and Sync](Hub_and_Sync.md#pairing-a-device).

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
