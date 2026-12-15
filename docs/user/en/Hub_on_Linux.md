# Hub on Linux
Updated: 2026-12-14

From Secluse 2.2, the hub can run on a Linux computer instead of a Windows PC: a home server,
a NAS, a Raspberry Pi or a small always-on box. It does everything the Windows hub does. It
has no window of its own: you manage it from any paired device, in **Settings → Hub and sync →
Hub settings…** (see [Hub and Sync](Hub_and_Sync.md#hub-settings)).

What the Secluse Hub window does on Windows is done here from a paired device, or with a
command on the hub's computer: see [Where things are](Choosing_Your_Setup.md#where-things-are).
To set up a Linux hub from the start, see [Choosing your setup](Choosing_Your_Setup.md#setup-3-hub-on-a-linux-computer-or-nas).

There are two ways to run it:
- **[Docker](#in-docker)**, on anything that runs Docker (most NAS boxes included).
- **[The plain download](#the-plain-download)**, on a Linux computer with systemd (Ubuntu,
  Debian, Raspberry Pi OS, Fedora and most others).

Both come for 64-bit Intel and AMD computers (x64) and for 64-bit ARM (ARM64, for example a
Raspberry Pi 4 or 5 running a 64-bit system).

Only one hub per group of devices. If you move from a Windows hub to a Linux one, see
[Moving the hub to another computer](#moving-the-hub-to-another-computer).

## In Docker

1. In an empty folder, save this as `docker-compose.yml`:

   ```yaml
   services:
     hub:
       image: ghcr.io/mike134/secluse-hub:latest
       restart: unless-stopped
       network_mode: host
       volumes:
         - secluse-hub-data:/data
       stop_grace_period: 60s

   volumes:
     secluse-hub-data:
   ```

2. Start it: `docker compose up -d`. It starts again by itself after a restart.
3. Get the code for your first device, then pair it (see [Pairing](#pairing)):
   `docker compose exec hub secluse-hub pair`

- **The host network** (`network_mode: host`) lets devices find the hub by themselves and
  gives it your computer's own address, port 1340. Without it (`ports: ["1340:1340"]`
  instead), the hub works, but devices must type its address, and `pair` may show the
  container's address: add `--address` and your computer's address.
- **Its data** (the database, its certificate, the pairings and backups) is in the
  `secluse-hub-data` volume, at `/data` inside the container. Keep the volume: deleting it
  deletes the hub's data.
- **The log:** `docker compose logs hub`, or **Show the Hub's log** in Hub settings.
- **Update:** `docker compose pull && docker compose up -d`. The data and pairings are kept.
- **A backup folder elsewhere** (another disk, a NAS share): mount it into the container, for
  example add `- /mnt/disk/secluse-backups:/backups` under `volumes:`, make that folder
  writable by the hub (`sudo chown 1340:1340 /mnt/disk/secluse-backups`), then
  `docker compose up -d` and choose `/backups` in Hub settings → **Change folder…**. Not
  `/data`: that's the hub's own data, and the hub refuses it.

## The plain download

1. From the [release page](https://github.com/Mike134/secluse/releases/latest), download
   `secluse-hub-<version>-linux-x64.tar.gz`, or `…-linux-arm64.tar.gz` for ARM64.
   (`uname -m` says which: `x86_64` is x64, `aarch64` is ARM64.)
2. Unpack it and run the installer:
   ```
   tar -xzf secluse-hub-*-linux-*.tar.gz
   cd secluse-hub
   sudo ./install.sh
   ```
3. It starts the hub and shows the pairing code for your first device: pair it now (see
   [Pairing](#pairing)). The code lasts until a device uses it.

- **What it installs:** the program in `/opt/secluse-hub`, a `secluse-hub` command, a
  `secluse-hub` system user it runs as, and a systemd service that starts it with the computer
  and restarts it if it stops.
- **Its data** is in `/var/lib/secluse-hub`, readable only by that user. Its backups go to
  `/var/lib/secluse-hub/backups` unless you choose another folder in Hub settings → **Change
  folder…**. The hub must be able to write there: for a folder it can't, that dialog shows the
  command that gives it one, such as
  `sudo install -d -o secluse-hub -g secluse-hub '/mnt/backup/Secluse Hub Backups'`.
- **Check it:** `secluse-hub status`, or `systemctl status secluse-hub`.
- **The log:** `journalctl -u secluse-hub`, `/var/lib/secluse-hub/hub.log`, or **Show the
  Hub's log** in Hub settings.
- **Update:** download the new version and run its `install.sh` the same way. It says
  *Updating*, and the data and pairings are kept: there's nothing to pair again.
- **Another port:** `sudo systemctl edit secluse-hub`, add
  ```
  [Service]
  Environment=SECLUSE_HUB_PORT=1341
  ```
  then `sudo systemctl restart secluse-hub`, and pair the devices again.
- **Uninstall:** `sudo /opt/secluse-hub/uninstall.sh` removes the program and keeps the data,
  so installing again carries on with the same pairings and needs no new pairing.
  `sudo ./uninstall.sh --purge` (in the
  unpacked download) deletes the data and the backups in `/var/lib/secluse-hub` too, after
  you type `DELETE`.

## Pairing

There's no screen on the hub, so the **first device** is paired with a code from the hub's
computer. After that, every other device is paired from a device that's already paired.

**The first device:**
1. **Get the code.** `install.sh` shows it when it finishes. Later, or for Docker, ask for it:
   - **The plain download:** `secluse-hub pair`
   - **Docker:** `docker compose exec hub secluse-hub pair`

   It shows a 6-digit code, the hub's address (for example `192.168.1.50:1340`) and a QR code.
   While no device is paired, the code lasts until a device uses it, and asking again shows
   the same one.
2. **On the device,** open Secluse: **Settings → Hub and sync → Pair with a hub…** (or
   **Connect to a hub…** on a new install's first screen).
3. **Choose the hub** under **Hubs on this network** (*Secluse Hub on* and the computer's
   name). If it isn't listed, type its address. An Android phone can **Scan the QR code**
   instead.
4. **Type the code** and press **Pair**. The device's data becomes the hub's starting data.
5. **Restart Secluse** when it asks (on Windows it opens again by itself). It then syncs.

**Every other device:** on a paired device, **Settings → Hub and sync → Hub settings… → Pair
another device…** shows a code and a QR for 5 minutes. On the new device, do steps 2 to 5 with
that code. It takes the hub's data (see [Hub and Sync](Hub_and_Sync.md#pairing-a-device)).

`secluse-hub pair` also works once devices are paired; its code then lasts 5 minutes.

## The firewall

Most Linux computers have no firewall on. If yours does, let devices reach port 1340 (and
port 5353, so they find the hub by themselves). With ufw:
```
sudo ufw allow 1340/tcp
sudo ufw allow 5353/udp
```

## Encryption on a Linux hub

[Encryption](Security.md#with-a-hub) works the same as on Windows. After the hub's computer or
the container restarts, the hub is **locked** until a device with the key connects. That
happens by itself within seconds while Secluse is open and unlocked on any device.
`secluse-hub status` and Hub settings say whether it's locked.

## The backup password on Linux

With encryption off, the hub's backups are encrypted with its backup password (set in Hub
settings). On Linux the hub keeps that password in a file readable only by the hub's user
(`backup_password.txt` in its data folder), where Windows locks it to the Windows account.
Anyone with administrator (root) access to the hub's computer can read it, and the hub's data
too. Turning encryption on avoids this: the hub then keeps no key at all.

## Moving the hub to another computer

To move from a Windows hub to a Linux one (or between any two computers):
1. Make sure every device has synced (each shows it's connected).
2. Install the new hub. It starts empty.
3. On each device, **Settings → Hub and sync → Leave this hub**, then pair it with the new
   hub. The first device fills the new hub with its data; every later device takes the hub's
   data (see [Hub and Sync](Hub_and_Sync.md#pairing-a-device)).
4. Uninstall the old hub when everything is across.

The old hub's backups stay where they were: keep them until the new hub has backups of its
own.
