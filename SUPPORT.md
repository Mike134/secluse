# Secluse Support
Last Reviewed: 2026-11-30

## Getting help with Secluse

**Check the [User Guide](docs/user/en/Secluse_User_Guide.md).** It covers installing, getting started and every feature. **Known limitations** near the end lists things Secluse deliberately doesn't do yet.

**If something seems wrong, open Settings → General → Health** in Secluse. It checks sync, the database and backups, explains any problem in plain words, and offers a fix where it can.

**Have a question, or an idea to talk through?** Ask in [Discussions](https://github.com/Mike134/secluse/discussions). Use **Q&A** for "how do I…?" and **Ideas** for suggestions. Other users may answer too.

**Found a bug, or want a specific feature?** [Open an issue](https://github.com/Mike134/secluse/issues/new/choose). Pick **Bug report** or **Feature request** and fill in the form.
- **Issues are public**: leave out anything personal.
- A security problem is reported privately instead; see the [Security Policy](SECURITY.md).

**No GitHub account?** Email **contact@secluse.app**. Discussions and issues are still the best place: answers there help everyone, and other users can chime in.

---
## What to expect

Secluse is built and maintained by one individual.

Issues and discussions are usually read within a day or two, email within a few days. There is no guaranteed response time and no guaranteed fix.

**Bugs that can lose or damage data** come first, then other bugs, then ideas.

A fix or feature arrives in a **new release**. The release notes name the issue, and the issue is closed when the release is out. Check for updates in Secluse tells you when a new release is available.

Not every idea will be built. Secluse aims to stay simple, private and local, so an idea that needs a cloud service or an account likely will not happen. You'll get a short reason either way.

Problems caused by editing Secluse's data files outside the app can't be supported. The fix is to restore an unmodified backup, or **Settings → Backup and restore → Take the hub's data…**.

---
## How an issue is tracked

Each issue has a **type**, a **status** and a few labels, shown beside it on GitHub.

| Type      | Meaning                                                    |
| --------- | ---------------------------------------------------------- |
| Bug       | Something doesn't work as it should.                       |
| Feature   | A suggestion for something new or better.                  |
| Task      | Work on Secluse itself, such as publishing it somewhere.   |
| Pack      | A template pack sent in for the catalog.                   |

| Status      | Meaning                                                                  |
| ----------- | ------------------------------------------------------------------------ |
| Backlog     | Accepted, not yet planned for a release.                                 |
| Todo        | Planned for the release named in its milestone.                          |
| In progress | Being worked on now.                                                     |
| In review   | Done, and ships in the next release.                                     |
| Done        | Shipped: the closing comment names the release.                          |
| Not planned | Not going to be done; the reason is given in the issue.                  |
| Duplicate   | Already reported in another issue, which is linked.                      |

| Label            | Meaning                                                                                                   |
| ---------------- | --------------------------------------------------------------------------------------------------------- |
| `P1`             | Fixed first, in a release of its own: lost or damaged data, sync broken, or Secluse unusable.            |
| `P2`             | Planned for the next release.                                                                             |
| `P3`             | Nice to have, some day.                                                                                   |
| `documentation`  | A mistake or gap in the User Guide.                                                                       |
| `accessibility`  | Hard to use with a screen reader, the keyboard or larger text.                                            |
| `needs-info`     | More detail is needed from you before it can go further. Issues left like this for 30 days may be closed. |
| `pack: reviewed` | A pack reviewed and added to the catalog.                                                                 |

Questions belong in [Discussions](https://github.com/Mike134/secluse/discussions); an issue that turns
out to be a question is moved there.

---
