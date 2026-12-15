# Health and Troubleshooting
Updated: 2026-12-13

## The Health screen

**Settings → General → Health** shows how this device is doing, in plain words, with a fix
beside anything that's wrong:

- **Sync:** working on its own, connected to the hub, or not reachable right now (with when it
  last connected). **Check the hub** asks the hub directly. If the hub no longer accepts this
  device, **Pair again…**.
- **Tables and fields:** *Up to date*, or a change that couldn't be applied here, with the
  error. **Retry** runs it again; **Repair from the hub…** replaces this device's data with the
  hub's. Nothing retries by itself, so a problem stays visible until it's dealt with. It also
  warns when two tables have the same name (possible when two devices create it while apart):
  rename one in **Manage tables**.
- **Database:** a check that the data file is undamaged. If it finds damage: **Repair from the
  hub…** (with a hub) or **Restore from a backup file…** (on its own).
- **Backups:** whether they're set up, the last backup and any failure. On a device paired with
  a hub, it says backups happen on the Hub.
- **Storage:** the size of the database, the search index and the pictures, and where the data
  folder is.

Secluse also checks the database, and looks for a stuck change to tables or fields, every time
it opens. When all is well it says nothing; otherwise a message appears with **Details**, which
opens Health.

## Getting help

When something fails (a save, a backup, a script), Secluse shows the error in a message that
stays until you close it. Select its text, or click **Copy** to put the whole error on the
clipboard, so you can include it when asking for help.

**Save a diagnostics file…** (at the bottom of Health) writes a plain-text file you can read
before sharing it. It holds the Health findings, the app version, how many tables and records
there are, and recent log lines, but no records. Your Windows user name is removed from paths.
It does list your table and device names, and your hub's home-network address. Secluse never
sends anything anywhere by itself.

For where to ask, see [Support](Support.md).

## Versions and updates

Health shows this app's version, its data format and its sync version. Devices and the hub
check each other's versions when they connect:

- **If they're too far apart,** sync stops and Secluse says which to update: **Update Secluse
  on this device** or **Update the Secluse Hub**. Everything keeps working meanwhile, and sync
  resumes by itself once they match. Pairing checks too, and refuses a hub it couldn't sync
  with.
- **If this device's data was last used by a newer version** (for example after restoring a
  backup made on an updated PC), this version won't open it, so it can't damage it. It asks you
  to install the newer version, and offers **Undo last restore** if a restore caused it. Such a
  backup is refused up front when you choose it for a restore.
- **An older backup or database** is upgraded automatically when it's opened.

## Repairs Secluse makes by itself

If another device sends records for a table or field this device doesn't have yet, Secluse
first fetches that change from the hub, then accepts the records. Anything that still can't be
placed is set aside and arrives again at the next reconnect. The hub does the same for records
arriving from devices.

## Common questions

- **A device isn't syncing.** Open Health on that device: **Sync** says whether it can reach
  the hub. Check the Hub PC is on and the Hub is running, that the device is on your home
  network (not off Wi-Fi or on a VPN), and, on the Hub, the **Windows setup** card's firewall
  line.
- **Sync stopped after a new router.** Devices find the hub by the address they were paired
  with (for example `192.168.1.50:1340`), so check two things on the Hub PC:
  - **Its network may now be Public.** Windows often treats a new router as a new network.
    The Hub's **Windows setup** card then says the network is Public: set it to *Private* in
    Windows Settings, and sync resumes by itself.
  - **Its address may have changed.** From Secluse 2.2 each device finds its hub again by
    itself, within a few minutes (see
    [Finding the hub on the network](Hub_and_Sync.md#finding-the-hub-on-the-network)). If one
    doesn't, compare the address in the Hub's **Pair a device** window with the one in
    **Settings → Hub and sync** on a device. If they differ, the
    simplest fix is to give the Hub PC its old address again in the router's settings (often
    called a *DHCP reservation*): every device then syncs as before, changes made while apart
    included. Otherwise, on each device choose **Leave this hub** and
    [pair it again](Hub_and_Sync.md#pairing-a-device). Pairing replaces the device's data
    with the hub's copy, so anything changed on that device since sync stopped is set aside
    in the safety copy rather than synced.
- **"Restore required".** The hub was rolled back to a backup, or this device was restored on
  its own. See [Backup and Restore](Backup_and_Restore.md#restoring).
- **A picture doesn't show on another device.** It's downloaded from the hub the first time
  it's shown; open it again while connected. See [Hub and Sync](Hub_and_Sync.md#images).
- **A Regex filter shows nothing.** The pattern may be mistyped. See
  [Using Regex in filters](Filters.md#using-regex-in-filters).
- **Scheduled scripts don't run in the background.** See
  [Scripts and Events](Scripts_and_Events.md#running-in-the-background).
