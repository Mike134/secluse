<img src="secluse_icon_flat.png" alt="Secluse" width="219">

# Secluse User Guide

## Preface

Secluse database was built in a collaboration by Mike Nichols, a retired Global Information Technologist, and Claude AI Chat and Code, primarily using the desktop version.

The purpose of Secluse is to provide a database type app where the data lives entirely within the user's devices, giving a high level of privacy. No cloud services; data never leaves your LAN. Your data is as secure and private as your devices and your network.

For example, you have 4 devices: a Windows desktop, a laptop, a phone and maybe a tablet. Secluse runs on all of them, and the Secluse Hub lives on the Windows desktop. When devices are connected to your LAN, synchronization happens in real time. When a device is away from your LAN, its changes are held, and once it reconnects, the changes made on every device are exchanged. It is recommended that the Secluse Hub live on the device that is connected to the LAN the most.

A single device needs no hub at all: Secluse works fully on its own, and a hub can be added later.

![How Secluse devices sync through the hub](secluse_overview_image.png)

Secluse is built using Flutter and Dart, with one code base for every device type. It runs on Windows 11 and Android 10 or later; it is not available for Apple devices.

Downloads and release notes: [github.com/Mike134/secluse-releases](https://github.com/Mike134/secluse-releases).

**Privacy:** Secluse has no account, no cloud service and no analytics. Your data is stored only on your own devices and the hub PC, and travels only between them, encrypted, on your own network. Secluse contacts the internet only when you ask it to:
- **Check for updates:** one request to GitHub, carrying nothing about you or your data.
- **Links you open** from a Link field.
- **On Android, Capture current location with a Map Location field:** Android's own location service turns the coordinates into a street address, which may involve Google's servers. Without a Map Location field, location capture stays on the phone.

## Contents

- [Installing Secluse](#installing-secluse)
- [Getting started](#getting-started)
- [Getting around](#getting-around)
- [Tables and records](#tables-and-records)
- [Field formats](#field-formats)
- [Views](#views)
- [Recurring reminders](#recurring-reminders)
- [Scripts and events](#scripts-and-events)
- [Schema engine (Settings)](#schema-engine-settings)
- [Import, export, backup](#import-export-backup)
- [Search](#search)
- [Settings](#settings)
- [Health and troubleshooting](#health-and-troubleshooting)
- [What is per-device and what is shared](#what-is-per-device-and-what-is-shared)
- [Sync and the hub](#sync-and-the-hub)
- [Known limitations](#known-limitations)

## Installing Secluse

### Windows

Run `Secluse-Setup-<version>.exe`. It installs for your Windows account only, so it
needs no administrator rights, into `%LOCALAPPDATA%\Programs\Secluse`. Windows 11 (64-bit)
is required.

- **What to install.** Choose *Secluse and Secluse Hub*, *Secluse only*, *Secluse Hub
  only*, or *Custom*. You only need the Hub on **one** PC, the one that is on and on your
  home network the most (see [The hub](#the-hub)). Every other device just needs Secluse.
- **Options.**
  - *Create a desktop shortcut for Secluse* (off by default).
  - *Start Secluse Hub when you sign in to Windows* (Hub only).
  - *Allow Secluse Hub through Windows Firewall on private networks* (Hub only). This one
    asks for administrator permission for that single change. Other devices can't reach
    the Hub without it.

  The last two are the same settings as the Hub's own **Windows setup** card, so you can
  change them there later.
- **Start menu.** Secluse and Secluse Hub each get their own Start menu entry. Pin those
  entries rather than the `.exe` files: a pinned `.exe` shows its file name instead of the
  app's name.
- **Unsigned builds.** Early builds aren't code-signed, so Windows SmartScreen may warn
  that the publisher is unknown. Choose **More info → Run anyway** if you trust the download.

**Updating:** run the newer setup file. It closes Secluse, the Hub and the hub server if
they are running from the installed folder, replaces the program files, and leaves your
data alone.

**Uninstalling:** Settings → Apps → Installed apps → Secluse → Uninstall. Your data is
**kept**, in `%LOCALAPPDATA%\Secluse` and `%LOCALAPPDATA%\Secluse Hub` (see
[Where Secluse keeps its data](#where-secluse-keeps-its-data)); delete those folders
yourself if you don't need it. Uninstalling also removes Secluse's background task and the
Hub's start-with-Windows setting. It does **not** remove the firewall rule.

### Checking for updates

Settings → **About and updates** shows the version you have. **Check for updates**
compares it with the newest published Secluse release. The Secluse Hub has the same card.

- The check runs **only when you press the button**. Secluse never checks on its own
  and never downloads or installs anything by itself.
- It makes one request to GitHub, where releases are published, and sends nothing about
  your device or your data.
- If a newer version exists, you see what's new, plus **Download** (opens the setup file or
  Android app file in your browser) and **Release page**.
- **Updating Windows:** run the downloaded setup file. It updates Secluse and, if installed,
  the Hub on that PC, and keeps your data.
- **Updating Android:** open the downloaded app file. Android may ask you to allow
  installing from your browser.
- **After a sync-protocol change,** a device and the hub may both need the new version
  before they sync again. See "Versions and updates" under [Health and troubleshooting](#health-and-troubleshooting).

### Android

Install the signed `Secluse-<version>.apk`. Android 10 or later is required. Android asks
you to allow installing apps from the browser or file manager you opened it with.

**Android only?** Secluse works fully on a single phone or tablet. But two or more Android
devices can't share data with each other on their own: syncing always goes through
**Secluse Hub**, and the Hub runs only on a Windows PC. See
[Getting started](#getting-started), step 4.

## Getting started

**1. The first screen.** A new install opens to four choices:
- **Create your first table**: start using Secluse on this device on its own.
- **Explore with sample data**: adds three sample tables in a sidebar group called
  **Demo Group**, so you can try things before building your own:
  - *Demo All Fields* has one field of every format, with three sample records. Its
    **Say hello** button runs a small script.
  - *Demo Child* holds the records that *Demo All Fields* links to. The *Child names* and
    *Children total* fields show values from those links.
  - *Demo Lookup* is the list behind the *Category* dropdown.

  They are ordinary tables: edit them freely, and delete them when you're done
  (**Settings → Manage tables**). Deleted tables move to the **Deleted** section at the
  bottom of that screen, where you can restore them or delete them permanently. Deleting
  the tables leaves the button's script behind: delete it too, under **Scripts** in the
  sidebar, named *Demo: say hello*.
- **Connect to a hub…**: join devices you already keep in sync (see step 4).
- **Restore from a backup file…**: bring back data you backed up earlier.

**2. Plan a table, then create it.** Think first about which tables your new one will link
to (for example, a *Tasks* table that links to a *Projects* table), and create those first.
Then use **Settings → New table**: give it a name, add fields, and pick a format for each
(text, date, number, dropdown, a link to another table and so on; see
[Field formats](#field-formats)). Or choose **Start from a template** for a ready-made
table such as Contacts, Books or Expenses. Fields can be added, renamed and reordered
later.

**3. Add records.** Pick the table in the sidebar (Windows) or drawer (Android), then
**Add**. Records can be edited in the form or directly in the grid. Try the other views,
such as List, Kanban and Calendar ([Views](#views)).

**4. Add another device (optional).** To keep several devices in sync:
1. On one Windows PC that is usually on, install **Secluse Hub** (see
   [Installing Secluse](#installing-secluse)). On the installer's options page, tick
   **Start with Windows** and **Allow through Windows Firewall**.
2. In the Hub window, choose **Pair a device**. It shows a code, an address and a QR code.
3. On your first device, **Settings → Hub connection → Pair with a hub…**, and enter them
   (or scan the QR code on Android). Its data becomes the hub's starting data.
4. On each other device, do the same. Choose **Use the hub's data** to get a copy of
   everything.

Details are in [Pairing a device with the hub](#pairing-a-device-with-the-hub).

**5. Protect your data.** Turn on **Settings → Automatic backups** on at least one device,
or use the Hub's own backups ([Import, export, backup](#import-export-backup)). With no
hub, backups are the only copy of your data other than the device itself.

**If something seems wrong,** open **Settings → Health**
([Health and troubleshooting](#health-and-troubleshooting)).

## Getting around

The nav sidebar (Windows) / drawer (Android) lists, top to bottom: your
tables (grouped, if you've grouped any — see below), **Search**,
**Scripts**, then a **Settings** icon. Everything table-specific — Manage
fields, Manage events, Manage views, Import/Export, Backup — lives inside
that table's own screen or the Settings menu, not the sidebar itself.
**Scheduled Events**, **Manage events**, and **Background processes** are
all reached via Settings.

A table can have its own icon, shown next to its name in the sidebar/
drawer and in Manage Tables' own list — a plain generic icon if you never
set one. See "Schema engine (Settings) → Table icon" below for how to set
it.

## Tables and records

- Every table has a **Grid** view by default (spreadsheet-style), plus
  whatever List/Kanban/Calendar views you've added (see "Views" below).
- **Add** (`+` in the title bar) opens a blank form. **Copy** (icon next to
  it) duplicates the currently-selected grid row into a new form,
  `id` excluded, and any field with "Carry value forward when copying"
  unticked (see "Field formats" below) starts at its default/empty.
- **Save** is in the form's own AppBar, directly right of the "Edit"/"Add"
  title — not at the bottom of the form, so it's reachable without
  scrolling through a long record first.
- Grid cells are inline-editable: click to select, click again (or
  double-click) to edit. Lookup/inline-select cells edit via a dropdown;
  linked-record cells via a picker dialog (the link icon in the cell).
- Column header menu (the hamburger icon on each column): resize, hide,
  freeze left/right, sort, filter, **Group by this column**, **Wrap
  text**, **Set column footer...** (sum/avg/min/max/count), and for
  lookup columns, **Filter by value...** (picks the real display value,
  not the underlying id).
- **Filters** dialog: build one or more conditions (Add Filter/Remove
  Filter/Clear Filters) — every condition is **ANDed** together, even two
  rows on the same column, so there's no built-in "match any of these"
  option. To match one of several values in a single condition, use
  filter type **Regex** with alternation, e.g.
  `^(Appointment|Occasion|Holiday)$` on an Event Type column. **Not
  equals** is also available (right after Equals in the Type dropdown) —
  same display-text-aware matching Equals gets (a lookup/dropdown column
  compares against the value you'd actually read, not its underlying id).
  It doesn't get the Today/Tomorrow/This week keyword treatment below —
  on a date/dateTime column it's a literal not-equal-to-this-exact-value
  comparison. **Is Empty** and **Is Not Empty** need no value: leave the
  value box blank. For example, *Received Date* **Is Empty** shows only
  the rows with no received date yet. **Save as
  Filter Set** names and saves the current conditions so they can be
  reused later — from this same Grid, or (see "Views → Calendar" below)
  applied to a table shown on the Calendar. A column with an active
  filter shows a small filter icon next to its title — it's a visual
  indicator only (tapping it does nothing); reopen or change a filter
  through the column's own header menu.
- **Date filters understand "Today"/"Tomorrow"/"This week"/"Next N days"/"Last N days"** — on a
  date/dateTime column, typing one of those words as the filter value
  (instead of an exact date) matches the whole day/week rather than one
  literal value: **Equals** matches anything within that period,
  **Greater than**/**Less than** (and their "or equal to" variants) treat
  it as a bound (e.g. "Greater than: Today" = anything after today).
  "Next N days" and "Last N days" take any number: "Next 7 days" is seven calendar days starting today, "Last 30 days" is thirty days ending today (both include today). The "Next n days"/"Last n days" buttons fill in 7; change the number to whatever you want, e.g. "Next 10 days".
  "This week" starts Monday, same as the Calendar view. Five quick-set
  buttons (Today/Tomorrow/This week/Next n days/Last n days) appear under a filter row once
  you've picked a date/dateTime column, so you don't have to type the
  word by hand — they set the filter to Equals and fill in the value;
  pick a different comparison (Greater than, etc.) afterward if you want
  a bound instead. A saved Filter Set using one of these keywords stays
  relative — reapplying it next week still means *that* week, not the
  week it was saved.
- **To tweak an existing Filter Set** (rather than build a new one from
  scratch): click that Filter Set's own button first (in the view
  switcher bar) to load its conditions onto the grid, open "Set Filter"
  from any column, make your changes, then **Save as Filter Set...**
  again using the **exact same name** (matching is case-insensitive —
  `week`/`Week`/`WEEK` are all the same set). This updates the existing
  Filter Set in place — every List/Kanban view (and Calendar's own Filter
  picker) referencing it picks up the change automatically, no need to
  reconfigure anything pointing at it. A genuinely different name always
  creates a new, separate Filter Set instead.
- Right-click (Windows) or long-press-drag (Android) a table in the
  sidebar to move it into a group, or drag onto another table to reorder
  within a group. "Sort A-Z" icon on a group header sorts its members.
- **Groups themselves can be reordered too** — long-press-drag one group
  header onto another (either platform) to move it, or use the "Sort
  groups A-Z" action above the group list (a small icon in the rail on
  Windows, a menu item at the top of the drawer on Android) to sort every
  group alphabetically in one go. This is separate from, and doesn't
  affect, the ordering of tables *within* a group above. The "Ungrouped"
  bucket can be reordered the same way as any real group.
- Toolbar icons on a Grid view: **Import from CSV**, **Export to CSV**,
  **Restore default view** (resets column widths/order/sort/filter back
  to the table's defaults — per device, doesn't touch shared data).

### Using Regex in filters

Regex ("regular expression") is a compact pattern language for matching
text — its own filter **Type** in the Filters dialog, for anything the
other filter types can't express directly (matching one of several exact
values, "doesn't contain," etc.). Two things behave differently from
every other filter type here, worth knowing up front:

- **It matches anywhere in the value by default, not the whole value.**
  A pattern like `close` matches "closed", "disclosed", and "close" alike
  — anchor it (see `^`/`$` below) if you mean the whole value.
  `Equals`/`Contains`/etc. don't have this ambiguity; Regex does, because
  it's a real pattern-matching engine, not a fixed comparison.
- **It's case-sensitive — every other filter type isn't.** `closed`
  won't match a value stored as `Closed`. There's no on/off switch for
  this in the app; see "Case sensitivity" below for the workaround.

#### The building blocks

| Symbol      | Means                                 | Example    | Matches                                    |
| ----------- | -------------------------------------- | ---------- | ------------------------------------------- |
| Plain text  | Itself, literally                     | `closed`   | any value containing "closed"              |
| `.`         | Any single character (except newline) | `c.t`      | "cat", "cot", "c9t"                        |
| `^`         | Start of the value                    | `^Task`    | value starting with "Task"                 |
| `$`         | End of the value                      | `Done$`    | value ending with "Done"                   |
| `^...$`     | The *whole* value, start to end       | `^closed$` | value is exactly "closed", nothing more    |
| `\|`        | Alternation ("or")                    | `Task\|Event` | "Task" or "Event" anywhere in the value |
| `()`        | Groups part of a pattern together     | `(ab)+`    | "ab", "abab", "ababab", ...                |
| `[...]`     | Any one character from a set          | `[aeiou]`  | any single vowel                           |
| `[^...]`    | Any one character *not* in a set      | `[^0-9]`   | any character that isn't a digit           |
| `[a-z]`     | A range within a set                  | `[A-Za-z]` | any single letter                          |
| `?`         | Zero or one of the previous item      | `colou?r`  | "color" or "colour"                        |
| `*`         | Zero or more of the previous item     | `ab*c`     | "ac", "abc", "abbbbc"                      |
| `+`         | One or more of the previous item      | `ab+c`     | "abc", "abbc" — not "ac"                   |
| `{n}`       | Exactly n                             | `\d{4}`    | exactly 4 digits                           |
| `{n,}`      | n or more                             | `\d{4,}`   | 4 or more digits                           |
| `{n,m}`     | Between n and m                       | `\d{2,4}`  | 2, 3, or 4 digits                          |

#### Shorthand character classes

| Symbol | Means |
| --- | --- |
| `\d` | Any digit (0-9) |
| `\D` | Any non-digit |
| `\w` | Any "word" character (letters, digits, underscore) |
| `\W` | Any non-word character |
| `\s` | Any whitespace (space, tab) |
| `\S` | Any non-whitespace |

#### Escaping special characters

The characters `. ^ $ * + ? ( ) [ ] { } | \` all have special meaning
above — to match one of them *literally*, put a backslash in front of it:
`\.` matches a literal period, `\$` matches a literal dollar sign, `\(`
matches a literal open parenthesis, and so on. Example: to filter for a
value containing a literal `$`, use `\$`, not a bare `$` (which means
"end of value" and would silently match nothing, or something you didn't
intend).

#### Case sensitivity — the one real gotcha

Work around the case-sensitivity difference noted above by spelling out
both cases directly in the pattern:
- A single letter: `[Cc]losed` matches "closed" or "Closed".
- A whole alternation: `(closed|Closed|CLOSED)`.

#### Practical patterns for this app

- **Match one of several exact values** — an OR the Filters dialog can't
  otherwise express, since every condition is ANDed (see "Filters"
  above): `^(Appointment|Occasion|Holiday)$` matches only those three
  exact values, not anything that merely contains one of those words.
- **A full "not any of these" that Not equals alone can't do** (Not
  equals handles a single excluded value; for several, or "doesn't
  contain," reach for Regex instead): `^(?!closed$).*$` — a negative
  lookahead. `(?!...)` means "the following pattern must NOT match
  starting here"; `.*$` after it means "then match anything to the end
  of the value."
- **"Does not contain" any of several words, anywhere in the value**:
  `^(?!.*(spam|draft)).*$` — excludes anything containing "spam" or
  "draft" anywhere, not just at the very start.
- **Starts with one of several prefixes**: `^(INV|PO)-` matches
  "INV-1001" or "PO-2200".
- **A value that's purely numeric**: `^\d+$`.
- **A phone-number-shaped value**: `^\d{3}-\d{3}-\d{4}$` matches
  "555-123-4567".

#### Testing a pattern before you commit to it

An invalid or mistyped pattern fails **silently** in this app — it just
matches nothing, no error shown, so a filter that unexpectedly comes up
empty is worth double-checking this way before assuming the data is
wrong. Paste the pattern into a tester like regex101.com and pick the
"JavaScript" flavor there — Dart's regex engine (what this app actually
runs on) follows the same syntax, so a pattern that behaves correctly
there will behave the same way here.

### Keyboard shortcuts (Windows)

The Grid's own list below is entirely the underlying grid library's
built-in shortcuts, working exactly as they always have — nothing
app-specific. The form is just an ordinary set of text fields (Tab moves
between them, standard text-editing shortcuts work within one), with two
real exceptions noted below.

**Enter inserts a line break in a multi-line text field** (Note,
Description, any plain text field), on both platforms. (A field with a
dropdown-style autocomplete box, for a short recurring value rather than
notes, stays single-line on purpose: Enter there accepts the highlighted
suggestion, as in the Grid. Date/Date & time/Whole number/Decimal number
fields are also single-line; see "Field formats" below.)

**In the Grid:**

| Key | Action |
|---|---|
| Arrow keys | Move the selected cell |
| Shift+Arrow | Extend the selection |
| Tab / Shift+Tab | Next/previous cell |
| Enter | Confirm an edit, or move down |
| Escape | Cancel an edit |
| F2 | Start editing the selected cell |
| F3 | Jump to that column's filter |
| F4 | Toggle sort on that column |
| Home / End | Jump to the first/last column in the row |
| Ctrl+Home / Ctrl+End | Jump to the first/last cell in the grid |
| Shift+Home/End (+Ctrl) | Extend the selection to that edge |
| Page Up / Page Down | Move a page up/down |
| Ctrl+C | Copy the selected cell(s) |
| Ctrl+V | Paste into the selected cell(s) |
| Ctrl+A | Select all |

**In the Add/Edit form:** the type-ahead suggestion box on a text field
with autocomplete (see "Field formats" below) supports Arrow keys/Enter/
Tab/Escape to highlight and pick a suggestion — this does *not* work
the same way for the equivalent inline editor in the Grid (a known
library limitation, not something this app controls).

## Field formats

Set when adding a field (Settings → Add a field) or changing one
(Manage fields). Every field is physically `TEXT`; format is a
presentation choice, not a storage type, so changing it later never
requires a data migration.

| Format                             | Notes                                                                                                                                                                                                                                                                                          |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Text                               | Plain text. Column-value autocomplete offers previously-used values in the same column as you type.                                                                                                                                                                                            |
| Whole number / Decimal number      | Decimal number has an optional "Decimal places" setting.                                                                                                                                                                                                                                       |
| Yes/No                             | Checkbox in grid and form.                                                                                                                                                                                                                                                                     |
| Date                               |                                                                                                                                                                                                                                                                                                |
| Time (24-hour)                     | Plain `HH:MM`, no AM/PM ever — a 24-hour picker in the form (a clock icon), plain editable text in the grid. Typed values like `9:5` are zero-padded to `09:05` automatically.                                                                                                                 |
| Date / Date & time                 | Calendar/time picker, plus a "Now"/"Today" button on the form for the common case of just stamping the current moment.                                                                                                                                                                         |
| Choose one (dropdown lookup)       | Points at another table's rows — pick the target table, the field to display, and what happens on delete (Block / Cascade / Ignore).                                                                                                                                                           |
| Fixed list of options              | A small hardcoded list you define inline (e.g. Low/Medium/High) — no linked table.                                                                                                                                                                                                             |
| Link to record(s) in another table | Links one or many rows in another table. Same Block/Cascade/Ignore choice as above. Shows as a link icon + picker in the grid, a dropdown/checkbox list in the form.                                                                                                                           |
| Show a value from a linked record  | Read-only. Pick which linked-record field to pull a value from.                                                                                                                                                                                                                                |
| Calculate from linked records      | Read-only. Sum/Average/Min/Max/Count over a linked-record field.                                                                                                                                                                                                                               |
| Currency / Percentage              | Currency has a symbol + decimal places setting. Percentage stores as a fraction (0.15) but displays/types as a whole number (15).                                                                                                                                                              |
| Rating                             | Tappable stars, grid and form. Configurable max star count.                                                                                                                                                                                                                                    |
| Link (URL)                         | Renders as a clickable link.                                                                                                                                                                                                                                                                   |
| Link to a file                     | Form only — Browse/Open buttons; stores a plain path. "Open" hands it to the OS default handler, so a `C:\...` path opens in whatever app owns that file type (Excel, a PDF viewer, your default browser, etc.) and a custom URI scheme like `obsidian://open?...` opens directly in that app. |
| Image                              | Camera/gallery capture (Android) or drag-and-drop/browse (Windows); shows a thumbnail preview. Syncs differently from every other field — see "Sync and the hub → Image fields" below.                                                                                                         |
| Color                              | Hex string with a swatch + picker, grid and form.                                                                                                                                                                                                                                              |
| Barcode / QR code                  | Plain text field; Android form view adds a camera-scan button (no scan affordance on Windows or in the grid).                                                                                                                                                                                  |
| Calculated (formula)               | Read-only. A small expression language — see below.                                                                                                                                                                                                                                            |
| Button (runs a script)             | A real, clickable button in both the form and the grid (centered in the cell). Runs its bound script on tap — see "Scripts and events."                                                                                                                                                        |
| Geo Location                       | Not a real format itself — picking it adds 4 ordinary Decimal fields (Latitude, Longitude, Altitude, Accuracy) to the table at once. See "Location capture" below.                                                                                                                             |

**Default values:** every writable format (all but the read-only ones —
Show/Calculate-from-linked-records, Calculated, Button) can have a
default value, set when adding the field and editable later via Manage
Fields. A required field without a default can't be added.

**Carry value forward when copying:** every field except the read-only
ones and Button (Add field / Edit field) has this checkbox, on by
default. It controls whether the field's value is copied when a record is
duplicated:

- The grid's **Copy** button — an unticked field starts at its default
  value (or empty) in the new record.
- A script that duplicates a record with `record.fields()` (such as the
  "Next" button under "Advancing a recurring record by hand") — unticked
  fields are left out of the returned object, so the new row starts them
  empty (or at their default). No change to the script is needed.
  `record.fields({all: true})` returns every field regardless.

Untick it for values that should start fresh each time: a Timer's total, a
status, a "done" checkbox. A Timer's hidden "timer started" companion field
follows whatever its Timer field is set to. Changing the setting only
affects copies made afterward; it never changes existing records.

**Save as soon as this changes:** dropdown and Yes/No fields (Add field /
Edit field) have this checkbox, off by default. When it's on, picking a new
value in the form saves the record straight away, so the field's
**Field changed** scripts run without pressing Save. (In the grid every edit
already saves at once.) If a required field is still empty, nothing is saved
until you fill it in and press Save. Together with `closeForm()` it turns a
several-step routine into one pick. For example, on an Agenda table, tick it
on Status and bind a **Field changed** script to Status that creates the next
occurrence when Status becomes *closed* and then calls `closeForm()`: setting
Status to *closed* in the form saves, creates the next occurrence and closes
the form.

**Typing directly into a Date/Date & time/Whole number/Decimal number
field on the form is checked, live and at Save.** These four are kept
single-line (Enter does nothing special, unlike a plain text field) and
only accept the characters that value could ever legitimately contain —
digits, `-`, `:`, and a space for date/dateTime; digits and `-` for a
whole number; digits, `-`, and `.` for a decimal — so something like a
letter is simply never typed into one of these fields at all, whether
typed directly or pasted. A value that's typeable but still not
genuinely valid (a `dateTime` missing its leading zero, e.g. `2026-09-16
7:00` instead of `07:00`) shows a red error message under the field
once you've touched it, and **Save shows a message naming every
currently-invalid field** rather than silently doing nothing — helpful
on a long form where the field itself might already be scrolled out of
view. The date/time picker icons always write a correctly-formatted
value, so this only ever matters when typing one by hand.

**Formulas** support `+ - * /`, string concatenation (`||`), comparisons
(`= != < <= > >=`), parentheses, and the functions `ROUND`, `IF`, `ABS`,
`COALESCE`, `MIN`, `MAX`, `WEEKDAY`, `ELAPSED`. Reference other fields with
`{field_name}` (the physical field name, not the display label — check
Manage Fields if unsure). Example: `IF({qty} = 0, 0, ROUND({total} /
{qty}, 2))`.

`WEEKDAY({field})` returns the day-of-week name for a date/dateTime
field — `"Mon"` by default, or the full name with a second argument:
`WEEKDAY({field}, 'dddd')` returns `"Monday"`. Works on either a
date-only or dateTime field's value. Yields blank for a missing or
unparseable value, same as every other formula function.

`ELAPSED({start}, {end}, 'minutes')` returns the time from one
date/dateTime to another, as a number (`end` minus `start`). The unit is
optional and can be `'seconds'`, `'minutes'` (the default), `'hours'` or
`'days'`. Blank if either date is missing, so a task with no end yet just
shows nothing. Negative if the end is earlier than the start. Set the
formula's result type to Number and use its decimal-places option to
control display (e.g. 2 for hours). **Simple task timer:** add a Start and
an End dateTime field plus an `ELAPSED` formula field, then use each
dateTime field's "Now" button to stamp the start and end times.

### Location capture

A table with a Latitude/Longitude/Altitude/Accuracy field group (see
"Geo Location" above) shows a **Capture current location** button on its
form, right after those four fields. Tapping it (Android only — the
button is visible but disabled on Windows, no GPS hardware) fills all
four from a live GPS reading. If the table also has a field literally
named **Map Location** (a plain multi-line text field you add yourself),
the same tap also reverse-geocodes into it as a short street/city/state/
zip block — skipped silently if that field doesn't exist.

The four Latitude/Longitude/Altitude/Accuracy fields and the button are
matched purely by field name — rename one and the button stops
appearing until the name matches again.

## Views

- **Grid** always exists, first in the view switcher, never something
  you create.
- **List**: groups rows by one field, two-level sort, optional extra
  line under each entry, expand/collapse groups. **"Group by date only"**
  (in Configure view, shown only when grouping is on and the primary
  field is a Date & time field) groups rows by calendar date instead of
  the exact timestamp — otherwise every row (down to the second) would
  get its own group. Rows within a date group still show their own full
  date+time and stay sorted by it, so time-of-day ordering falls out
  automatically, no secondary field needed.
- **Kanban**: one fixed-list *or* dropdown-lookup field becomes the board
  columns; drag cards between columns to change that field. A blank or
  unrecognized value gets its own column rather than being hidden.
- **List and Kanban views can each have their own Filter, too** — open
  "Configure view" (the tune icon) and, once that table has at least one
  saved **Filter Set**, a **Filter** dropdown appears alongside the
  other settings: **None** (the default, every row) or one of that
  table's Filter Sets. Unlike Calendar's Filter picker (per-device, see
  below), a List/Kanban view's Filter choice is baked into that view
  itself and syncs to every device — so an "Active Items" List view and
  a separate "All Items" List view on the same table can each carry
  their own filter and both show up identically everywhere.
- **Calendar**: a separate top-level nav item (not per-table) — pick
  which tables contribute via its own "Lists" checklist, Day/Week/Month.
  A table needs a date/date&time field to be eligible; pick which
  field(s) via Manage Tables' calendar-field setting. The Lists panel
  stays open while you check/uncheck several tables and pick filters in
  one sitting — it only closes on **Done** (or the usual tap-outside/back
  dismissal), not after every single change. Any checked table that has
  at least one saved **Filter Set** (see "Tables and records" above)
  also shows a **Filter** dropdown right below it — **None** (show every
  row, the default) or one of that table's saved Filter Sets, applied
  the same way it would filter the Grid.
- Manage views (icon on the view switcher bar): reorder, rename,
  soft-delete/restore a table's own List/Kanban views.
- **Right-click (Windows) or long-press (Android) a view button or a
  Filter Set button** (in the view switcher bar, not the "Grid" chip
  itself) opens a **Rename**/**Delete** menu — a quick alternative to
  opening Manage Views for a single rename or delete. Applies to List/
  Kanban views and to Filter Set buttons alike.
- **The view switcher bar (Grid/List/Kanban/Filter Set buttons) shows a
  draggable scrollbar whenever it has more buttons than fit** — on
  Windows this is the only way to reach the overflow buttons with a
  mouse without resizing the window (a plain click-drag on the row
  itself doesn't scroll it, a Flutter/Windows quirk); on Android, the
  normal touch-swipe still works too.

## Recurring reminders

Any table with all four of these fields — matched purely by their
display name, the same "eligibility by name" convention Geo Location
uses — automatically gets real recurring notifications, no setup screen
involved:

- **Start** (Date & time) — the anchor the recurrence is computed from.
- **Timeframe** — a dropdown lookup or fixed list whose value is one of
  `Hourly` / `Daily` / `Weekly` / `Monthly` / `Yearly` / `Once`
  (case-insensitive).
- **When** — meaningful for Daily/Weekly/Monthly/Yearly; the form shows a
  contextual picker. Every one of the four includes a **"Repeat
  every"** dropdown (1-30) for entering an interval — "every 2 days,"
  "every 2 weeks," "every 3 months," "every 2 years" — on top of
  whichever pattern that Timeframe also needs: Weekly additionally needs
  a weekday; Monthly additionally needs day-of-month, last day of the
  month, or a weekday position like "2nd Tuesday"; Yearly needs nothing
  further. Leaving "Repeat every" at its default (1) behaves exactly as
  before this dropdown existed — every day/week/month/year, no gap.
  **To enter a biweekly task** (e.g. "every other Friday"): set
  Timeframe to Weekly, "Repeat every" to **2 weeks**, and Weekday to
  Friday. Ignored entirely for Hourly/Once.
- **Notify** (Yes/No) — a reminder only ever fires for a row where this
  is on.

Two more fields are optional, and only meaningful together:

- **Remind** (Whole number) — how long before the computed occurrence to
  fire. Blank or 0 means "fire exactly at the occurrence."
- **Remind Unit** — Minute(s) / Hour(s) / Day(s) / Month(s) / Year(s).
  Minute/Hour/Day convert exactly; **Month/Year subtract real calendar
  units** from the occurrence rather than an approximated fixed-day
  count (e.g. "1 Month before March 15" lands on February 15, not "30
  days before") — so a birthday reminder set to "1 Year before" lands
  correctly every time, leap years included. A table with no Remind Unit
  field (or a row that hasn't picked one yet) reads **Remind** as plain
  minutes, unchanged from before this field existed.

The notification itself names the row by its own first real field (e.g.
"Appointments: Dentist"), never a raw id. If a device was off long
enough to miss more than one occurrence, it catches up to the current
one rather than chain-firing through everything it missed. Firing rides
the exact same background mechanism scheduled scripts use — see "Scripts
and events → Background firing setup" below for the one-time per-device
setup this needs.

### Advancing a recurring record by hand ("Next" button)

**Choosing what carries forward.** Every field (Add field / Edit field)
has a **Carry value forward when copying** checkbox, on by default. Untick
it for things that should start fresh each time — a Timer's total, a
status, a completed flag. Unticked fields start empty (or at their default
value) in the Copy button's new record and in the script below, since
`record.fields()` leaves them out. Use `record.fields({all: true})` if a
script really needs every field.

The automatic reminder above always keeps working from the *same* row —
it never creates a new record for the next occurrence, so there's no
built-in history of past occurrences. For a table where you want each
occurrence to be its own real, permanent record (so you can see "this
fired on this date" later, or edit one occurrence without touching future
ones), add a **Button (runs a script)** field and bind a script like this
to it (see "Scripts and events" below for `record.fields()`/
`record.nextOccurrence()`):

```javascript
var next = record.nextOccurrence('start', 'timeframe', 'when_2', 'end_2');

if (next === null) {
  notify('No further occurrences for "' + record.get('description') + '".');
} else {
  var existing = table('Appointments').find({
    description: record.get('description'),
    start: next.start
  });

  if (existing.length > 0) {
    notify('Already exists: "' + record.get('description') + '" on ' + next.start + '. Delete it first if you want to recreate it.');
  } else {
    var noneStatus = table('status').find({status: 'none'});

    var copy = record.fields();
    delete copy.id;
    copy.start = next.start;
    copy.end_2 = next.end;
    copy.status = noneStatus.length > 0 ? noneStatus[0].id : null;

    table('Appointments').create(copy);
    notify('Created next occurrence: ' + next.start);
  }
}
```

This example is for an *Appointments* table with fields Description,
Start, Timeframe, When, End and Status, plus a *Status* table with a
"none" row. Replace the table and field names with your own, using each
field's **physical** name (Manage Fields shows it). A name that is also a
database keyword gets a suffix, which is why *When* and *End* appear here
as `when_2` and `end_2`: check yours. Pressing the button copies the record into a
brand-new row with Start (and End, if the table has one) advanced by one
real recurrence step — using the exact same Weekly/Monthly/Yearly rule
described above, not an approximation — and resets its Status to "none"
so a fresh occurrence doesn't inherit whatever state the last one ended
up in. **Checks first whether that occurrence already exists** (matching
on Activity + the new Start) and refuses to create a duplicate if so —
just a notification telling you to delete the existing one first if you
really want to redo it. **This is entirely manual — there's no
auto-advance-on-fire**, and no interactive "are you sure?" prompt either
(scripts can't pause and wait for a button tap mid-run) — the duplicate
check is a silent, automatic abort instead. The original row is left
completely untouched either way; managing old rows (deleting them, or
keeping them as a permanent record) is up to you. This runs independently
of the automatic reminder engine above — both can be used on the same
table at once if you want. The new row shows up in the Grid immediately —
no need to leave and come back to the table.

### Timer field (Start / Stop, running total)

For "how long did I spend on this," across any number of separate sessions (10 minutes now, 20 later, total 30). Add a field with the format **Timer (Start/Stop)** — that's all. It keeps a running total on the one record (no per-session history).

- **In the form:** the field shows the total in decimal minutes ("1.1 min") and a **Start/Stop** button. While running it shows the live elapsed time, refreshed every 30 seconds. Save a new record before starting its timer.
- **In the grid:** the cell shows the total and a play/stop button. A timer keeps running while the app is closed, because only the start time is stored; stopping adds the elapsed time to the total.
- **Stored as minutes**, so formulas, footer sums and rollups work on it like any number.
- **A hidden companion field** ("<name> (timer started)") is created automatically to remember when a running timer started. It never appears in the form, grid or views; Manage Fields still lists it — leave it alone, and don't delete it or the timer stops working.
- The total can't be typed over; only Start/Stop and **Reset** change it.
- **Reset to zero:** in the form, the circular-arrow button beside Start/Stop sets the total back to 0 and stops the timer if it is running (it asks you to confirm). It works on a saved record only, and there is no reset button in the grid — open the record's form. To have a copied record or the "Next" button start a timer at zero automatically, untick **Carry value forward when copying** on the field.
- An existing field can't be changed *into* a Timer (it needs its companion), so add a new Timer field instead.

#### Older way: Start/Stop buttons and scripts

Timers built this way keep working exactly as before; the Timer field above replaces them for new tables.

##### Timing work on a record (Start / Stop buttons, running total)

For "how long did I spend on this," across any number of separate sessions
(10 minutes now, 20 later, total 30). It keeps a running total on the one
record — no per-session history. Add four fields to the table:

| Display name | Format | Notes |
|---|---|---|
| Timer Started | Date & time | Empty means the timer isn't running |
| Time Spent | Decimal, 2 places | Running total, in minutes |
| Start Timer | Button (runs a script) | Label it "Start" |
| Stop Timer | Button (runs a script) | Label it "Stop" |

Then create these two scripts (**Scripts** in the sidebar) and bind each to
`button_clicked` on its button field (Manage Events). The script uses the
fields' physical names, `timer_started` and `time_spent` — check Manage
Fields if yours came out different (e.g. with a `_2` suffix).

Start:

```javascript
if (record.get('timer_started')) {
  notify('Timer already running since ' + record.get('timer_started') + '.');
} else {
  record.set('timer_started', localTime.iso());
  record.save();
  notify('Timer started.');
}
```

Stop:

```javascript
var started = record.get('timer_started');
if (!started) {
  notify('Timer is not running.');
} else {
  var t0 = new Date(String(started).replace(' ', 'T')).getTime();
  var t1 = new Date(localTime.iso().replace(' ', 'T')).getTime();
  var mins = (t1 - t0) / 60000;
  var total = (Number(record.get('time_spent')) || 0) + mins;
  record.set('time_spent', Math.round(total * 100) / 100);
  record.set('timer_started', '');
  record.save();
  notify('Session ' + (Math.round(mins * 10) / 10) + ' min. Total ' + record.get('time_spent') + ' min.');
}
```

Works from the Grid button or from inside the record's form. In the form,
the field values update the moment the script finishes, and they're already
saved — you can leave the form without pressing Save (other edits you made
in the same visit still need Save). Notes: a session that spans a daylight
saving change is off by an hour; if you forget to press Stop, the timer
keeps counting from Timer Started until you do (edit Timer Started by hand
to correct it); saving the form mid-timer drops the seconds from Timer
Started (minute precision only). To show hours, add a formula field
`ROUND({time_spent} / 60, 2)`. For a *single* start and end with no
accumulation, the `ELAPSED` formula function (see "Formulas") is simpler.

## Scripts and events

Small JavaScript snippets, run through an embedded engine, triggered by
something happening in the app.

### The JavaScript engine itself

Scripts run on QuickJS — a real, mostly-standard JavaScript engine, not a
small custom expression language. Ordinary JS builtins work as documented
on MDN: `Math`, `JSON`, `Date`, `String`/`Array`/`Object` methods, regular
expressions, `for`/`if`/functions/closures, etc. For anything that's
plain JavaScript rather than specific to this app, use MDN's reference:
<https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference>.

Everything below (`record`, `table()`, `notify()`, `navigate`) is this
app's own addition on top of that engine — it's not standard JavaScript
and won't appear in MDN or any general JS reference. It's also the
*entire* API surface this app exposes: there's no `fetch`, no file
access, no `console.log`, no way to call another script. Scripts run with
a fixed 5-second timeout (not configurable) and can't run anything
async — no `setTimeout`, no `Promise`-based work; everything below is
synchronous.

### What a script can do

```javascript
// The record this script is bound to (form/data events only -- null for
// a table-level button click with no row, or a scheduled/app_launch script).
record.get('field_name')        // read a field (physical name, not the display label)
record.set('field_name', value) // stage a change
record.save()                   // write staged changes for real
record.delete()                 // soft-delete this record
record.fields()                 // fields to carry into a copy, as a plain object (skips fields with "Carry value forward when copying" unchecked; id included)
record.fields({all: true})      // every field, including those not carried forward
record.nextOccurrence('start_field', 'timeframe_field', 'when_field', 'end_field')
  // the same Weekly/Monthly/Yearly recurrence math "Recurring reminders" uses, computed for
  // you: returns {start, end} for this record's next occurrence, or null if there isn't one
  // (e.g. a "Once" timeframe already past its single occurrence). end_field is optional --
  // pass it only if the table has an End field, and it's shifted by the same amount as
  // start so the duration between them stays the same. See "Recurring reminders -> Advancing
  // a recurring record by hand" above for the full pattern this is meant for.

// Any table, by its display name (as shown in the sidebar) or physical name.
table('Table Name').all()              // every live row
table('Table Name').find({field: v})   // rows matching an exact-match filter
table('Table Name').create({field: v}) // insert a new row (applied after the script finishes)

notify('message')   // SnackBar (foreground) or a real OS notification (background/scheduled)

navigate.to('Table Name')     // open a table's list
navigate.toRecord(record)     // open a specific record's form
closeForm()                   // close the form this script was started from, once it finishes (nothing in the grid)

deviceId()        // the real device name this script is running on right now (e.g. "OFFICE-PC")
localTime()       // the device's real local time, 12-hour display ("2:53:03 PM")
localTime.iso()   // the same moment, "YYYY-MM-DD HH:MM:SS"

readFileFirstLine('C:\\some\\path.txt')          // open a file, read its first line, close it, return the line
readFileLines('C:\\some\\path.txt', 5)           // read up to 5 lines from the start, as an array
writeFile('C:\\some\\path.txt', 'line one\nline two')   // overwrite a file's entire contents in one shot
```

All three attempt exactly the path given, on whichever device the script
is running on — no restriction of any kind; the real OS file permissions
are the only gate, same as any other program on that device.
`readFileFirstLine(path)` returns the file's first line (no trailing
newline). `readFileLines(path, n)` returns up to `n` lines as an array
(fewer if the file is shorter); `n` left at `0` or negative means "every
line in the file." `writeFile(path, text)` always overwrites the file's
entire contents in one shot (never appends) — `text` is written exactly
as given, as plain UTF-8; the function has no opinion on what the text
represents (plain words, hex, base64, anything else), that's entirely up
to the script. On success `writeFile` returns nothing meaningful (comes
back as `undefined` — check with `== null` or plain falsiness, not
`=== null`):
```javascript
var result = writeFile(path, text);
if (result) {
  // failed -- result is the real <<...>> error string (a non-empty
  // string is truthy in JS)
} else {
  // succeeded -- result was undefined (falsy), no explicit == null needed
}
```
"Falsy"/"falsiness" is JavaScript's own built-in true/false conversion
for a bare value used directly in a condition (`if (value)`): `false`,
`0`, `""`, `null`, `undefined`, and `NaN` all count as false there;
every other value (including any non-empty string) counts as true.

On any failure — missing file, permission denied, path is a
folder, a missing parent folder for a write, anything else — all three
functions return the real underlying error message, wrapped in `<<...>>`
(e.g. `<<PathNotFoundException: ...>>`), verbatim, never a canned generic
message. Check for an error with `result.startsWith('<<')` rather than
`try`/`catch`. An empty file returns `''`/`[]` respectively for the two
read functions, not an error — and writing an empty string is a valid
write, not an error either.

Want to add to a file instead of overwriting it? There's no separate
append function — read the file's lines with `readFileLines`, push your
new line(s) onto that array in the script, then `writeFile` the whole
thing back (joined with `\n`).

**Never use `new Date()`/`Date.now()` to find out what time it is right
now.** QuickJS's built-in `Date` has no real timezone data — it always
reports UTC and labels it as if it were local, so a script's own idea of
"the current time" can be off by several hours depending on your
timezone. Use `localTime()`/`localTime.iso()` instead — those are
computed by the app itself, which does know the device's real timezone.
(`Date` is still fine for pure date *math* that doesn't care what "now"
actually is — adding days to a timestamp you already have, parsing a
stored date string, etc.)

`deviceId()` is what lets one script be shared across several
per-device scheduled bindings instead of needing a near-duplicate copy
of the same script for each device — e.g.
`notify('Fired on ' + deviceId() + ' at ' + localTime())`.

A script that hangs is abandoned after the 5-second timeout, not the
whole app. Writes made via `record.save()`/`table().create()` only
actually happen once the script finishes without error.

### Binding a script to something

- **Scripts** (nav sidebar): create/edit/delete scripts. Scripts and
  their event bindings are shared across devices, not per-device.
- **Manage events** (Settings): per-table bindings — pick a table, then
  an event: `record_created`, `record_updated`, `record_saved`,
  `record_deleted`, `form_opened`, `form_closed`, `field_changed` (pick
  the field), `button_clicked` (pick the button field).
- **Scheduled events** (Settings): global (not per-table) bindings —
  `app_launch` (fires every real app open), or a repeating schedule:
  "Every [N] [minutes/hours/days/weeks]" (5-minute minimum), optionally
  anchored to a specific starting date/time (e.g. "every day starting at
  8:00am" — without an anchor, the interval just counts from whenever the
  binding was created/last ran).
- **Every scheduled binding has its own device checklist** — "All" plus
  one checkbox per device that's ever synced to this app. **A binding
  with no device checked is real but does nothing, on any device** — it
  never defaults to "runs everywhere." This is deliberate: without it, a
  script that writes data would run once per connected device instead of
  once, total. "All" is just a shortcut for checking every box, not a
  separate stored option.
- **If an anchored schedule falls badly behind** (the device was off, the
  app was force-stopped for a long stretch, etc.), it does **not**
  chain-fire through every missed occurrence when it catches up — it
  jumps straight to the current slot, and you get a real notification
  telling you it skipped ahead. Use `deviceId()`/`localTime()` (see
  above) if you need to know exactly when a script actually ran.

### When each event fires

| Event | Fires when | Notes |
|---|---|---|
| `form_opened` | The instant a record's Add or Edit form opens. | Every time, before you've touched anything. |
| `form_closed` | The form is torn down. | Whether you saved, cancelled, or just backed out — Add or Edit alike. |
| `record_created` | A brand-new record finishes being inserted. | Add flow only — never fires for editing an existing record. |
| `record_updated` | An existing record is saved. | Fires from the Edit form's Save button *and* from a Grid inline cell edit. Fires once per save, even if nothing actually changed. |
| `field_changed` | One specific field's value changes on save. | Pick the field when you bind it — each field needs its own binding. **Edit form:** only fires for fields that genuinely differ from their value before the save. **Grid inline cell edit:** fires unconditionally for whichever column you just edited, even if you re-entered the same value. Never fires for a brand-new record (Add) — there's no "before" to compare against. |
| `record_saved` | Any successful save finishes. | Fires after `record_created` or `record_updated`, whichever applies — the one event that always fires on a successful save, Add or Edit, form or Grid. |
| `record_deleted` | A record is deleted from the Grid. | Fires after the delete has actually happened — a script's own `table().find()` against this table will already show the record gone. |
| `button_clicked` | You tap a "runs a script" button field. | No Save needed. In the form, any unsaved changes are saved first (with the usual check for required fields), so the script sees what is on screen; on a new record the tap creates the record first. If a required field is empty, the script doesn't run. |
| `app_launch` (Scheduled events) | Every real app open. | Not per-table — bound globally under Scheduled events, not Manage events. |
| A repeating schedule (Scheduled events) | The configured interval elapses. | "Every N minutes/hours/days/weeks," optionally anchored to a start time — see below. |

**Order matters when several fire from one action.** Saving an edit to an
existing record fires `record_updated`, then `field_changed` once per
field that actually changed (in field order), then `record_saved`. Saving
a brand-new record fires `record_created` then `record_saved` — no
`field_changed` at all. A Grid inline cell edit fires the same
`record_updated` → `field_changed` → `record_saved` sequence as an
edit-form save, just for the one column you edited, and without checking
whether the value actually changed.

**There's no event for "a field just changed while the form is still
open, before Save."** `field_changed` only exists once a save has
actually committed the new value — reacting the instant a dropdown/value
is picked, before Save, isn't possible today except via a button field
you tap yourself.

### Background firing setup (one-time, per device)

- **Android**: scheduled scripts fire on an exact, self-rescheduling
  alarm — to the second, not "checked periodically." The one-time
  `SCHEDULE_EXACT_ALARM` permission this needs is requested automatically
  on first launch; on most devices it's silently already granted and
  nothing appears, but if a system "Alarms & reminders" settings screen
  does pop up, allow it. (A small alarm-clock icon is *supposed* to sit
  in the status bar the whole time a scheduled event is armed on this
  device — some Android skins, ColorOS included, hide that icon; it's
  cosmetic and doesn't mean anything is wrong.)
- **Windows**: **Settings → Background processes → Run scheduled events
  while Secluse is closed.** Turning it on creates a Windows scheduled task
  (for your user only, no admin needed) that checks every minute; turning it
  off removes it. If Secluse is moved or updated into another folder, it
  points the task at the new copy by itself the next time it opens (or shows
  **Fix**). Windows has no equivalent of Android's exact-alarm mechanism, so
  a Windows-targeted binding can land up to about a minute late, not
  to-the-second.
- **Alerts when it goes wrong:** if you use a Secluse Hub, it watches every
  device's scheduled checks (their status syncs to the hub) and shows a
  Windows notification when a device's checks fail twice or more in a row,
  naming the device and the error. See the Hub's **Alerts** card. Without a
  hub, check **Background processes** now and then.

### Checking background-check health

**Background processes** (Settings) shows every synced device's own
recent scheduled-check history — last attempt, last success, how many
bindings it applied last pass, and, if it's failing, the error and how
many times in a row. This is the same underlying data the Secluse Hub's
alerts use, so the screen and the notification can never silently
disagree with each other. "0 bindings applied" is normal — it just means
nothing was due that particular check.

**What it's actually for:** this is the historical/diagnostic view for
the machinery in "Background firing setup" above — it doesn't fire
scripts itself, it just shows whether the thing that does is actually
healthy, since nobody reliably thinks to check that on a normal day. A
background task that fails quietly would otherwise go unnoticed; this
screen (and the Hub's alerts) makes it visible.

**A device shows one of three states, not two:**
- **Healthy** (green check) — recently ran, succeeded.
- **Failing/stale** (red) — recently ran and errored repeatedly, *or*
  genuinely stopped running while something was still supposed to be
  firing on it.
- **Idle** — this device currently has **no** active `schedule_interval`
  binding targeting it, so there's nothing to check and no reason for
  this to be running at all. On Android specifically, the check is only
  ever invoked by an exact alarm firing, and no alarm is armed unless a
  binding actively targets that device — so a device with nothing
  scheduled will show old/frozen history forever, and that's correct, not
  a failure. This state exists specifically so deleting a scheduled
  binding (e.g. after testing one) doesn't make that device look broken
  afterward.

A low-frequency (every 12 hours) safety-net check also runs on Android
regardless of the exact alarm above — it exists purely to notice and
recover if the main alarm chain ever silently breaks (a missed reboot
re-registration, an aggressive OEM battery restriction, etc.), not as
the normal way scheduled scripts fire. It only re-arms the next alarm; it
never itself counts as a "check ran" for the Healthy/Failing/Idle states
above.

## Schema engine (Settings)

- **New table**: name, optional fields up front (including a field
  linking to an already-existing table, with the same target-table/
  on-delete/display-field choices Add Field offers — only a table
  that doesn't exist yet can't be linked to, for the obvious reason),
  or start from a built-in/saved template.
- **Add a field**: add one field to an existing table.
- **Manage fields** / **Manage tables**: rename, reorder, edit format,
  soft-delete (recoverable) and — once a soft-deleted item has had time
  to sync to every device — permanently delete (irreversible; the button
  stays disabled until that sync is confirmed).
- **Manage tables** also has **Save as Template** per table (captures its
  current field list), the calendar-field setting, and **Sort by** — pick
  a field whose value determines this table's own row order wherever it's
  used as a dropdown-lookup/linked-record target (e.g. a "Position"
  field), instead of the default alphabetical-by-display-value order.
  Leave unset for the default. Numeric fields sort as real numbers here
  (1, 2, ... 10, 11), not alphabetically as text.
- **Table icon**: set from New Table (a built-in icon only — the table
  doesn't exist yet to attach an uploaded image to) or from Manage
  Tables' own editor (either a built-in icon, or **Upload image** — a
  custom picture, camera/gallery on Android, Browse on Windows). "Remove
  icon" clears it back to the plain default. Shown wherever the table
  appears in nav — see "Getting around" above. A custom image icon syncs
  across devices the same lazy way an Image field's picture does (see
  "Sync and the hub → Image fields" below): the choice of icon shows up
  instantly everywhere, but the actual picture is pulled down by each
  device the first time it needs to show it, not pushed out the moment
  you upload it.

## Import, export, backup

- **Import from CSV** (per-table toolbar icon): import rows into the
  current table, or create a brand-new table from a CSV's headers.
- **Export to CSV** (per-table toolbar icon): exports exactly what the
  grid currently shows — active filter/sort respected, display values
  (not raw ids), hidden columns skipped.
- **Backup Database** (Settings): saves a complete, self-contained copy
  of the database to a folder you pick, named
  `secluse_db_backup_YYYY-MM-DD.db`. It is a plain SQLite file that any
  SQLite tool can open. To bring one back, see "Restoring from a backup
  file" below.
- **Automatic backups** (Settings → "Automatic backups"): once a day,
  while the app is open, the app saves a full copy of the database
  into a folder you choose **on that device**. If the app was closed on
  a given day, it takes that day's backup the next time you open it. Each
  file is named `secluse_db_backup_YYYY-MM-DD_HHMMSS.db`. The last **5**
  are kept (change it under "Keep the last…": 3, 5, 7, 10, 14 or 30);
  older ones are deleted automatically, and only files with that
  timestamped name are ever deleted — a backup you made by hand with
  "Backup Database" is never touched. **Back up now** takes one right
  away. Each backup is a complete copy, not an increment, so restoring
  only ever needs the newest one.
  - **Android folders:** Android only lets Secluse save into **Documents**,
    **Download**, or a folder inside one of them. If you pick somewhere else
    (the top of the phone's storage, Pictures, an old top-level folder),
    Secluse says so and offers **Use Documents/Secluse Backups** instead.
    The same applies to **Backup Database** and to **Back up this device
    first** when joining or repairing from a hub.
  - **Set-up is per device.** A device with no folder chosen shows a red
    "Backups are not set up on this device… unprotected" card and a
    "Set up" message at launch. If another device already covers your
    data (e.g. you back up on the main PC), turn on **"This device
    doesn't take backups"** on the others — that stops the warning.
  - The status card shows the folder, the last backup time, how many are
    kept and the oldest, and any error from the last attempt (for
    example, the folder was deleted or is unreachable).
  - To bring a backup back, see "Restoring from a backup file" below.

### Restoring from a backup file

**Settings → Restore → "Restore from a backup file…"** replaces everything
on **this device** with a backup file. It is a **rollback of everything**:
after the restore this device is at the backup's moment in time, and
anything added or changed since is gone from it.

**The rule that matters: restore the hub and every device from the *same*
file.** Each restore stamps the database with a number derived from the
file itself (the "Restore ID" shown after you confirm). The hub refuses to
sync with a device whose number differs from its own, so a device that was
restored from a different file, or not restored at all, can't push its
newer data back in and quietly undo the rollback. A device in that state
shows a blocking **"Restore required"** screen and syncs nothing until it
matches. Nothing on it is changed or deleted while it waits.

- **Choosing the file.** The app checks it first: it must be a real,
  undamaged Secluse database. It refuses your live database as its own
  backup, and a file that isn't a Secluse backup.
- **It takes effect the next time Secluse starts.** After you confirm,
  press **Close Secluse** (or close it yourself) and open it again. Until
  then nothing changes, so you can finish later, or use **Cancel the pending
  restore** in Settings.
- **A safety copy is always kept.** The data that was on the device before the
  restore is kept as `secluse.db.pre-restore` next to the database (one
  copy — the next restore replaces it).
- **Undo last restore…** (Settings, or the "Restore required" screen) swaps
  the safety copy back, exactly as it was, generation and all — the way out
  for a device you restored on its own. The data on it at that moment becomes
  the new safety copy, so an undo can itself be undone.
- **The search index rebuilds itself** after a restore (it is rebuilt from
  the restored data), so search may take a moment to catch up.
- **Restore the hub first, then the devices.** Use the Secluse Hub app's
  **Restore** card (see "The Secluse Hub app") to put the hub back from
  the file, then restore each device from that same file. A device restored
  on its own is locked out at "Restore required" until the hub matches; use
  **Undo last restore…** to get back.

## Search

**Search** (nav sidebar): full-text search across every table's plain
text fields (not linked/lookup/computed values). Results are grouped by
table with the match highlighted in a snippet — tap/click a result to
open that record's form directly.

The index itself is a background process, not something you manage: it
updates automatically the instant you add/edit/delete a record, needs no
manual rebuild, and is **per device** rather than synced — each device
builds its own copy independently (built once, in full, the first time
you launch the app; incremental after that). A table created on another
device shows up in *its* search results as soon as that table itself
syncs here (same as anywhere else in the app) — nothing extra to wait on.

## Settings

Settings is split into categories. On Windows they're listed down the left,
and the chosen one shows on the right. On Android the list is the first page:
tap a category to open it, and Back returns to the list. The **Search
settings** box at the top narrows the list as you type ("font", "backup",
"hub", "stripe"…).

| Category | What's in it |
|---|---|
| **General** | Health, the version, and Check for updates |
| **Appearance** | Theme, fonts, row heights, sidebar dividers, colors and row stripes (below) |
| **Tables and fields** | New table, Add a field, Manage fields, Manage tables |
| **Automation** | Manage events, Scheduled events, Background processes |
| **Hub and sync** | Connecting to a hub, and leaving or repairing |
| **Backup and restore** | Automatic backups, Restore, and a manual backup |
| **Maintenance** | Rebuild the search index, Data maintenance |

Elsewhere in this guide, "Settings → Automatic backups" and the like name the
setting itself; it's in the category above.

**Appearance:** theme preset, font family, font size (per device), font/background color
overrides (reset-to-theme available once set), grid row heights
(no-wrap/wrapped, per device), sidebar divider height/thickness (per
device — the bar separating your tables/groups from Search/Calendar/
Scripts/Settings below it, each with its own reset-to-default).

**Row colors**: alternating stripe colors, shared across devices, each
with its own on/off toggle and reset-to-default once overridden. Three
independent stripes:
- **Grid view** — the row background alternates.
- **List view entries** — alternates too, resetting at the start of
  every group when the view is grouped (so each group's own banding
  starts fresh rather than continuing the sequence from the group
  before it).
- **List view group headers** — a second, completely independent
  alternation from the entries above — headers alternate among
  themselves, entries alternate among themselves, with no relationship
  between the two.

Each of the three also has its own optional **font color**, right below
its background color once that stripe is turned on. Blank (the default)
leaves the ordinary font color untouched; set one if a chosen stripe
color is dark enough that the default text stops showing up against
it — it only recolors the text actually sitting on that stripe, not
every row/header.

## Health and troubleshooting

**Settings → Health** (the first entry in Settings) shows how this device
is doing, in plain words, with a fix beside anything wrong:

- **Sync:** working on its own, connected to the hub, or not reachable
  right now (with when it last connected). **Check the hub** asks the hub
  directly. If the hub no longer accepts this device, **Pair again…**.
- **Tables and fields:** "Up to date", or a change that couldn't be
  applied here (with the error). **Retry** runs it again; **Repair from the
  hub…** replaces this device's data with the hub's. Nothing retries by
  itself, so a problem stays visible until it is dealt with.
- **Database:** a quick integrity check of the database file. If it finds
  damage: **Repair from the hub…** or **Restore from a backup file…**.
- **Backups:** set up or not, the last backup and any failure.
- **Storage:** how big the database, search index and images are, and the
  data folder.

Secluse also runs the database check and looks for a stuck table/field
change every time it opens. It says nothing when all is well; otherwise a
message appears with **Details**, which opens Health.

**Diagnostics file:** when asking someone for help, **Save a diagnostics
file…** (bottom of Health) writes a plain-text file you can read first. It
holds the Health findings, the app version, table and record counts and
recent log lines, but no records. Your Windows user folder is replaced in
paths. Secluse never sends anything anywhere by itself.

**Versions and updates:** Health shows this app's version, its data format
and its sync protocol. Devices and the hub check each other's versions
when they connect:

- If they are too far apart, sync stops and Secluse says which one to update:
  **"Update Secluse on this device"** or **"Update the Secluse Hub"**. Everything
  on the device keeps working meanwhile, and sync resumes by itself once both
  match. Pairing also checks first, and refuses a hub it couldn't sync with.
- If this device's data was last used by a **newer** version of Secluse (for
  example after restoring a backup made on an updated PC), this older version
  won't open it, so it can't damage it. It says to install the newer version,
  and offers **Undo last restore** when a restore caused it. Choosing such a
  backup to restore is refused up front, too.
- An **older** backup or database is upgraded automatically when it is opened.

**Automatic self-repair during sync:** if another device sends rows for a
table or field this device hasn't created yet, Secluse first fetches and
applies the missing change from the hub, then accepts the rows. It used to
reject the whole batch silently. Rows that still can't be placed are set
aside and arrive again at the next reconnect. The hub does the same for
rows arriving from devices.

## What is per-device and what is shared

A quick reference. **Shared** means it lives in the synced data: change it on
one device and every device gets it. **Per-device** means each device keeps its
own copy; changing it on one device does not touch the others. **Local only**
means it is not synced at all.

### Shared (change once, every device follows)

| What | Notes |
|---|---|
| Your records (all the data) | Merged field by field; see "Real-time record sync" |
| Tables, fields, formats, defaults, required flags, hidden fields | The whole schema, including a Timer's hidden companion field |
| Table names, descriptions, icons, calendar field, "Sort by" | Set in Manage Tables |
| Sidebar groups | Which table is in which group, the order inside a group, and the order of the groups |
| Theme, font family, font color, background color | Settings; a device can still set its own font *size* (below) |
| Alternating row stripe colors and on/off (Grid, List, group headers) | Settings |
| List, Kanban and Calendar views | Their settings too, including a List/Kanban view's Filter and the Calendar's "Lists" checklist |
| Filter Sets | Named, saved filter conditions |
| Scripts, event bindings, scheduled events | Which device a scheduled event runs on is part of the binding |
| Recurring-reminder fields on a record | Ordinary record data |
| Templates you saved | Built-in ones ship with the app |
| Which devices are retired, and each device's last full sync | Shown on Data maintenance |
| Purge instructions and each device's result | Every device applies a purge itself |

### Per-device (each device keeps its own)

| What | Where |
|---|---|
| Grid column layout: width, order, hidden, frozen, wrap text | Grid column menus |
| Grid sort, filter, group-by, "Use Color" column, footer Sum/Avg/Min/Max/Count | Grid column menus |
| Font size | Settings |
| Grid row heights (no-wrap and wrapped) | Settings |
| Sidebar divider height and thickness | Settings |
| Which sidebar groups are collapsed | Sidebar |
| The table that was open when you last closed the app | Automatic |
| Which Filter Set the Calendar applies to each table | Calendar → Lists |
| Automatic backups: folder, how many to keep, "this device doesn't take backups", last result | Settings → Automatic backups |
| Whether scheduled events are armed on this device (Android alarms, the Windows scheduled task) | Settings → Scheduled events |
| Background-check health (last run, failures) | Written per device, visible from any device in Background processes |
| Notification and camera/location/file permissions | The operating system |

### Local only (not synced)

| What | Notes |
|---|---|
| The search index | Built and rebuilt on each device |
| The hub pairing (hub address, its certificate, this device's key) | Each device is paired on its own; see "Pairing a device with the hub" |
| Image files | Kept on the hub; each device downloads the ones it shows and caches them |
| Backup files and the one safety copy from a restore | Wherever you point them |
| A staged restore waiting for the next launch | This device only |
| The Hub app's own settings (backup folder, how many to keep) | On the hub PC, next to `hub.db` |

**A rule of thumb:** if it describes *your data or your organisation of it*, it is
shared. If it describes *how this particular screen looks or what this
particular device does*, it is per-device.

## Where Secluse keeps its data

- **Windows:** `%LOCALAPPDATA%\Secluse` (for example
  `C:\Users\<you>\AppData\Local\Secluse`): the database `secluse.db`, the search
  index, cached images in `files`, the hub pairing, and the log files
  `secluse.log` and `secluse_background.log`. Each Windows user has
  their own. It is a local folder, never synced by OneDrive or copied between
  PCs by Windows.
- **Secluse Hub (Windows):** `%LOCALAPPDATA%\Secluse Hub`: the hub's database
  `hub.db`, its certificate, the paired-device list, its settings and log.
  Hub backups go to `Documents\Secluse Hub Backups` unless you pick a folder.
- **Android:** Secluse's own private app storage. No other app can see it, and
  Secluse needs no storage permission. Uninstalling the app deletes it, so take
  a backup first.

Don't edit or copy these files while Secluse (or the Hub) is running; use
**Backup** and **Restore** instead.

## Sync and the hub

Everything below runs automatically, in the background, with no manual
export/import step. This is the map of every non-UI mechanism in the
app — what actually runs where, and what to expect if a device is
offline, on a VPN, or just slow to catch up. (Scheduled scripts and their
own background-firing/health-check machinery are covered fully in
"Scripts and events" above — pointed to below rather than repeated.)

**At a glance:**

| Mechanism | What it moves | How | Details |
|---|---|---|---|
| Record sync | Your actual data (rows/fields) | Real-time, per field, through the hub | below |
| Schema sync | New/renamed/deleted tables and fields | Same hub connection, a separate ordered log | below |
| Image/file sync | The picture itself for an Image field | Also via the hub, but pulled lazily, not pushed | below |
| Scheduled scripts | Nothing data-wise — runs a script with no app open | Android exact alarms / Windows scheduled task | "Scripts and events → Background firing setup" |
| Background-check health | Nothing data-wise — a safety net + failure alert | Low-frequency recheck + a Windows toast | "Scripts and events → Checking background-check health" |
| Search index | Nothing shared — a local lookup structure | Rebuilt per device as you edit | "Search" above |

### The hub

- One Windows PC runs a small background server (**"the hub"**), looked
  after by the **Secluse Hub** app (see "The Secluse Hub app" below),
  which sits in the system tray and listens on your home network. Every
  device's Secluse, including the one on the hub PC itself, connects
  **out** to it as an ordinary client.
- The hub keeps its own copy of the database, separate from any one
  device's own copy. That's deliberate: it means any
  number of devices can join the same simple way (point at the hub), and
  the hub can hold everyone's latest data even if no two other devices
  are ever online at the same moment.
- If the hub isn't running (the PC's off, the tray icon was closed,
  etc.), nothing breaks — every device just keeps working locally and
  queues its own changes. The moment the hub is reachable again,
  everything catches up on its own; nothing needs to be re-sent or
  re-triggered by hand.
- **If the hub server stops unexpectedly,** the Secluse Hub app notices and
  restarts it by itself. It gives up (and shows a message) after 5 failed
  restarts in a row rather than looping forever. See "Alerts" below.

### Pairing a device with the hub

A device only syncs with a hub it has been **paired** with. The hub refuses
everything else, and every connection to it is encrypted.

1. On the PC running the hub, open the Hub app and choose **Pair a device**.
   It shows a **6-digit code**, the hub's **address** (for example
   `192.168.1.50:1340`) and a **QR code**. The code works once and expires
   after 5 minutes (**New code** gets another).
2. On the device: **Settings → Hub connection → Pair with a hub…** (or
   **Connect to a hub…** on a brand-new device's first screen). On Android,
   **Scan the QR code**; on either, type the address and code and choose
   **Pair**.
3. When it says **Paired with the hub**, close and reopen Secluse. The Hub's
   window shows the device under **Paired devices**.

Good to know:

- A mistyped code is caught before anything is sent. After 5 wrong tries the
  hub drops that code; start again with **Pair a device**.
- **Settings → Hub connection** shows which hub a device is paired with.
  **Leave this hub** makes the device work on its own again (nothing on it is
  deleted). **Pair again…** re-pairs it, for example after the hub was
  reinstalled.
- **Remove** next to a device in the Hub's **Paired devices** list stops it at
  once: it can't sync again until it is paired again. Its Settings then says
  the hub no longer accepts it.
- **The first device seeds the hub.** If the hub is empty, the device's own
  tables become the hub's starting data.
- **Every later device takes the hub's data.** If the hub already has data,
  Secluse asks: **Use the hub's data…** replaces what is on this device with a
  copy of the hub's (tick **Back up this device first** to keep a backup file);
  **Don't join** leaves the device as it was, on its own. Two separate sets of
  data are never merged. The switch happens the next time Secluse is opened;
  images come from the hub as they are needed, and **Undo last restore** puts
  the device's previous data back.

**Repairing a device from the hub:** **Settings → Hub connection → Replace
this device's data with the hub's…** does the same on a device that is
already paired, for example one whose data looks wrong. Anything on it that
hadn't reached the hub yet is lost, so back it up first if in doubt. The same
choice, **Use the hub's data on this device…**, is on the **Restore required**
screen, and is usually the simplest way past it.

### The Secluse Hub app

Installed by the Secluse installer (the *Secluse Hub* component), with the
hub server in its `server` folder. With **Start with Windows** on, it
starts hidden at sign-in and sits in the system tray.

- **Tray icon:** click it to open the window; right-click for **Open**,
  **Restart hub server**, and **Quit Hub**. Closing the window only hides
  it. **Quit Hub** exits the app but leaves the hub server running; the
  server is started again the next time the Hub app opens. Opening the Hub
  a second time just brings the first window forward.
- **Status card:** whether the hub is running, its port, how long it has
  been up, the database size and its **restore ID** ("none" until a
  restore has happened), with **Start / Stop / Restart**. **Change port**
  moves the hub to another port (default 1340); Windows Firewall must allow
  it, and devices already paired need **Pair again** afterwards.
- **Paired devices** lists every device allowed to sync, when it was paired
  and last connected, with **Remove**, and **Pair a device** (see "Pairing a
  device with the hub" above).
- **Connected devices** lists each device currently connected, by name.
  (A device on an older build of the app shows as "unknown".)
- **Log** shows the hub's own log.
- **Hub backups:** once a day the Hub takes a full backup of the hub's
  database into a folder (default `Documents\Secluse Hub Backups`, change it
  with **Change folder**), keeping the last 5 (**Keep the last**).
  **Back up now** takes one immediately. Files are named
  `secluse_hub_backup_YYYY-MM-DD_HHMMSS.db`; device backups sharing the
  folder are never touched.
- **Windows setup:** **Start the Hub when I sign in to Windows** starts it
  hidden in the tray. The firewall line says
  whether other devices can reach the hub's port; if not, **Allow through
  Windows Firewall** fixes it after one Windows permission prompt (private
  networks only). If this PC's network is set to **Public**, the card says so:
  Windows blocks other devices on a public network, so set a home network to
  Private in Windows Settings.
- **Restore** (below).
- **Alerts:** the Hub restarts its sync server by itself if it stops, and
  shows a Windows notification if it can't keep it running, or if a device's
  scheduled checks keep failing (at most once every 4 hours per problem).
  The card lists current problems, turns the notifications off or on, and
  **Send test notification** shows what one looks like. The Hub can't restart
  itself if the Hub app itself is closed or crashes; with **Start the Hub
  when I sign in to Windows** on, it is back at the next sign-in.

#### Restoring the hub

Three actions in the Hub's **Restore** card. Each stops the hub, replaces
its database, and starts it again by itself; a safety copy of what it
replaced is always kept.

- **Roll everything back to a backup file…** puts the hub back to a backup
  (any Secluse backup file — a hub backup or a device backup). This is a
  rollback of everything, and it gives the hub a new **restore ID**. The
  dialog then tells you to **restore every device from that same file**
  (Settings → Restore on each) — until a device matches, the hub refuses to
  sync with it.
- **Recover the hub from its own backup…** for when only the hub's own data
  was damaged or lost. It only accepts a hub backup made at the hub's
  current restore ID, changes nothing about the restore ID, and the devices
  don't need touching — they send the hub anything newer as they reconnect.
- **Undo last restore…** appears once a safety copy exists and puts the hub
  back exactly as it was, restore ID included. If you had already restored
  devices to match the restore, they will then show "Restore required"
  until you undo them too.

### Data maintenance (Settings → Data maintenance, between Search and Automatic backups)

A read-only page that shows how far a future purge of old data could safely
go. Nothing is deleted until you press **Purge** (see below).

- **Schema history** — the newest schema change every device already has.
- **Deleted records** — the point in time before which deleted rows could be
  removed without any restore or reconnecting device bringing them back. It
  is held back by the oldest last-full-sync of any device and by the oldest
  backup you could still restore (any device's, or the hub's).
- Either card says **Not ready** and names the reason when a device has never
  synced fully, a device is stuck on a schema change, no backup exists, or the
  hub can't be reached.
- **Hub backups** — last backup and oldest kept, asked of the hub over the
  network.
- **Devices** — every device that has used the data, with its last full sync,
  last backup and schema progress. **Retire** a device you no longer use so it
  stops holding things back (on every device); **Bring back** undoes it, and
  should be done before that device connects again. The hub can't be retired.

- **Purge** — the one button that deletes. **Purge now** permanently removes whatever the two cards above say is safe (old schema changes and old deleted records). It asks you to confirm first, and it cannot be undone; a backup taken beforehand is the only way back. It is one instruction that every device applies itself the next time it is open and connected (the hub applies it too), so there is nothing to do on the other devices. "Recent purges" lists each purge and what each device reported. After deleting, each device also compacts its database file so the space is really freed; "Recent purges" shows how much each device freed. A soft-deleted table or field that can still be restored is never purged. A device that has not applied every schema change a purge would remove holds that part back and says so.

Each device records "last full sync" itself whenever it connects to the hub
(at most every 10 minutes). Any device can open this page.

### Real-time record sync

- Every field of every row carries its own last-edit time. Edits merge
  automatically, field by field — editing *different* fields of the same
  record on two devices while both are offline merges cleanly once they
  reconnect.
- Editing the *same* field on the same record on two offline devices: the
  later edit wins, the earlier one is silently overwritten. There's no
  conflict prompt or manual resolution step.
- A device catches up the instant it's reachable again (Wi-Fi restored,
  app reopened, a VPN that was blocking it turned off) — no action
  needed on your part.

### Schema changes (new tables, fields, renames, deletes)

- Adding or editing a table/field isn't just a data change — it's a
  small, ordered instruction ("run this") that every device (and the
  hub) has to receive and apply for itself, in order. This travels over
  the same hub connection as record sync, but as its own separate
  mechanism underneath.
- A device that wasn't connected when you made a schema change picks it
  up automatically the next time it connects — you may just see a brief
  lag before a brand-new table/field shows up on a device that was
  offline at the time.
- This is also why **"Permanently delete"** (Manage Fields/Manage Tables)
  stays disabled for a little while after you soft-delete something: it
  waits until *this* device has actually confirmed a successful
  connection to the hub since the soft-delete, so it never permanently
  removes something another device hasn't even had a chance to learn
  about yet.

### Image fields

Genuinely different from every other field type — worth knowing if a
picture seems slow to show up on another device:

- Only the *reference* to an image (which record/field it belongs to)
  syncs instantly, like any other field value.
- The actual picture bytes live on the hub and are pulled down by each
  device lazily — the first time that device actually renders the
  field, not pushed out automatically the moment you capture it.
- If the hub is unreachable at the exact moment you capture/drop a
  picture, the image stays **local-only** on that device — visible
  there, absent everywhere else — until you open that record's field
  again while connected. There's no background retry queue for a failed
  upload; simply viewing the field again later (once connected) is what
  re-triggers it.

### Occasional VPN use

An occasional VPN is very unlikely to cause data loss — worst case is a
delayed sync, exactly like any other network interruption above. Where
it actually matters depends on *which* device is on the VPN:

- **Any other device (e.g. your phone) on a VPN:** the hub's address is a
  private home-network address. A full-tunnel VPN routes that device's
  traffic off the local network entirely, so it simply can't reach the
  hub while the VPN is on — same as being off Wi-Fi. Edits queue locally
  and flush automatically the moment the VPN is turned off.
- **The hub PC on a VPN:** this is the one to watch. Many
  VPN clients have a "block LAN traffic"/kill-switch option that can
  prevent *other* devices from reaching the hub while it's active — if
  that's on, nobody can sync until the VPN is off. Worth checking that
  setting once if you ever plan to run a VPN on the hub PC and want the hub
  to stay reachable to your other devices in the meantime.
- Either way, nothing about a VPN puts data at risk — it can only ever
  pause sync, never corrupt or lose it.

## Known limitations

Deliberate scope decisions and real, still-open limitations — not bugs,
just things to know before you go looking for them.

- **No password and no encryption of stored data.** Secluse has no password of its own,
  and your data and backups aren't encrypted, so they're as safe as the device they're on.
  Don't use Secluse for passwords, bank or card numbers, or government ID numbers. See the
  [security policy](SECURITY.md).
- **"Set column footer..." doesn't work on Rating columns** — Whole
  number/Decimal/Currency/Percentage all support it; Rating's grid cell
  isn't a real number-typed column under the hood, so it's not offered
  there.
- **Barcode scan button is form-only and Android-only** — no grid
  affordance, no scan on Windows (the field is still a normal editable
  text field there).
- **Geo Location's Capture button is Android-only** — visible but
  disabled on Windows (no GPS hardware). The Latitude/Longitude/Altitude/
  Accuracy fields and the optional Map Location field are matched purely
  by their display name, not a stored marker — renaming any of them
  breaks the match until the name is fixed.
- **Windows scheduled scripts can land up to about a minute late** —
  Windows has no equivalent of Android's exact-alarm mechanism, only a
  1-minute polling task. Android fires to-the-second by comparison.
- **`new Date()` inside a script is unreliable for "what time is it right
  now"** — QuickJS's built-in `Date` has no real timezone data and always
  reports UTC mislabeled as local. Use `localTime()`/`localTime.iso()`
  instead (see "Scripts and events" above). `Date` is still fine for math
  on a timestamp you already have.
- **The Android status-bar "alarm" icon that's supposed to show while a
  scheduled event is armed doesn't appear on every device** — ColorOS
  (and possibly other skins) suppress this particular system icon.
  Cosmetic only; scheduled firing itself is unaffected.
- **No autocomplete for this app's own script API** in the script editor
  — syntax highlighting only. You're on your own for remembering
  `record`/`table()`/`notify()`/`navigate`/`deviceId()`/`localTime()`'s
  exact shape (this guide is the reference).
- **Grid inline cell edits fire `record_updated`/`field_changed` on every
  save, even if the value didn't actually change** — the form view only
  fires `field_changed` for fields that genuinely changed; the grid's
  inline edit path doesn't currently make that distinction.
- **Windows notifications can't be individually dismissed or listed
  back** by the app (a limitation of unpackaged/non-MSIX Windows apps) —
  cosmetic only, doesn't affect whether a scheduled script ran.
- **Grid column layout (width/order/sort/filter/frozen/hidden) is
  per-device** — List/Kanban/Calendar views themselves are shared and
  sync normally, but a grid's own resize/reorder/sort/filter state is
  local to whichever device made it.
- **A shareable saved view only covers filter conditions, not sort or
  column layout** — a named, synced **Filter Set** (see "Tables and
  records" and "Views" above) covers the filter half of "saved view."
  Sort order, column width/order, and frozen/hidden columns still can't
  be saved and shared the same way — those stay per-device, per the grid
  column layout bullet above.
- **CSV "create a new table" import only offers plain field formats**
  (text, number, date, etc.) — a field linking to another table has to be
  added afterward via Add Field, not chosen during the import itself.
- **Column-value autocomplete's keyboard navigation only works in the
  form, not the grid** — arrow keys/Enter to highlight and pick a
  suggestion work when editing a text field on a record's form; in the
  grid's own inline cell editor, the same keys are already claimed by
  TrinaGrid's own cell-to-cell navigation, so only click/tap-to-select
  works there. Typing a value and pressing Enter/Tab/Escape in the grid
  still behaves exactly as it always has either way.
- **Syncing needs the hub PC on and reachable.** Devices exchange changes
  only through the hub, never directly with each other.
- **Only one hub per set of devices,** and it must be a Windows PC. Android
  can't run the hub.
