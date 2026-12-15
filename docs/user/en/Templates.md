# Templates
Updated: 2026-12-15

A template is a ready-made table: its fields are set up for you, and you add the records.
Choose **Start from a template** in **Settings → Tables and fields → New table**. The new table
is an ordinary table: rename it, add or remove fields, and change anything you like.

## The built-in templates

| Template | Fields |
|---|---|
| **Contacts** | Name, Phone, Email, Address, Birthday (date), Notes |
| **Books** | Title, Author, ISBN (barcode), Genre (Fiction, Non-fiction, Biography, Sci-Fi, Mystery, Other), Rating, Read (True/False), Notes |
| **Movies** | Title, Director, Year, Genre (Action, Comedy, Drama, Sci-Fi, Horror, Documentary, Other), Rating, Watched (True/False), Notes |
| **Expenses** | Description, Amount (currency), Date, Category (Food, Transport, Housing, Entertainment, Health, Other), Paid (True/False) |
| **Subscriptions** | Name, Cost (currency), Renewal Period (Weekly, Monthly, Yearly), Next Renewal (date), Color |
| **Journal** | Date, Title, Entry, Mood (Great, Good, Okay, Bad, Terrible) |
| **Household Inventory** | Item, Location, Quantity, Value (currency), Barcode |

The lists in brackets are **Fixed list of options** fields; change their choices in **Manage
fields**. A barcode field has a camera **Scan** button on Android.

## The official packs

**Start from a template** also has six bigger packs, made by Secluse. Each brings its own
lookup lists (Status, Priority, Domain and so on), a few sample records to look at (delete them
when you add your own), and scripts that arrive turned off. Each shows **How to use it** when you
choose it.

| Pack | What it's for |
|---|---|
| **Agenda** | Tasks, appointments, occasions and holidays, with reminders, repeats, a timer, and Today, Next 7, Overdue and Calendar views. |
| **Projects** | A project and the tasks that make it up, with estimated and actual minutes, and photos. |
| **Subscription Tracker** | Every repeating cost, what it adds up to in a year, and what to keep or cancel. |
| **Shipment** | Orders on their way, from purchase to delivery, with links to each carrier's tracking page. |
| **Minimum Input** | The same kind of reading again and again, with almost no typing. |
| **Market Recommendations** | Stock symbols you've heard about, with their prices since (needs a free Tiingo account). |

