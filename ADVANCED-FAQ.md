# Secluse advanced topics FAQ

Questions about less common ways of using Secluse, for people who like to set things up
their own way. For everyday use, start with the [User Guide](Secluse%20User%20Guide.md).

---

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

## What happens if the Hub runs on two PCs on the same network?

You get two separate, independent groups of devices. That can be what you want, for
example in a household where different people keep separate data.

- **Each hub is self-contained,** with its own data, pairing codes and Restore ID. The two
  hubs never talk to each other.
- **Each device belongs to exactly one hub,** the one it was paired with, and syncs only
  with that one. **Settings → Hub and sync** shows which.
- **Data from two hubs never mixes.** A hub refuses to sync with a device that belongs to
  another hub. Moving a device to a different hub means it takes that hub's data (Secluse
  offers **Back up this device first**); its old data stays in that backup.
