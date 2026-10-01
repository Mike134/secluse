# Known Limitations
Last Reviewed: 2026-09-28

Things Secluse doesn't do, or does differently, so you know before you look for them.

## Privacy and security

- **No password, and stored data isn't encrypted.** Secluse has no password of its own, and
  your data and backups aren't encrypted, so they're only as safe as the device they're on.
  Don't use Secluse for passwords, bank or card numbers, or government ID numbers. See the
  [Security Policy](Security_Policy.md).

## Devices and sync

- **Syncing needs the Hub PC on and reachable.** Devices exchange changes only through the hub,
  never directly with each other.
- **One hub per group of devices, on a Windows PC.** Android can't run the hub.
- **No Apple devices.** Secluse runs on Windows 11 and Android 10 or later.
- **Grid arrangements are per device:** column width, order, sort, filter, frozen and hidden
  columns. Views and Filter Sets are shared.
- **A Filter Set saves only filter conditions,** not sort order or column layout.

## Fields

- **Column footers** (sum, average and so on) aren't offered on Rating columns.
- **The barcode Scan button** is on the Android form only.
- **Capture current location** fills the street address (*Map Location*) on Android only. On
  Windows it fills the four number fields from the Windows location service, less exactly than
  a phone's GPS, and without altitude. Its fields,
  and the optional *Map Location* field, are recognized by their names: renaming one stops the
  button appearing.
- **A CSV import that creates a new table** offers plain field types only. Add fields that link to
  other tables afterward, in **Manage fields**.
- **Suggestions while typing** can be picked with the keyboard in the form; in the grid, click
  them.

## Scripts

- **On Windows, a scheduled script can run up to about a minute late;** Android runs them to the
  second.
- **`new Date()` in a script doesn't give the right local time.** Use `localTime()` instead (see
  [Scripts and Events](Scripts_and_Events.md)).
- **The script editor colors your code but doesn't suggest Secluse's commands;** this guide is
  the reference.
- **Editing a cell in the grid runs its *Field changed* scripts even if the value didn't change;**
  the form only runs them for real changes.
- **Some Android phones don't show the status-bar alarm icon** while a scheduled event is set.
  Scheduled scripts still run.
- **Windows notifications from Secluse can't be listed or dismissed** by the app itself.
