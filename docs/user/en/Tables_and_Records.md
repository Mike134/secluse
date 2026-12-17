# Tables and Records
Updated: 2026-12-16

**New to this?** [Build your first tables](Build_Your_First_Tables.md) goes through it all once, with
a real example. This page is the reference.

*Before you create a table, work out which other tables it will connect to, and make those first: a
field can only point at a table that already exists.*

A **table** holds one kind of thing (tasks, contacts, recipes) and a **record** is one of them.
A table's **fields** are the pieces of information each record has. Changes to tables, fields
and records reach every device automatically.

- [Tables](#tables): adding, changing, relating, deleting and organizing tables
  (see [Relating tables: parents and children](#relating-tables-parents-and-children))
- [Records](#records): adding, copying, editing, deleting and finding records
- Each record is opened and edited in its **form**: see [Forms](Forms.md).

---

# Tables

Tables and their fields are managed in **Settings → Tables and fields**.

## Creating a new table

**Settings → Tables and fields → New table.** There are two ways to start:

<small>*Each table needs a unique name. Secluse refuses a name another table already has, even with different capitals ("contacts" and "Contacts" count as the same). This applies to templates too: the template's name box says so and lets you choose another.*</small>

- **Start from a template:** pick one, confirm its name, and the table is created straight away
  with the template's fields (see [Templates](Templates.md)). Add a description and icon
  afterwards in **Manage tables**. Right under it, **Browse template packs** opens the catalog
  of packs other people have shared, and **Import a pack…** adds a pack file, as
  **Import template pack** does next to **New table** in Settings (see
  [Template packs](Templates.md#template-packs)).

- **Build it yourself:**
  - **Table name.**
  - **Description** (optional): what the table is for.
  - **Icon** (optional): **Change** offers other built-in icons or you can upload your own image to use as an icon (see [Table icons](#table-icons)).
  - **Initial fields** (optional): type a field's name, choose its field type (see
    [Field Types](Field_Types.md)), and press **+**. For a parent, choose **Belongs to (parent
    record)** and pick the parent table (see [Relating tables](#relating-tables-parents-and-children)).
    Formulas, *Show a value* and *Calculate from…* are added afterwards in **Manage fields**, since
    they need other fields to exist first. So are the Geo Location fields, and a field's own
    settings, such as a **Default** or **Required**.
  - **Create Table.** A field you typed but didn't add with **+** is added for you.

The new table appears in the sidebar, and on your other devices as they sync.


A table can also be created by importing a CSV file (see
[Import and Export](Import_and_Export.md)).

## Modifying a table

**Settings → Tables and fields → Manage tables**, then select a table.

Selecting a table opens the Edit "<table name>" dialogue where you can:

- **Rename** it (to a name no other table has).
- Change its **Description**.
- Change its **Icon**.
- Choose its **Style**: how its records look on forms, in the grid and in List views.
  **Default** unless you pick another. See [Styles](Styles.md).
- **Remember the window size for this table** (Windows and Linux, on unless you untick it): see
  [A table's own window size](#a-tables-own-window-size).

- **Sort by:** the field that orders this table's records wherever they're offered in a
  dropdown or link (for example a *Position* field), instead of alphabetical order. Numbers sort
  as numbers (1, 2 … 10).
- **Calendar field** and **Calendar title:** (*will only present if the table has Date or Date/Time field*) let's you select the date field that determines the calendar date and the field used for the entry in the calendar.
  [Calendar](Views.md#calendar).
- **Recurring reminders:** which fields are Start, Timeframe and Notify (and,
  optionally, When, Remind, Remind Unit and Remind Time), for reminders and the When picker (see
  [Recurring reminders](Reminders_and_Timers.md#recurring-reminders)). Once chosen, renaming
  them doesn't matter.
- **Location fields:** which decimal fields are Latitude, Longitude, Altitude and Accuracy
  (and, optionally, which text field is Map Location) for **Capture current location**, and
  **Capture the location when a new record opens**, which fills them as soon as a new record or
  a copy opens (see [Location capture](Field_Types.md#location-capture)).

The buttons below sit beside each table in **Manage tables**; on a phone they're in the table's
**⋮** menu instead.

- **Form layout button:** arranges the table's form: sections, tabs, fields side by side, help
  text, Show when and child records (see [Form layout](Forms.md#form-layout)).
- **Duplicate table button:** makes a copy of the table, with or without its records (see
  [Duplicating a table](#duplicating-a-table)).
- **Save as Template button:** keeps this table's design (its fields, form layouts, views and Filter Sets, not its records) as a template
  for new tables (see [Templates](Templates.md)).
- **Export template pack button:** saves this table, the tables it links to, and (if you
  choose) their records and scripts as a file to share with someone else. **Import template
  pack**, the download button at the top of Manage tables, adds a pack someone shared with you
  (see [Template packs](Templates.md#template-packs)).
- **Delete button** deletes the table.(see [Deleting a table](#deleting-a-table-or-a-field)) 

### A table's own window size

Some tables work best in a narrow window (a List view such as an agenda), others in a wide
one (a grid with many columns). On Windows and Linux, each table remembers its own window
size: the window takes the size it last had for that table each time you open it.

- **The size kept** is the one the window has when you resize it while the table is open, or
  when you switch to another table. A table left maximized opens maximized. A table you've never
  opened on this computer keeps whatever size the window has.
- **Only the size changes,** not the position. The window never grows past the screen; on
  Windows it moves just enough to stay on it.
- **To turn it off for a table,** untick **Remember the window size for this table** in its
  Edit dialogue. That table then leaves the window as it is. Ticking it again keeps the size
  the window has at that moment.
- **Per computer:** each computer keeps its own setting and sizes, since screens differ; nothing
  syncs. On Android, the window always fills the screen, so the setting isn't shown.

### Duplicating a table

**Duplicate table**, next to a table in **Manage tables**, makes a new table that works like the
original: give it a name, and tick **Copy the records** to bring them along.

- **Copied:** every field with its type and options, the icon, description, **Sort by**, the
  calendar settings, and the table's views, Filter Sets and form layouts (as the copy's own:
  changing them doesn't change the original's). A form layout's child records are left out,
  since the copy has no children yet.
- **With the records:** each record keeps its number (`id`), so links and child totals still
  line up. **Pictures are left out:** add them to the copy if it needs them.
  A record that left a *required* field empty (from before it was required) gets that
  field's default in the copy.
- **Not copied:** script bindings (add them in **Settings → Automation** if the copy needs
  them), and each device's own grid arrangement.
- Dropdowns and links to other tables point at the same tables; a link from the table to
  itself points at the copy.

A copy is a good starting point for a variation, a test table, or an example to share.

### Table icons

In **New table** (Change button) or **Manage tables** (selecting a table), **Change** offers a built-in icon or **Upload image**
(camera or gallery on Android, Browse on Windows and Linux).

**Remove icon** goes back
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

**Settings → Tables and fields → Manage fields**, then select a table:

- **Add a field** (the button at the top).
- **Rename** a field, or **change its field type and options** (see
  [Field Types](Field_Types.md)). Changing a field type never loses the data.
- **Reorder** fields. This is the order of the form's fields, and of the grid's columns
  until you rearrange them on a device (each device keeps its own grid arrangement). To reorder the fields use the double drag bars at the right.
- **Delete** a field: (see [Deleting a table or field](#deleting-a-table-or-a-field)).

**Every field in a table needs its own name** (capitals and spaces around it don't count). No
field can be called *id*, which Secluse uses for the record's number, and a name can't contain
`{` or `}`, which formulas put around field names. Scripts and formulas find fields by these
names (see [Scripts and Events](Scripts_and_Events.md#tables-and-fields-by-name) and
[Formulas](Field_Types.md#formulas)). A deleted field can't be restored while another field
has its name: rename that one first.

## Relating tables: parents and children

Most tables that belong together are defined by a **parent-child** relationship: a *Project* (the parent) has many *Tasks* (children), and each Task belongs to exactly one Project. This is the main way to connect tables in Secluse.

### Setting it up

The link always goes in the **child** table:

1. In **Manage fields**, choose the child table (*Tasks*) and **Add a field**.
2. Choose the field type **Belongs to (parent record)**, and pick:
   - **the parent table** (*Projects*);
   - **which field to show** for the parent (usually its name);
   - **when a parent is deleted**: **Block**, **Cascade** or **Ignore** (see below).

The setup then says it in words: *Each "Tasks" record belongs to one "Projects" record. A
"Projects" record can have many "Tasks" records.* Turn on **Required** if every Task must have a
Project.

Nothing needs adding to the parent table: it knows its children automatically.

### Working with parents and children

- **Giving a child its parent:** in the child's form or grid, pick the parent in its
  *Belongs to* field. To move a Task to another Project, pick the other Project.
- **A parent's children** are listed at the bottom of the parent's form, for example
  *Tasks (3)*. Tap or click one to open it (see [Forms](Forms.md#linked-records)).
- **In the child, show something from its parent** with the field type **Show a value from a
  linked record**: for example the Project's due date on every Task.
- **In the parent, total its children** with the field type **Calculate from child records**:
  the sum, average, minimum, maximum or count of a field across its children, for example
  a Project's total hours. It updates as children are added, changed, moved or deleted.

### When a parent is deleted

Chosen in the child's *Belongs to* field:

| Choice                  | Deleting a Project that has Tasks                                                          |
| ----------------------- | ------------------------------------------------------------------------------------------ |
| **Block** (the default) | Isn't allowed. Secluse names the table that still has children: move or delete them first. |
| **Cascade**             | Deletes its Tasks too.                                                                     |
| **Ignore**              | Deletes only the Project. Its Tasks stay, with no parent.                                  |

### Lookups are different

A **Choose one (dropdown lookup)** field also picks a record from another table, but it's
meant for **reference lists**: a *Status*, *Category* or *Priority* table that many tables
share. Use it when the other table is a list of choices, and **Belongs to** when the records
really belong to a parent. Only *Belongs to* lists a parent's children in its form and allows
*Calculate from child records*.

### Offering only some choices

A reference list grows old: an *Event Type* you no longer use can't simply be deleted, because
older Agenda items still use it. Instead, **retire** it, and let each dropdown offer only the
choices that are still current. The same works for any list, and for *Belongs to* and *Link to
several records* fields.

**Setting it up, with Agenda's Event Type as the example:**
1. **Give the list a way to tell current from retired.** Event Type has an **Active** field
   (True/False); tick it for current types and untick it for retired ones.
2. **Save a Filter Set on the list's own grid.** Open **Event Type**, choose **Set filter** in the
   Active column's menu, add *Active* **Equals** `true`, and **Save as Filter Set…** with the
   name *Active* (see [Filter Sets](Filters.md#filter-sets)). A list can have several Filter
   Sets for different needs, such as *Active* or *Holidays only*.
3. **Point the dropdown at it.** In **Manage fields**, choose **Agenda**, open its **Event Type**
   field, and set **Offer only** (under *Which field to show*) to **Active**. Each dropdown
   chooses for itself: another table's Event Type field can offer *All records*, or a different
   Filter Set.

**What changes, and what doesn't:**
- **Choosing:** the dropdown, in the form and in the grid, offers only the records the Filter
  Set lets through. To retire *Errand*, untick its Active box: it disappears from every
  dropdown set to *Active*, on every device.
- **Records that already use a retired choice keep it.** An old Agenda item still shows
  *Errand* and can be saved unchanged; its dropdown includes *Errand* so the value isn't lost.
  In the grid, a dropdown column also offers any value still used elsewhere in that table.
- **Everything else still sees every value:** grid cells, List and Kanban cards, filters,
  Search, Export to CSV and scripts.
- **Kanban:** a column for a retired choice appears only while some record still uses it.
- **Changing the Filter Set** (for example adding *Category* **Equals** `work`) changes every
  dropdown that uses it. **Deleting it** makes those dropdowns offer all records again.
- *Offer only* lists the linked table's Filter Sets; if it has none, save one first as in
  step 2. It combines with **Only records with the same parent** (below) when both are set.

### Several links (advanced)

**Link to several records** lets one record link to several records in another table, and
each of those to be linked from other records too (what databases call *many-to-many*): for
example a *Recipe* linked to several *Ingredients*, each used in many Recipes. Secluse doesn't
keep these tidy for you in the way it does parents and children, so use it only when records
really are shared that way. *Show a value from a linked record* and *Calculate from linked
records* work across it.

**Only records with the same parent:** when the table and the one it links to both *Belong to*
the same parent, the link field can offer only the records with the same parent. For example, a
*Projects* table has two children, *Images* (photos taken while walking the job) and *Tasks*.
Give Tasks a **Photos** field, *Link to several records* to Images, and tick **Only records with
the same Projects**: each Task's Photos then lists only its own Project's Images, never another
job's. Choose the Task's Project first; images it already links to always stay in the list.

**Pictures:** when the linked table has a picture field, each choice shows its picture (in the
form, and in the grid's picker). Tap a picture to see it larger.

**For database users:** *Belongs to* is a foreign key on the child (one-to-many, seen from
the parent). *Choose one* is a foreign key to a lookup table. *Link to several records* is
many-to-many, stored as a list on the field itself.

## Deleting a table or a field

Deleting happens in two steps, so nothing is lost by accident.

1. **Delete** (the trash can next to the table in **Manage tables**, or next to the field in
   **Manage fields**). It asks first. The table or field disappears from every device, but
   nothing is removed yet: it moves to the **Deleted** section at the bottom of that screen,
   with all its data.
2. In **Deleted**, either:
     - **Restore** it, exactly as it was (if another table has taken its name meanwhile, Secluse
     asks you for a new one); or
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

**Add Record** (<img src="../images/new_record.png" alt="" width="22" align="absmiddle"> in the title bar of the grid, a List or a Kanban view) opens a blank
[form](Forms.md). Fill it in and leave the form: it saves itself. Fields with a **Default
value** start filled in (see [Field options](Field_Types.md#field-options)).

Many records at once can be brought in from a CSV file (see
[Import and Export](Import_and_Export.md)).

## Copying a record

**Copy Record** <img src="../images/icons/Copy_Record.png" alt="" width="22" align="absmiddle"> opens a new form filled in from an existing record: in the grid, copies the selected row; in List and Kanban views, each record has its own copy icon.
Change what's different and leave the form to create the copy.

Fields with **Carry value forward when copying** turned off start empty, or at their default
(see [Field options](Field_Types.md#field-options)). The original record is never changed.

## Editing a record

- **In its form:** open the record (in the grid, the **Open form** <img src="../images/icons/Open_Form.png" alt="" width="22" align="absmiddle"> icon at the end of its
  row; in a List, Kanban or Calendar view, or a Search result, tap or click it). Changes are
  saved when you leave the form, and **Cancel** throws them away. See [Forms](Forms.md).
- **In the grid:** click a cell to select it, click again (or double-click) to edit.
  Dropdown cells edit with a dropdown; linked-record cells with a picker (the link icon in the
  cell). **Date** cells take a typed date (`2026-10-05`, or `2026-10-05 09:30` with a time) or
  a date word (*Today*, *Tomorrow*, *Today + 7*, *Now*), or use the calendar button in the
  cell; press **Enter** (which stays on the cell) or **Tab** (which moves to the next one), or click
  elsewhere, to save it. Something that isn't a date
  is outlined in red and not saved. To clear a date, delete the cell's text and save it the same
  way; a required date can't be left empty (it's outlined in red). Every grid edit is saved
  straight away.

## Deleting a record

- **From the grid:** the trash can at the start of the record's row.
- **From the form:** **Delete Record** <img src="../images/icons/Delete_Record.png" alt="" width="22" align="absmiddle">, the trash can at the right of the form's title bar.
  Every view opens the form, so this works from anywhere.

Both ask first. **A parent with children** follows its children's *Belongs to* choice:
**Block** refuses, **Cascade** deletes the children too, **Ignore** leaves them without a
parent (see [When a parent is deleted](#when-a-parent-is-deleted)). A lookup or a link to
several records set to Block or Cascade works the same way. A deleted record can't be brought
back, except by restoring a backup.

## Finding records

- **Search** in the sidebar looks through every table at once (see [Search](Search.md)).
- **Within a table:** sort, group and arrange the grid, or show the records another way, in a
  List, Kanban or Calendar view (see [Views](Views.md)).
- **Show only some records** with filters, and save them as **Filter Sets** for every view
  (see [Filters](Filters.md)).
