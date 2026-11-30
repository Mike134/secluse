# Secluse Security Policy
Last Reviewed: 2026-11-29

Secluse is built to keep your data on your own devices. If you find a way that it could be
read, changed or stolen by someone who shouldn't have it, please report it **privately**.

## What Secluse does and doesn't protect

**Secluse is not a vault.** It has no password or PIN of its own, and it doesn't encrypt your
data on the device or in backups. Anyone who can use your device, sign in to your Windows
account, or open one of your backup files can read what's in Secluse. Your Secluse data is
only as safe as the device it's on.

- **Don't use Secluse as a password manager,** and don't store highly sensitive information
  in it: bank or card numbers, Social Security or other government ID numbers, passwords or
  PINs. Use a dedicated password manager for those.
- **Protecting your devices is up to you:** a screen lock or Windows sign-in, drive
  encryption (BitLocker on Windows; Android encrypts storage when a screen lock is set), and
  care over where your backups are kept.
- **What Secluse does protect:** data travelling between your devices and the hub is
  encrypted, and the hub only accepts devices you've paired with it.

*So "someone with my unlocked device, my Windows account or a backup file can read my Secluse*
*data" isn't a security flaw in Secluse, and isn't something to report.*

## How to report

Use GitHub's private reporting form: **[Report a vulnerability](https://github.com/Mike134/secluse/security/advisories/new)**.
It is also under this repository's **Security** tab. Only the maintainer can see what you
send.

**No GitHub account?** Email **security@secluse.app**. Please follow the same rule: don't share
the details anywhere else until a fix is out.

**Please don't** open a public issue, post in discussions, or share details elsewhere until a
fix has been released.

Helpful to include:
- the Secluse version (Settings → About and updates), and whether it's Windows, Android or
  the Secluse Hub;
- what an attacker could do, and what they would need (for example, access to your home
  network, or to a paired device);
- steps to reproduce it, if you have them.

## What happens next

1. You'll get an acknowledgement, and the report is looked into as a priority.
2. If it's confirmed, a fix is released as soon as practical. The release notes describe the problem once updating is possible.
3. You'll be credited in the release notes if you'd like to be.
4. There is no bug bounty, other than a thank you.

## Supported versions

Only the **latest release** receives fixes. Settings → About and updates → **Check for
updates** tells you if you're behind.

## What's in scope

- **The Secluse app** (Windows and Android) and **Secluse Hub**.
- **Pairing, and the encrypted connection between devices and the hub.**
- **Backups, restores and the data files Secluse keeps.**

## Out of scope

- Problems that arise from someone else who has access to your device or device account;
- The security of your own network, devices, or the folders you choose for backups;
- Reading Secluse's data from a device, account or backup file someone already has access to
  (Secluse doesn't encrypt stored data; see above).
