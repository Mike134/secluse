# Security
Updated: 2026-12-16

Settings → **Security** holds encryption and the backup password.

## Encryption

**Encryption is off to begin with.** Your data is then stored as ordinary files, protected by
your Windows, Linux or Android account: anyone who can sign in as you, or who takes the disk out, can
read it. Turn encryption on to protect it with a passphrase of its own.

**With encryption on,** everything Secluse keeps on the device is encrypted: your records,
search, pictures, table icons, custom fonts and backups. Secluse asks for your passphrase each
time it opens.

### Turning it on

**Turn on encryption…** takes you through four steps:

1. **What it means.** Read it: if you lose both your passphrase and your recovery key, nobody
   can get your data back, not even from a backup.
2. **Choose a passphrase,** typed twice: at least 12 characters. A few words together are easy
   to remember, and a bar shows how strong it looks.
3. **Your recovery key,** shown once: 52 letters and digits in groups of four, like
   `K7QF-2M9D-…`. **Copy** it or **Save as text file…**, and keep it somewhere safe, away from
   the device: a password manager, or printed and put away. To go on, tick *I've saved my
   recovery key* and type its last group of four.
4. **Your existing backups.** If the backup folder already has backups, Secluse offers to
   encrypt them with your new key (ticked).

Secluse then encrypts your data, which takes a few seconds to a minute. Keep it open until it
says *Encryption is on*.

### With a hub

**Encryption covers all your devices and the hub together.** Turning it on, on any paired
device, encrypts the hub first, then that device. The hub must be running. The first page then
says so.

- **Every device uses the same passphrase and recovery key.** Each other device notices the
  next time it connects: it asks for the passphrase (or the recovery key, then a new
  passphrase), encrypts itself, and syncs again. **Not now** leaves it unsynced until you do:
  Settings → **Hub connection** and Health show why, with an **Encrypt this device…** button.
- **The hub never stores the key.** When the hub's computer restarts (or the hub does), the
  hub is locked: it holds your data encrypted and syncs nothing. The first device you unlock
  unlocks it too. Secluse Hub shows *Locked: waiting for a device* until then, and so does
  **Hub settings…** on a device (a [Linux hub](Hub_on_Linux.md) has only that).
