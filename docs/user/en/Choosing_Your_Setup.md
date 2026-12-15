# Choosing your setup
Updated: 2026-12-14

Secluse works on one device by itself. To use it on several devices, they sync through a
**hub**: a small program on one computer in your home that keeps a shared copy of your data.
Pick your setup below, then follow its steps from the start.

| Setup | For you if… | You need |
|---|---|---|
| [1. One device](#setup-1-one-device) | You use Secluse on one computer or one phone | Just Secluse |
| [2. Hub on a Windows PC](#setup-2-hub-on-a-windows-pc) | Your devices are Windows PCs and Android phones | A Windows PC that's on while you use Secluse |
| [3. Hub on a Linux computer or NAS](#setup-3-hub-on-a-linux-computer-or-nas) | You have an always-on Linux computer, home server or NAS | That computer, with Docker or with systemd |
| [4. Everything on Linux](#setup-4-everything-on-linux) | Your computers run Linux, with Android phones alongside | A Linux computer that's on while you use Secluse |

**Not sure?**
- **Only one device?** Setup 1. You can add a hub later and keep everything.
- **Several devices, and a Windows PC that's usually on?** Setup 2.
- **Several devices, and a Linux computer or NAS that's always on?** Setup 3. The hub needs no
  screen there, and you manage it from your devices.
- **Your computers run Linux, and there's no Windows PC?** Setup 4.

Every setup keeps your data on your own devices: no account, no cloud.

## Setup 1: One device

![One device and its backups](../images/setup_one_device.svg)

1. **Install Secluse** on the computer or phone (see
   [Installing on Windows](Getting_Started.md#installing-on-windows),
   [Installing on Linux](Getting_Started.md#installing-on-linux) or
   [Installing on Android](Getting_Started.md#installing-on-android)). On Windows, choose
   **Secluse only**.
2. **Start** from a template, your own table, or the sample data (see
   [The first screen](Getting_Started.md#the-first-screen)).
3. **Turn on backups:** **Settings → Backup and restore → Automatic backups**, and choose a
   folder, best on another disk or in a synced folder. They're the only other copy of your data.
4. **Encryption** is optional: **Settings → Security → Turn on encryption…** (see
   [Security](Security.md)).

**You're done when** Settings → Backup and restore shows a recent backup.

**Adding a device later:** set up a hub (setup 2, 3 or 4), then pair this device **first**: its data
becomes the hub's, and every other device takes a copy.

## Setup 2: Hub on a Windows PC

![A hub on a Windows PC, with other devices on the home network](../images/setup_windows_hub.svg)

Choose the PC that's on your home network the most. Secluse can run on it too.

1. **Install on the hub PC:** run the Windows setup and choose **Secluse and Secluse Hub** (or
   **Secluse Hub only**). On the options page, tick **Start Secluse Hub when you sign in to
   Windows** and **Allow Secluse Hub through Windows Firewall on private networks**.
2. **Check the network is Private:** in Windows Settings → Network & internet, your home
   network must be *Private*. On a *Public* network Windows blocks your other devices.
3. **Get a code:** open Secluse Hub and choose **Pair a device**. It shows a 6-digit code, the
   hub's address and a QR code, for 5 minutes.
4. **Pair the first device,** the one with your data (or the one you'll start on): in Secluse,
   **Settings → Hub and sync → Pair with a hub…** (or **Connect to a hub…** on the first
   screen), choose the hub under **Hubs on this network**, type the code, and **Pair**. Its
   data becomes the hub's. Press **Restart Secluse** when it asks.
5. **Install Secluse on every other device:** the Windows setup (**Secluse only**) or the
   Android app.
6. **Pair each one:** on a paired device, **Settings → Hub and sync → Hub settings… → Pair
   another device…** gives a code (or use **Pair a device** in Secluse Hub). On the new device,
   pair as in step 4, choose **Use the hub's data…**, and restart. An Android phone can **Scan
   the QR code** instead of typing.
7. **Backups:** the hub backs up everything once a day. In Hub settings → **Hub backups**,
   **Change folder…** to another disk or a synced folder, and set a backup password.
8. **Encryption** is optional, and can be turned on later from any paired device (see
   [Security: With a hub](Security.md#with-a-hub)).

**You're done when** every device shows *Connected* under Settings → Hub and sync, and Hub
settings lists them all.

More: [Hub and Sync](Hub_and_Sync.md).

## Setup 3: Hub on a Linux computer or NAS

![A hub on a Linux computer or NAS, with devices on the home network](../images/setup_linux_hub.svg)

The hub runs with no window: you manage it from any paired device, in **Hub settings**. It
comes for 64-bit Intel and AMD computers (x64) and 64-bit ARM (such as a Raspberry Pi 4 or 5).

1. **Choose how to run it:**
   - **Docker:** on anything that runs Docker, most NAS boxes included.
   - **The plain download:** on a Linux computer with systemd (Ubuntu, Debian, Raspberry Pi OS,
     Fedora and most others). It installs a service that starts with the computer.
2. **Install it** as [Hub on Linux](Hub_on_Linux.md) shows for [Docker](Hub_on_Linux.md#in-docker)
   or [the plain download](Hub_on_Linux.md#the-plain-download). It starts the hub.
3. **Get the first code:** the plain download's `install.sh` shows it when it finishes. For
   Docker, run `docker compose exec hub secluse-hub pair`. Until a device is paired, the code
   lasts until it's used.
4. **Pair the first device,** the one with your data: in Secluse, **Settings → Hub and sync →
   Pair with a hub…**, choose *Secluse Hub on* and the computer's name under **Hubs on this
   network**, type the code, and **Pair**. Its data becomes the hub's. Press **Restart
   Secluse** when it asks.
5. **Install Secluse on every other device,** then **pair each one** from a paired device:
   **Settings → Hub and sync → Hub settings… → Pair another device…** gives a code for 5
   minutes. On the new device, pair as in step 4, choose **Use the hub's data…**, and restart.
6. **Backups:** the hub backs up everything once a day, into its data folder at first. To keep
   them on another disk: with Docker, mount a folder into the container (see
   [In Docker](Hub_on_Linux.md#in-docker)); with the plain download, choose a folder the hub can
   write to in Hub settings → **Hub backups → Change folder…**. Then set a backup password.
7. **If the computer has a firewall on,** let devices reach port 1340 (see
   [The firewall](Hub_on_Linux.md#the-firewall)).
8. **Encryption** is optional, as in setup 2. After the hub's computer restarts, the hub stays
   locked until a device with Secluse unlocked connects, which happens by itself.

**You're done when** every device shows *Connected*, and Hub settings lists them all.

More: [Hub on Linux](Hub_on_Linux.md).

## Setup 4: Everything on Linux

![The hub on the Linux computer that is on the most, with Secluse on every device](../images/setup_all_linux.svg)

Secluse on your Linux computers, the Android app on your phones, and the hub on a Linux
computer. Put the hub on the computer that's on the most: an always-on home server or NAS if
you have one, otherwise your main Linux desktop.

1. **Set up the hub** as in [setup 3](#setup-3-hub-on-a-linux-computer-or-nas), steps 1 to 3.
   On a desktop computer, the plain download is the simplest: it starts with the computer, with
   no window.
2. **Install Secluse on each Linux computer,** as the AppImage, or from Flathub once it's there (see
   [Installing on Linux](Getting_Started.md#installing-on-linux)). It can run on the hub's
   computer too. Install the Android app on your phones.
3. **Pair the first device,** the one with your data, then **pair each other one** from a
   paired device, as in setup 3, steps 4 and 5.
4. **On each Linux computer,** turn on **Settings → Automation → Background processes → Run
   scheduled events while Secluse is closed**, so reminders and scheduled scripts come with
   Secluse closed, and **Stay connected to the Hub** on the same screen, so a reminder set on
   another device reaches this one on time.
5. **Backups, the firewall and encryption** as in setup 3, steps 6 to 8. With encryption, a
   Linux computer that should run reminders while Secluse is locked or closed also needs
   **Settings → Security → Let the keyring hold the key for background tasks**.
6. **Sign in with your password** on each Linux computer, not automatically: your keyring then
   unlocks, and Secluse can keep its backup password there (see
   [Installing on Linux](Getting_Started.md#installing-on-linux)).

**You're done when** every device shows *Connected*, and Hub settings lists them all.

More: [Hub on Linux](Hub_on_Linux.md), [Installing on Linux](Getting_Started.md#installing-on-linux).

## Where things are

The Windows hub has its own window; a Linux hub has none. Hub settings, on any paired device,
works with both.

| To… | Windows hub: Secluse Hub window | Any hub: Hub settings on a paired device | Linux hub: on its computer |
|---|---|---|---|
| Pair the first device | **Pair a device** | — | The code `install.sh` shows, or `secluse-hub pair` |
| Pair another device | **Pair a device** | **Pair another device…** | `secluse-hub pair` |
| See, rename or remove devices | **Paired devices** (no Rename) | **Paired devices** | — |
| Back up, restore, backup password | **Hub backups**, **Restore** | **Hub backups** | — |
| Alerts and the log | **Alerts**, **Log** | **Alerts and log** | `journalctl -u secluse-hub`, or `docker compose logs hub` |
| Is it running? | **Status** | **Status** | `secluse-hub status` |
| Start with the computer | **Windows setup** card | — | Already done (systemd or Docker) |
| Update | Run the new Windows setup | — | The new `install.sh`, or `docker compose pull && docker compose up -d` |

Hub settings is under **Settings → Hub and sync → Hub settings…**.

## Changing your setup later

- **From one device to a hub:** set up the hub, and pair this device first (see setup 1).
- **From a Windows hub to a Linux one,** or to another computer: see
  [Moving the hub to another computer](Hub_on_Linux.md#moving-the-hub-to-another-computer).
- **A new or replacement device:** install Secluse and pair it from a paired device. A device
  you no longer use: **Remove** it in Hub settings → **Paired devices**.
