# Tables and Records
Last Reviewed: 2026-09-28

*The team recommends that before starting to create a table in Secluse you take a moment to work  out any connections the new table will have to other tables, to make sure they exist.*

A **table** holds one kind of thing (tasks, contacts, recipes) and a **record** is one of them.
A table's **fields** are the pieces of information each record has. Changes to tables, fields
and records reach every device automatically.

- [Tables](#tables): adding, changing, deleting and organizing tables
- [Records](#records): adding, copying, editing, deleting and finding records
- Each record is opened and edited in its **form**: see [Forms](Forms.md).

---

# Tables

Tables and their fields are managed in **Settings → Tables and fields**.

## Adding a table

**Settings → Tables and fields → New table.** Give it a name, then either:
- **add fields to start with**, choosing a format for each (see
  [Field Formats](Field_Formats.md)), including links to tables that already exist; or
- **Start from a template**, a ready-made table you can then change (see
  [Templates](Templates.md)).

You can also pick a built-in icon here (see [Table icons](#table-icons)). The new table appears
in the sidebar straight away. A table can also be created by importing a CSV file (see
[Import and Export](Import_and_Export.md)).

## Changing a table

**Settings → Tables and fields → Manage tables**, then the table:
- **Rename** it, and change its **description** and **icon**.
- **Sort by:** the field that orders this table's records wherever they're offered in a
  dropdown or link (for example a *Position* field), instead of alphabetical order. Numbers sort
  as numbers (1, 2 … 10).
- **Calendar field** and **Calendar title:** where and how the table's records appear in the
  [Calendar](Views.md#calendar).
- **Save as Template:** keeps this table's design (its fields, not its records) as a template
  for new tables (see [Templates](Templates.md)).

### Table icons

Choose a built-in icon in **New table**, or in **Manage tables** either a built-in icon or
**Upload image** (camera or gallery on Android, Browse on Windows). **Remove icon** goes back
to the plain default. An uploaded icon's picture reaches other devices the first time they
show it.

**The best image for a table icon** is a square PNG of **96 × 96** pixels (128 × 128 at most),
with a transparent background and simple shapes. Secluse draws icons at 24 × 24, which a
Windows screen at 200% or a phone turns into 48 to 72 real pixels, so 96 stays sharp
everywhere. A non-square image is cropped to fill the square. Secluse stores and syncs the file
as it is, so keep it small (a few KB). Built-in icons follow the theme's colors and uploaded
images don't, which is why a transparent background looks best on both light and dark themes.
PNG, JPG, WEBP, GIF and HEIC are accepted.

## Changing a table's fields

**Settings → Tables and fields → Manage fields**, then choose the table:
- **Add a field** (the button at the top).
- **Rename** a field, or **change its format and options** (see
  [Field Formats](Field_Formats.md)). Changing a format never loses the data.
- **Reorder** fields. This is the order of the form's fields, and of the grid's columns
  until you rearrange them on a device (each device keeps its own grid arrangement).
- **Delete** a field: see below.

## Deleting a table or a field

Deleting happens in two steps, so nothing is lost by accident.

1. **Delete** (the trash can next to the table in **Manage tables**, or next to the field in
   **Manage fields**). It asks first. The table or field disappears from every device, but
   nothing is removed yet: it moves to the **Deleted** section at the bottom of that screen,
   with all its data.
2. In **Deleted**, either:
   - **Restore** it, exactly as it was; or
   - **Permanently delete** it, which removes it and its data for good, on every device. This
     can't be undone. With a hub, it's only offered once the first deletion has reached the
     hub, so no device can bring it back.

Make a backup first if you might want the data later (see
[Backup and Restore](Backup_and_Restore.md)).

## Organizing tables in the sidebar

The sidebar (Windows) or drawer (Android) lists, from top to bottom: your tables (in groups,
if you've made any), **Search**, **Calendar**, **Scripts**, and **Settings**. Everything to do
with one table (its fields, views, import and export) is on that table's own screen or in
Settings.

- **Groups:** right-click (Windows) or long-press and drag (Android) a table to move it into a
  group, or drag it onto another table to reorder within a group. The **A-Z** icon on a group
  header sorts that group's tables.
- **Reordering groups:** long-press and drag one group header onto another. **Sort groups A-Z**
  (an icon in the sidebar on Windows, a menu item at the top of the drawer on Android) sorts
  every group alphabetically. The *Ungrouped* bucket can be moved like any group.
- **Table icons** show next to each table's name (see [Table icons](#table-icons)).

---

# Records

Open a table from the sidebar to see its records. Every table has a **Grid** view,
spreadsheet-style, plus any List, Kanban or Calendar views you add (see [Views](Views.md)).

## Adding a record

**Add Record** (`+` in the title bar of the grid, a List or a Kanban view) opens a blank
[form](Forms.md). Fill it in and leave the form: it saves itself. Fields with a **Default
value** start filled in (see [Field options](Field_Formats.md#field-options)).

Many records at once can be brought in from a CSV file (see
[Import and Export](Import_and_Export.md)).

## Copying a record

**Copy Record** opens a new form filled in from an existing record: in the grid, the icon next
to `+` copies the selected row; in List and Kanban views, each record has its own copy icon.
Change what's different and leave the form to create the copy.

Fields with **Carry value forward when copying** turned off start empty, or at their default
(see [Field options](Field_Formats.md#field-options)). The original record is never changed.

## Editing a record

- **In its form:** open the record (in the grid, the **Open form** icon at the start of its
  row; in a List, Kanban or Calendar view, or a Search result, tap or click it). Changes are
  saved when you leave the form, and **Cancel** throws them away. See [Forms](Forms.md).
- **In the grid:** click a cell to select it, click again (or double-click) to edit.
  Dropdown cells edit with a dropdown; linked-record cells with a picker (the link icon in the
  cell). Every grid edit is saved straight away.

## Deleting a record

- **From the grid:** the trash can at the start of the record's row.
- **From the form:** **Delete Record**, the trash can at the right of the form's title bar.
  Every view opens the form, so this works from anywhere.

Both ask first. **If other records still point to this one** through a link or dropdown set to
**Block**, it can't be deleted until those links are removed; links set to **Cascade** delete
the records that point to it as well (see [Field Formats](Field_Formats.md)). A deleted record
can't be brought back, except by restoring a backup.

## Finding records

- **Search** in the sidebar looks through every table at once (see [Search](Search.md)).
- **Within a table:** sort, filter and group the grid (below), or save the conditions as a
  **Filter Set** for List, Kanban and Calendar views.

### The grid

- **The toolbar** has **Import from CSV** and **Export to CSV** (see
  [Import and Export](Import_and_Export.md)) and **Restore default view**, which resets column
  widths, order, sort and filter on this device.
- **The column menu** (the menu icon on each column header) offers: resize, hide, freeze left
  or right, sort, filter, **Group by this column**, **Wrap text**, **Set column footer…** (sum,
  average, minimum, maximum or count), and, for dropdown columns, **Filter by value…**.

Column layout, sort, filter, grouping and footers are kept **per device**: arranging a grid on
your PC doesn't change it on your phone. Keyboard shortcuts for the grid are in
[Keyboard Shortcuts](Keyboard_Shortcuts.md).

### Filters

Open **Filters** from a column's menu. Build one or more conditions with **Add Filter**,
**Remove Filter** and **Clear Filters**, then **Close** to apply them.

- **Every condition must be true** (they're combined with AND), even two on the same column.
  To match one of several values in a single condition, use the **Regex** type, for example
  `^(Appointment|Occasion|Holiday)$` (see [Using Regex](#using-regex-in-filters)).
- **Dropdown columns** are filtered by the text you see, not by hidden ids.
- **Not equals** is right after Equals in the type list.
- **Is Empty** and **Is Not Empty** need no value: leave the value box blank. For example,
  *Received Date* **Is Empty** shows only the records with no received date yet.
- A column with a filter shows a small filter icon next to its title. It's only an indicator;
  change the filter through the column's menu.

### Date words

On a date or date-and-time column, the value can be a word instead of a date: **Today**,
**Tomorrow**, **This week**, **Next 7 days** or **Last 7 days** (any number works: *Next 30
days*, *Last 3 days*). Buttons under the filter fill them in for you.

- **Equals** matches anything within that period.
- **Greater than** and **Less than** (and their *or equal to* versions) use it as a boundary:
  *Greater than: Today* means anything after today.
- *Next N days* starts today; *Last N days* ends today. *This week* starts on Monday.
- A saved Filter Set that uses a date word stays relative: next week, *This week* means next
  week.

### Filter Sets

**Save as Filter Set…** names and saves the current conditions. Each Filter Set becomes a
button on the view bar above the grid, and can be used by List, Kanban and Calendar views
(see [Views](Views.md)).

**To change a Filter Set:** press its button to load its conditions, change them in
**Filters**, then **Save as Filter Set…** with the **same name** (capitals don't matter). It's
updated in place, and every view using it follows. A different name creates a new Filter Set.

### Using Regex in filters

Regex (a "regular expression") is a small pattern language for matching text, for anything
the other filter types can't do: one of several exact values, "doesn't contain", and so on.
Two things work differently from the other types:

- **It matches anywhere in the value.** `close` matches "closed", "disclosed" and "close". To
  match the whole value, add `^` and `$`: `^closed$`.
- **It's case-sensitive,** unlike the other types. `closed` won't match "Closed". Write both:
  `[Cc]losed`, or `(closed|Closed)`.

| Symbol | Means | Example | Matches |
|---|---|---|---|
| Plain text | Itself | `closed` | any value containing "closed" |
| `.` | Any one character | `c.t` | "cat", "cot", "c9t" |
| `^` | Start of the value | `^Task` | a value starting with "Task" |
| `$` | End of the value | `Done$` | a value ending with "Done" |
| `^...$` | The whole value | `^closed$` | exactly "closed" |
| `\|` | Or | `Task\|Event` | "Task" or "Event" |
| `( )` | A group | `(ab)+` | "ab", "abab", … |
| `[...]` | One character from a set | `[aeiou]` | any one vowel |
| `[^...]` | One character not in a set | `[^0-9]` | anything but a digit |
| `?` | Zero or one of the previous | `colou?r` | "color" or "colour" |
| `*` | Zero or more | `ab*c` | "ac", "abc", "abbbc" |
| `+` | One or more | `ab+c` | "abc", "abbc", not "ac" |
| `{n}` | Exactly n | `\d{4}` | exactly 4 digits |
| `{n,m}` | Between n and m | `\d{2,4}` | 2 to 4 digits |
| `\d` / `\D` | A digit / not a digit | | |
| `\w` / `\W` | A letter, digit or `_` / anything else | | |
| `\s` / `\S` | A space or tab / anything else | | |

To match one of the special characters `. ^ $ * + ? ( ) [ ] { } | \` literally, put a
backslash in front of it: `\$` matches a dollar sign.

**Useful patterns:**
- One of several exact values: `^(Appointment|Occasion|Holiday)$`
- Anything except one value: `^(?!closed$).*$`
- Doesn't contain any of several words: `^(?!.*(spam|draft)).*$`
- Starts with one of several prefixes: `^(INV|PO)-`
- Only digits: `^\d+$`
- A phone number shape: `^\d{3}-\d{3}-\d{4}$`

**If a Regex filter shows nothing,** check the pattern: a mistyped pattern simply matches
nothing, without an error. You can test it at regex101.com with the "JavaScript" flavor, which
follows the same rules as Secluse.