Packs share lists: import Agenda, then Projects, and Projects can use the *Status*, *Priority*
and *Domain* tables Agenda made, with **Use mine** (see [Importing a pack](#importing-a-pack)).

There's no Passwords template on purpose: encryption is off until you turn it on, and until then
Secluse isn't a safe place for passwords (see [Known Limitations](Known_Limitations.md)).

## Your own templates

**Manage tables → Save as Template** saves a table's fields, its [form layouts](Forms.md#form-layout),
its views and its Filter Sets (not its records) as a template. It then appears next to the
built-in ones in **Start from a template**, on every device.

A table made from it gets the same fields, layouts, views and Filter Sets. Its dropdowns and links
still point at the same tables as the original's (a *Status* dropdown uses your *Status* table).
A form layout's child records lists are left out, since the new table has no children yet.

A [template pack](#template-packs) someone shared with you can be kept as a template too: choose
**Add to my templates** when you import it. Choosing a template with several tables, records or
scripts from **Start from a template** opens the same preview as importing a pack, so you see
everything and choose what to do about names you already use.

## Template packs

A **template pack** is a file of ready-made tables you can share with someone else, or get from
someone else: one or more tables with their fields, form layouts, views and Filter Sets, and,
if the person who made it chose, some records and scripts. Packs are how Secluse tables travel
between people; your own devices already share everything through the hub.

**Finding packs:** **Browse template packs**, in **New table** right under **Start from a
template** (and on the welcome card), opens the [template pack catalog](../../../templates/README.md)
in your browser: the packs reviewed and listed so far, each with a page showing what's in it and
a download.

### Exporting a pack

In **Manage tables**, choose **Export template pack** next to a table.

- **Tables:** the tables it links to (its dropdowns and links) and its child tables are ticked
  for you, so the pack works on its own. Untick any you don't want to send: a link to a table
  that isn't in the pack becomes a plain text field, and anything shown through that link
  (a lookup or a calculation) is left out. The screen tells you when that happens.
- **Include records:** one tick per table, off to begin with. Tick it to send that table's
  records, for example a list of statuses, without sending your own entries in the main table.
  When any table's records are ticked, the screen reminds you that **anyone you give the file to
  can read them**.
- **Include views and Filter Sets:** on to begin with. Form layouts always go.
- **Scripts:** the scripts bound to the ticked tables are ticked.
- **Name, description, your name and How to use it** (all but the name optional). How to use it
  is shown to whoever imports the pack.

Then **Save to a file** (a `.secluse-pack` file) or **Copy as text** to paste into a message or
a post.

**A table icon** goes with the pack, a picture you uploaded included: whoever imports the pack
gets their own copy of it.

**Never in a pack:** styles (a view shows the default look where the pack is imported), pictures
in Image fields, each device's own grid settings (column widths, sorting, column footers), and
anything about your devices or your hub.

### Importing a pack

Choose **Settings → Tables and fields → Import template pack**. It's also in **New table**, as
**Import a pack…** (right under **Start from a template**), and in **Manage tables** (the
download button at the top). Then **Choose a pack file…** or **Paste a pack…**. Nothing is added
until you've seen everything in the pack:

- its name, description, who made it, and **How to use it**;
- each table, with how many fields and records it has;
- how many form layouts, views and records come with it;
- each script, with its code.

**Reviewed packs:** a green **Reviewed** badge, with the review date, means this exact pack is
one listed in the [template pack catalog](../../../templates/README.md):
its scripts were read line by line, its records checked for anything personal, and the pack
tried in Secluse. Secluse knows the packs reviewed up to its own version, without going online.
Any other pack gets a short note instead: it may simply have been reviewed since your version
came out (the catalog lists it), or been made by a friend. A pack changed in any way after its
review, even exported again, loses the badge. **Rate this pack** opens its discussion in your
browser. Scripts arrive turned off either way.

**Add to my templates** keeps the pack in **Start from a template** instead (or as well), on every
device, to make its tables later.

**When you already have a table with the same name**, choose for that table:

- **Use mine:** the pack's other tables link to your table instead of a new one. Offered only
  when your table has every field the pack's table has, with the same types. If the pack has
  records for it, only the ones you don't already have are added (matched on the record's
  label, such as its name).
- **Create as:** make a new table under another name (Secluse suggests one, such as
  *Status 2*). Links, views and the pack's scripts follow the new name.

Then choose **Create the tables**. If anything goes wrong partway, nothing is kept: the tables
already made go to the **Deleted** section, and the scripts and records are removed.

**Scripts arrive turned off.** A script in a pack is code someone else wrote. Each one's event
bindings are added but switched off, so nothing runs until you've read the script and turned its
events on in **Settings → Automation → Manage events**. A view bar button is the exception: it
shows in the bar, dimmed, and pressing it shows its script with **Turn on and run** (see
[View bar buttons](Scripts_and_Events.md#view-bar-buttons)). A script that uses the internet still
needs *Allow scripts to use the internet* on each device; importing a pack never changes that. If
the preview says a script *names a table in a way Secluse can't follow*, check it after a rename.

**A newer pack:** a pack made by a newer version of Secluse may use something your version
doesn't have yet, such as a new kind of field. The import then says what it is and asks you to
update Secluse first; nothing is added. Packs made by older versions always import.

## Sample data

To see every kind of field working before building your own tables, choose **Explore with
sample data** on the first screen of a new install. See
[Getting Started](Getting_Started.md#the-first-screen).
