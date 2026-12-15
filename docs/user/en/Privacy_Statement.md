# Secluse Privacy Statement
Updated: 2026-12-14

Secluse is built so that your data is yours alone.

**How Secluse protects your privacy:**
- no account and no sign-in;
- no cloud storage or cloud sync;
- no analytics, telemetry, crash reporting or advertising;
- nothing is sent to the developer or a third-party ever.

**Where your data lives.** Your data is stored only on the devices where you install
Secluse and, if you use one, on the PC running the Secluse Hub:
- Windows: `%LOCALAPPDATA%\Secluse`, and `%LOCALAPPDATA%\Secluse Hub` on the hub PC.
- Linux: `~/.local/share/Secluse`, or `~/.var/app/app.secluse.Secluse/data/Secluse` for the
  Flatpak, readable only by your account; and the hub's own folder on a Linux hub computer (see
  [Hub on Linux](Hub_on_Linux.md)).
- Android: Secluse's private app storage. Android's own Google backup and its copy to a new
  phone are turned off for Secluse, so none of it goes to Google Drive.

Backups go only to folders you choose. A template pack you export goes only where you save or
paste it, and holds records only for the tables you tick.

**How it travels.** Devices sync only with a Secluse Hub they have been paired with on your
own network, over an encrypted connection. The hub accepts no device that hasn't been
paired. So devices can find it, the hub announces itself on your home network (never beyond
it) with its computer's name, its version and its certificate's fingerprint; nothing about
your data.

**When Secluse uses the internet.** Only when you ask it to:

- **Check for updates:** one request to GitHub, where Secluse is published, when you press
  the button. It carries nothing about you, your devices or your data. GitHub sees an
  ordinary web request, as it does for any visit.
- **Links you open** from a Link field, the User Guide button, or a download. These open
  in your browser or the app that handles them.
- **Location capture on Android, only with a Map Location field.** Capture current
  location reads the phone's GPS on the phone. If the table also has a *Map Location*
  field, Android's own location service turns the coordinates into a street address, which
  may involve Google's servers, as for any Android app that does this. Without a Map
  Location field, nothing leaves the phone.
- **Location capture on Windows.** A PC has no GPS, so Capture current location asks the
  Windows location service, which works out where the PC is from the Wi-Fi networks it can
  see (or its internet connection) and may send those to Microsoft, as it does for any
  Windows app that uses location. It happens only when you press the button, and only if
  location is allowed in Windows Settings. No street address is looked up on Windows.
- **Scripts you write, if you allow it.** With *Allow scripts to use the internet on this
  device* turned on (Settings → Automation; it's off until you turn it on), a script on that
  device can request web addresses written in it, or send them data, when it runs. Those
  requests go only where the script says and carry only what the script puts in them, such as a stock symbol or a
  key you got from the service. Secluse adds nothing about you, your devices or your data.

**If you email Secluse.** A message to contact@secluse.app is read by Mike and used only to
answer it. Your address and message stay in that mailbox, hosted by Hostinger, and aren't shared
or added to any list. Ask, and they're deleted.

**Permissions** Secluse may ask for, only when you use the feature:
- camera (Image and Barcode fields);
- location (location capture);
- notifications (reminders and scheduled scripts);
- exact alarms on Android (on-time reminders).

**Under Your control.** Everything Secluse stores is in the folders mentioned above. Uninstalling Secluse keeps your data on Windows and Linux, so you don't lose it by accident; delete those folders to
remove it. On Android, uninstalling deletes it, so back it up first.
