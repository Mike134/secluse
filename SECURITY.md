# Security policy

Secluse is built to keep your data on your own devices. If you find a way that it could be
read, changed or stolen by someone who shouldn't have it, please report it **privately**.

## How to report

Use GitHub's private reporting form:
**[Report a vulnerability](https://github.com/Mike134/secluse-releases/security/advisories/new)**.
It is also under this repository's **Security** tab. Only the maintainer can see what you
send.

**Please don't** open a public issue, post in discussions, or share details elsewhere until a
fix has been released.

Helpful to include:
- the Secluse version (Settings → About and updates), and whether it's Windows, Android or
  the Secluse Hub;
- what an attacker could do, and what they would need (for example, access to your home
  network, or to a paired device);
- steps to reproduce it, if you have them.

## What happens next

- You'll get an acknowledgement, and the report is looked into as a priority.
- If it's confirmed, a fix is released as soon as practical. The release notes describe the
  problem once updating is possible.
- You'll be credited in the release notes if you'd like to be.

Secluse is maintained by one person, so there is no bug bounty.

## Supported versions

Only the **latest release** receives fixes. Settings → About and updates → **Check for
updates** tells you if you're behind.

## What's in scope

- **The Secluse app** (Windows and Android) and **Secluse Hub**.
- **Pairing, and the encrypted connection between devices and the hub.**
- **Backups, restores and the data files Secluse keeps.**

Out of scope:
- problems that need someone to already control your device or Windows account;
- the security of your own network, devices, or the folders you choose for backups.
