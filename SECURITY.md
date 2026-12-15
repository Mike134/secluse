# Secluse Security Policy
Updated: 2026-12-15

Secluse is built to keep your data on your own devices. If you find a way that it could be
read, changed or stolen by someone who shouldn't have it, please report it **privately**.

## What Secluse does and doesn't protect

**Secluse is not a vault unless you turn encryption on.** To begin with it has no password of
its own, and anyone who can use your device or sign in to your Windows or Linux account can read what's
in Secluse. With [encryption](docs/user/en/Security.md) on (from Secluse 2.0), the data on the device is
encrypted and opens only with your passphrase or recovery key. Backups are encrypted either
way (from Secluse 2.0): with a backup password, or with encryption's key. Backups made before
2.0 aren't.

- **Turn encryption on before storing sensitive information** such as passwords, PINs, bank
  or card numbers, or Social Security and other government ID numbers. Without it, anyone who
  can use your device or sign in to your account can read them. With it on, they're encrypted
  with the rest of your data, and Secluse locks again after the **Lock after** time when you're
  not using it.
- **Protecting your devices is up to you:** a screen lock or Windows sign-in, drive
  encryption (BitLocker on Windows; disk encryption on Linux; Android encrypts storage when a screen lock is set), and
  care over where your backups are kept.
- **What Secluse does protect:** data travelling between your devices and the hub is
  encrypted, and the hub only accepts devices you've paired with it.

*So "someone with my unlocked device or my Windows account can read my Secluse data" isn't a*
*security flaw in Secluse, and isn't something to report.*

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

- **The Secluse app** (Windows, Linux and Android) and **Secluse Hub**.
- **Pairing, and the encrypted connection between devices and the hub.**
- **Backups, restores and the data files Secluse keeps.**

## Out of scope

- Problems that arise from someone else who has access to your device or device account;
- The security of your own network, devices, or the folders you choose for backups;
- Reading Secluse's data from a device, account or backup file someone already has access to,
  when encryption is off, or while Secluse is unlocked (see above).
