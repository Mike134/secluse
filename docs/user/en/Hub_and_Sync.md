# Hub and Sync
Last Reviewed: 2026-09-28

To keep several devices in step, one Windows PC runs **Secluse Hub**. Every device, including
Secluse on the Hub PC itself, connects to it over your home network, and changes travel
between devices through it, encrypted. A single device doesn't need a hub.

## The hub

- The hub keeps its own complete copy of your data, so devices don't need to be on at the
  same time: each one catches up with the hub whenever it can reach it.
- **If the hub can't be reached** (the PC is off, or a device is away from home), nothing
  breaks: each device keeps working and keeps its changes, and everything catches up by itself
  once the hub is reachable again.
- **Put the Hub on the PC that's on your home network the most.**
- **If the hub server stops unexpectedly,** the Hub app restarts it. After 5 failed restarts in
  a row it stops trying and shows a message (see [Alerts](#the-secluse-hub-app)).
- **Only one hub per group of devices,** on a Windows PC. Android can't run the hub.

## Pairing a device

A device only syncs with a hub it has been **paired** with; the hub refuses everything else.

1. On the Hub PC, open Secluse Hub and choose **Pair a device**. It shows a **6-digit code**,
   the hub's **address** (for example `192.168.1.50:1340`) and a **QR code**. The code works
   once and expires after 5 minutes (**New code** makes another).
2. On the device: **Settings → Hub and sync → Pair with a hub…** (or **Connect to a hub…** on
   a new install's first screen). On Android you can **Scan the QR code**; otherwise type the
   address and the code, then **Pair**.
3. When it says **Paired with the hub**, close and reopen Secluse. The Hub lists the device
   under **Paired devices**.

**What happens to the device's data:**
- **The first device fills the hub.** If the hub is empty, the device's tables become the
  hub's data.
- **Every later device takes the hub's data.** If the hub already has data, Secluse asks:
  **Use the hub's data…** replaces what's on this device with a copy of the hub's (a safety
  copy of this device's data is saved first); **Don't join** leaves the device as it was, on
  its own. Two separate sets of data are never mixed. The change happens the next time
  Secluse opens. Pictures come from the hub as they're needed, and **Undo last restore** puts
  the device's previous data back.

**Good to know:**
- A mistyped code is caught before anything is sent. After 5 wrong tries the hub drops that
  code; start again with **Pair a device**.
- **Settings → Hub and sync** shows which hub a device uses. **Leave this hub** makes the
  device work on its own again (nothing on it is deleted); **Pair again…** re-pairs it, for
  example after the Hub was reinstalled.
- **Remove**, next to a device in the Hub's **Paired devices** list, stops that device syncing
  at once, until it's paired again.

**If a device's data looks wrong:** **Settings → Backup and restore → Take the hub's data…**
replaces it with the hub's. Anything on it that hadn't reached the hub yet is kept in the
safety copy saved first. The same choice appears on the **Restore required** screen (see
[Backup and Restore](Backup_and_Restore.md)).

## The Secluse Hub app

Installed by the Secluse installer (the *Secluse Hub* part). With **Start the Hub when I sign
in to Windows** on, it starts at sign-in and waits in the system tray.

- **Tray icon:** click it to open the window; right-click for **Open**, **Restart hub server**
  and **Quit Hub**. Closing the window only hides it. **Quit Hub** closes the app but leaves
  the hub server running; opening the Hub again reconnects to it. Opening the Hub a second
  time just brings its window forward.
- **Status:** whether the hub is running, its port, how long it's been up, the size of its
  data and its **Restore ID**, with **Start**, **Stop** and **Restart**. **Change port** moves
  it from the default 1340; Windows Firewall must allow the new port, and paired devices need
  **Pair again** afterwards.
- **Paired devices:** every device allowed to sync, when it was paired and last connected,
  with **Remove**, and **Pair a device**.
- **Connected devices:** who is connected right now, by name.
- **Log:** the hub's own log.
- **Hub backups** and **Restore:** see [Backup and Restore](Backup_and_Restore.md).
- **Windows setup:** **Start the Hub when I sign in to Windows**, and whether Windows Firewall
  lets your other devices reach the hub. If not, **Allow through Windows Firewall** fixes it
  after one Windows permission prompt (private networks only). If this PC's network is set to
  **Public**, the card says so: Windows blocks other devices on a public network, so set your
  home network to *Private* in Windows Settings.
- **Alerts:** a Windows notification when the Hub can't keep its server running, or when a
  device's background checks keep failing (at most once every 4 hours per problem). The card
  lists current problems, turns the notifications on or off, and **Send test notification**
  shows what one looks like. With **Start the Hub when I sign in to Windows** on, the Hub is
  back at the next sign-in if its app was closed.
- **About and updates**, **User Guide** and **Open-source licences**, as in the app.

## How sync behaves

- **Changes merge field by field.** Two devices changing *different* fields of the same record,
  even while offline, merge cleanly.
- **The same field changed on two offline devices:** the later change wins, without asking.
- **A device catches up as soon as it can reach the hub:** Wi-Fi back, Secluse reopened, a VPN
  turned off.
- **New or changed tables and fields** reach every device too, in order. A device that was
  off may show a new table a moment after it reconnects.
- **Permanently delete** (in Manage tables and Manage fields) waits until this device has
  connected to the hub since the item was deleted, so no device can bring it back.

### Images

Pictures travel differently from other fields:
- The fact that a record has a picture syncs straight away, like any field.
- The picture itself is kept on the hub, and each device downloads it the first time it shows
  it.
- If the hub can't be reached when you add a picture, it stays on that device only until you
  open that record's picture again while connected.

### VPNs

A VPN can only pause sync; it never puts data at risk.
- **A device on a VPN** usually can't reach the hub, because the hub's address is on your home
  network. Its changes wait and go through when the VPN is off.
- **The Hub PC on a VPN:** some VPNs block home-network traffic ("kill switch" or "block LAN"
  settings). While that's on, no device can reach the hub. Check that setting if you use a VPN
  on the Hub PC.

## What syncs and what stays on one device

**Shared:** change it on one device, and every device gets it.

| What | Notes |
|---|---|
| Your records | Merged field by field |
| Tables and fields | Including field types, defaults, required flags and hidden fields |
| Table names, descriptions, icons, calendar settings, *Sort by* | Manage tables |
| Sidebar groups | Which tables are in which group, and the order |
| Theme, font family, font color, background color | Settings; the font *size* is per device |
| Row stripe colors, on or off | Settings |
| List, Kanban and Calendar views | Including a List or Kanban view's filter, and the Calendar's *Lists* |
| Filter Sets | |
| Scripts, event bindings, scheduled events | Including which devices a schedule runs on |
| Templates you saved | The built-in ones come with the app |
| Retired devices, each device's last full sync, purges | Data maintenance |

**Per device:** each device keeps its own.

| What | Where |
|---|---|
| Grid columns (width, order, hidden, frozen, wrap), sort, filter, grouping, footers | The column menus |
| Font size, row heights, sidebar dividers, Calendar text size and wrapping | Settings → Appearance |
| Which sidebar groups are collapsed; the table open when you closed Secluse | Automatic |
| The Filter the Calendar applies to each table | Calendar → Lists |
| Backup settings (standalone devices) | Settings → Backup and restore |
| Whether scheduled events run on this device in the background | Settings → Automation |
| Notification, camera, location and file permissions | Windows or Android |

**Not synced at all:** the search index, the hub pairing, cached pictures, backup files and
restore safety copies, and the Hub's own settings.

**Rule of thumb:** anything about *your data and how it's organised* is shared; anything about
*how this screen looks or what this device does* is per device.

## Data maintenance

**Settings → Maintenance → Data maintenance** shows how much old information could be cleaned
out safely, and does it when you ask. Nothing is deleted until you press **Purge now**.

- **Schema history:** the newest change to tables and fields that every device already has.
- **Deleted records:** the point before which deleted records could be removed without any
  restore or returning device bringing them back. It's held back by the device that synced
  fully longest ago, and by the oldest backup you could still restore.
- Either card says **Not ready**, and why, when a device has never synced fully, a device is
  stuck on a change, no backup exists, or the hub can't be reached.
- **Hub backups:** the last hub backup and the oldest one kept.
- **Devices:** every device that has used the data, with its last full sync, last backup and
  progress. **Retire** a device you no longer use, so it stops holding things back (on every
  device); **Bring back** undoes it, and should be done before that device connects again. The
  hub can't be retired.
- **Purge now** permanently removes what the cards say is safe to remove. It asks first and
  can't be undone: only a backup made beforehand can bring anything back. Every device and the
  hub apply it themselves the next time they're open and connected, then compact their data
  file to free the space. **Recent purges** shows what each device reported. A deleted table or
  field that can still be restored is never purged.

Each device records its "last full sync" when it connects to the hub (at most every 10
minutes).