- **An Android phone keeps syncing while it's locked,** with **Stay connected to the Hub** on.
  When you unlock it, the phone registers a key with the hub. That key is kept in the Android key
  store, where other apps can't use it and it can't be copied off the phone. While the phone is
  locked, it proves it holds that key and the hub lends it your data's key for a short sync (see
  [Hub and Sync](Hub_and_Sync.md#staying-connected-with-secluse-closed)). This doesn't work
  while the hub is locked. The hub's **Paired devices** list marks such a phone *syncs while
  locked*, and **Remove** ends it.
- **While the hub is unlocked,** your data's key is in the hub server's memory. A program
  running as your Windows account on the hub PC (on Linux, as the hub's user or root) could
  read it with effort, just as it could on an unlocked device.
- **Changing the passphrase** on one device changes it on all of them. A device that was off
  takes the new one the next time it connects. If it's locked with the old passphrase still on
  it, type the new one: Secluse fetches it from the hub.
- **Turning encryption off** on any device turns it off for the hub and every device. The hub
  must be running. Each other device switches back the next time it's unlocked and says so.
- **A device that was encrypted on its own** with a different passphrase asks for your other
  devices' passphrase and switches to their key.
- **Pairing a new device** with an encrypted hub asks for the passphrase before it takes the
  hub's data. Pairing an encrypted device with a hub that isn't encrypted either encrypts the
  hub (an empty hub, which this device fills) or turns encryption off on this device (when it
  takes the hub's data).

### Unlocking

When Secluse opens, or after it locks, it shows *Secluse is locked*. Type your passphrase and
press **Unlock**.

- **Forgot your passphrase?** Choose **Use recovery key**, type the key (spaces, dashes and
  capitals don't matter), then choose a new passphrase. The recovery key stays the same.
- **There's no limit on tries.** Each try takes about a second, which is what makes guessing
  slow.

### Unlocking with your fingerprint or Windows Hello

Instead of typing the passphrase each time, you can unlock with your fingerprint on Android, or
with Windows Hello on Windows (your face, fingerprint or Hello PIN). It's off unless you turn it
on, for each device, in **Settings → Security → Unlock with fingerprint** (or **Unlock with
Windows Hello**). Turning it on asks for your passphrase, then for your fingerprint or Hello.

- **The lock screen asks by itself** when Secluse opens, and when you come back to it after it
  locked. After **Lock now** it waits: press **Use fingerprint** (or **Use Windows Hello**). The
  passphrase box is always below, and **Use recovery key** too.
- **It works after a restart too,** and nothing leaves the device: the phone's secure hardware or
  the PC's security chip keeps the key that opens Secluse's copy, and only releases it after your
  fingerprint or Hello. The copy isn't synced and isn't in backups.
- **Your passphrase is needed instead** after too many failed tries (Android or Windows pauses
  the fingerprint or Hello for a while), and once after a fingerprint is added to the phone,
  Windows Hello is reset, or your data's key changes (joining a hub encrypted with another key).
  That way someone who adds their own fingerprint can't open Secluse with it. After that
  passphrase unlock, Secluse asks for your fingerprint or Hello to set it up again.
- **Turning encryption off** turns this off too.
- **The Settings switch is greyed** until a fingerprint or Windows Hello is set up in Android's
  or Windows' own settings.
- **On Linux** it's your fingerprint, on a computer with a fingerprint reader and a finger
  added in your desktop's user settings. Secluse shows its own prompt: touch the reader, or
  press **Use passphrase**. Linux can only say whether a finger matched, so your keyring keeps
  the key and gives it to Secluse after a match: this is as safe as your sign-in to the
  computer, not more. Three wrong fingers in a row and Secluse asks for the passphrase.

### Locking

- **Lock now** locks straight away.
- **Lock after** sets how long Secluse waits without use before it locks: 15 minutes unless you
  change it. *Only when Secluse closes* never locks while it's open. On Android, time with
  Secluse in the background counts, so leaving it for that long locks it.
- **Closing Secluse** locks it on Windows and Linux. On Android, closing its window doesn't lock it: only
  the *Lock after* time or **Lock now** does. Secluse keeps the key only in memory, though, so
  after the phone restarts, or if Android stops Secluse completely, it asks for the passphrase,
  or your fingerprint if you've turned that on.

**While Secluse is locked,** nothing can read your data, including Secluse's own background
work. Scheduled scripts and backups wait until you next unlock; then any that are due run once.
Reminders still come (see below).

### Reminders and scheduled scripts

- **Reminders keep coming while Secluse is locked or closed.** While it's unlocked, Secluse
  hands the next 14 days' reminders (up to 100) to Windows or Android, which show them at their
  time. Tapping one shows the lock screen; after you unlock, the record opens (or the Snooze
  dialog, for **Snooze…**). Left locked longer than 14 days, the reminders stop until you next
  unlock, when the latest missed one of each record shows once.
- **Show reminder titles:** off, reminders say *"Secluse reminder"*; on, they show the record,
  as with encryption off. Windows or Android keeps the text of the reminders handed to it
  outside the encryption, which is why it's off unless you turn it on.
- **On Linux,** nothing is handed to the system ahead of time, so there's no **Show reminder
  titles**: they always show the record, and come while Secluse is open and unlocked, or, with Secluse locked or
  closed, only with **Let the keyring hold the key for background tasks** (below).
- **Scheduled scripts run only while Secluse is open and unlocked,** once a minute. Settings →
  Automation → **Background processes** says so.
- **Let Windows hold the key for background tasks** (Windows only, off unless you turn it on,
  after your passphrase). Windows keeps a copy of your data's key that only your Windows account
  can read, so reminders and scheduled scripts run with Secluse closed, as with encryption off.
  The cost: your data is then protected from someone who takes the disk, but not from someone
  signed in to Windows as you. Turning it on also turns on **Run scheduled events while Secluse
  is closed** (Settings → Automation → **Background processes**), which uses the copy. Turning
  encryption off deletes the copy.
- **Let the keyring hold the key for background tasks** (Linux): the same, with your desktop's
  keyring (GNOME Keyring or KWallet) keeping the copy. It's unlocked when you sign in, so your
  data is protected from someone who takes the disk, but not from someone signed in as you.
  If your computer signs you in automatically, the keyring may stay locked, and background
  tasks are skipped until it's unlocked. A keyring with no password of its own opens without
  one, but then it doesn't protect the copy on the disk either.

### Change passphrase…

Type your current passphrase, then the new one twice. It changes at once; the recovery key
stays the same.

### Show backup key…

With encryption on, backups are encrypted with your data's key instead of a backup password.
**Show backup key…** (after your passphrase) shows that key, for opening a backup with another
program: see [Advanced Topics](Advanced_Topics.md). Anyone with this key and a backup can read
your data.

### Turn off encryption…

After your passphrase, Secluse stores your data readable again. Backups made while encryption
was on stay encrypted, and your passphrase or recovery key still opens them. New backups use a
backup password, which Secluse asks you to set.

### What encryption doesn't cover

- **Old copies on the disk.** Turning encryption on deletes the readable files, but on an SSD
  their contents can stay on the disk until it's reused. For full protection, also turn on the
  device's own encryption: BitLocker on Windows; on Linux, disk encryption chosen when the
  system was installed; Android encrypts storage when a screen lock is set.
- **Secluse's logs** stay readable. They hold no record contents, only what happened.
- **While Secluse is unlocked,** anyone using the device can see your data, as before.
- **File names** of pictures show the table and field they belong to, not their contents.

## Backup password

With encryption off, backups are encrypted with a backup password: see
[Backup and Restore](Backup_and_Restore.md#the-backup-password). **Set / Change backup
password…** and **Show backup password…** are here. With encryption on, the backup password
isn't used.
