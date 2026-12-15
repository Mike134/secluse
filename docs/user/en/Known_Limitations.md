# Known Limitations
Updated: 2026-12-15

Things Secluse doesn't do, or does differently, so you know before you look for them.

## Privacy and security

- **Turn encryption on before you store sensitive information.** Encryption is off unless you
  turn it on (Settings → [Security](Security.md), with a passphrase of your own). Until you do,
  your data is only as safe as the device it's on, so keep passwords, bank or card numbers and
  government ID numbers out of Secluse. With encryption on, they're protected like everything
  else in it. See the [Security Policy](Security_Policy.md).
- **Every paired device sees all the data.** There are no separate users or per-person
  tables: anyone with a device paired to your hub can see and change everything.

## Devices and sync

- **Syncing needs the Hub PC on and reachable.** Devices exchange changes only through the hub,
  never directly with each other.
- **Sync happens on your home network.** Away from home, a device's changes wait, and go
  through when it's back on your home network (or on a VPN that reaches it). See
  [Hub and Sync](Hub_and_Sync.md).
- **One hub per group of devices,** on a Windows PC or a Linux computer. Android can't run the
  hub.
- **Windows 11, Linux (x64) and Android 10 or later only.** There's no version for Windows 10,
  Apple devices or a web browser, and the Linux app is for 64-bit Intel and AMD computers
  only (the Linux hub also runs on ARM).
- **On Linux,** **Capture current location** is greyed out, and on desktops that use Wayland
  the desktop, not Secluse, chooses where the window opens.

## Fields

- **Column footers** (sum, average and so on) aren't offered on Rating columns.
- **The barcode Scan button** is on the Android form only.
- **Capture current location** fills the street address (*Map Location*) on Android only. On
  Windows it fills the four number fields from the Windows location service, less exactly than
  a phone's GPS, and without altitude.

## Views

- **A Filter Set saves only filter conditions,** not sort order or column layout.

## Scripts

- **On Windows and Linux, a scheduled script can run up to about a minute late;** Android runs them to the
  second.
- **The script editor colors your code but doesn't suggest Secluse's commands;** this guide is
  the reference.
- **Editing a cell in the grid runs its *Field changed* scripts even if the value didn't change;**
  the form only runs them for real changes.
- **Windows notifications from Secluse can't be listed or dismissed** by the app itself.
