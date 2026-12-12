# Secluse Advanced Topics
Updated: 2026-12-09

Questions about less common ways of using Secluse, for people who like to set things up
their own way. For everyday use, start with the [User Guide](Secluse_User_Guide.md).
## Can I keep an off-device copy of my backups without giving up privacy?

Yes: back up into an **encrypted folder** that syncs to your cloud drive, such as a
[Cryptomator](https://cryptomator.org) vault stored in OneDrive, Dropbox or similar.

Secluse doesn't need to know. An unlocked vault looks to Windows like an ordinary drive or
folder: Secluse writes its backups there as usual, the vault encrypts them, and only the
encrypted copy reaches the cloud. Restoring works the same way: unlock the vault, then
**Settings → Backup and restore → Restore from a backup file…** and pick the file.

Things to know:
- **The vault must be unlocked when Secluse backs up.** If it's locked, that backup fails,
  and Secluse says so on the backup card and in Health; the next one after unlocking goes
  through. Cryptomator can unlock a vault automatically when Windows starts, which makes
  daily backups reliable.
- **The same applies to the Hub's backups** if you point them at the vault. The Hub starts
  with Windows, possibly before the vault is unlocked.
- **Not on Android.** Secluse on Android saves backups only into Documents or Download.
  Let a Windows PC or the Hub keep the off-device copy.
- **Test it once:** make a backup into the vault and check that it restores.

---
## What happens if two PCs on the same network have a Hub?

You get two separate, independent groups of devices. That might be what you want in a household where different people keep separate data.

- **Each hub is self-contained,** with its own data, pairing codes and Restore ID. The two
  hubs never talk to each other.
- **Each device belongs to exactly one hub,** the one it was paired with, and syncs only
  with that one. **Settings → Hub and sync** shows which.
- **Data from two hubs never mixes.** A hub refuses to sync with a device that belongs to
  another hub. Moving a device to a different hub means it takes that hub's data (Secluse
  offers **Back up this device first**); its old data stays in that backup.
- A device can only have **one hub** on it. 
---
## Can I open or edit Secluse's database with another tool?

**Safe:** 
Make a copy of a backup file and open the copy with a SQLite tool, to look at your data or build reports. Nothing you do to it affects Secluse.

Backups are encrypted with your [backup password](Backup_and_Restore.md#the-backup-password). They're in SQLCipher 4 format, so the tool must support SQLCipher. **DB Browser for SQLite** installs two programs: open **DB Browser for SQLCipher** (the plain *DB Browser for SQLite* can't read encrypted files). Choose *Open Database* and pick the copy. In the box that appears, type the backup password, leave the key type as **Passphrase**, and choose **SQLCipher 4 defaults**. Other tools need SQLCipher support added, for example a SQLCipher driver in DBeaver. Backups made with [encryption](Security.md) on open the same way, with the key from Settings → Security → **Show backup key…** as the password. Backups made before Secluse 2.0 aren't encrypted, and open in any SQLite tool.

Once a file has been opened in another tool, don't use it with Secluse again. Tools such as DBeaver, Letos and others can make small changes to a database just by opening it, whether or not you save anything. 

**Keep the original backup untouched for restoring, and treat the copy of the backup as yours for anything else.**

**Not safe:**
- editing the live database;
- copying the database file from one device to another (that's what pairing and restore are for);
- deleting the extra `-wal` or `-shm` files next to it;
- editing a backup and restoring it.

**Why, briefly:** every row carries hidden version stamps that sync depends on. An edit from outside doesn't carry them, so the change never syncs, or gets silently overwritten.

## Can I run Secluse from a USB stick or another drive?

Not as a portable app. You can install Secluse on another drive, but your data always stays
on the PC you use it on, in `%LOCALAPPDATA%\Secluse` (and the Hub's in
`%LOCALAPPDATA%\Secluse Hub`), never on the drive with the program. Plugging the drive into
another PC gives you an empty Secluse there, and the Start-menu entry and the Hub's
start-with-Windows setting stop working while the drive is unplugged or has a different letter.

To use your data on several PCs, install Secluse on each and pair them with your Hub (see
[Hub and Sync](Hub_and_Sync.md)). A removable drive is a good place for **backups**, though:
see [Backup and Restore](Backup_and_Restore.md).