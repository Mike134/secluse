# Forms
Last Reviewed: 2026-10-03

Every record has a **form**: one page showing all of that record's fields, where you read,
fill in and change it. The grid is quicker for small edits to many records; the form is where
a single record gets your full attention. A [form layout](#form-layout) arranges it your way:
sections, tabs, fields side by side, help text, fields shown only when they apply, and a
parent's child records.

## Opening a form

- **Add Record** <img src="../images/new_record.png" alt="" width="22" align="absmiddle"> in the title bar of the grid, a List or a Kanban view opens a blank
  form for a new record.
- **Copy Record** <img src="../images/copy_record.png" alt="" width="22" align="absmiddle"> opens a new form filled in from an existing record (see
  [New records and copies](#new-records-and-copies)). In the grid it copies the selected row;
  in List and Kanban views each record has its own copy icon.
- **An existing record** opens its form from:
  - the grid: the **Open form** <img src="../images/icons/Open_Form.png" alt="" width="22" align="absmiddle"> at the end of each row;
  - a List or Kanban view: tap or click the record;
  - the Calendar: tap or click an entry;
  - Search: tap or click a result;
  - another record's form: its [linked records](#linked-records) or
    [child records](#child-records);
  - a script: `navigate.toRecord(record)` (see [Scripts and Events](Scripts_and_Events.md)).

## The title bar

- **Add** or **Edit** says whether this is a new record or an existing one.
- **Cancel**, next to it, leaves without saving what you changed on this visit (see
  [Cancel](#cancel)).
- **Edit form layout** opens the layout editor for this form (see
  [Form layout](#form-layout)). Coming back, the form is redrawn with the new layout and
  keeps what you've typed.
- **Delete Record**, the trash can <img src="../images/icons/Delete_Record.png" alt="" width="22" align="absmiddle"> at the far right, deletes the record (see
  [Deleting a record](#deleting-a-record)). A new record doesn't have one.

## Saving

**The form saves itself when you leave it.** There is no Save button. Leaving means:
- the back arrow in the title bar;
- Android's back gesture or back button;
- closing the Secluse window on Windows while the form is open.

It only saves if something changed. If you only looked, nothing is written, and a new record
you didn't type anything into is never created. A copy is the exception: leaving creates it
even if you changed nothing, since making a copy is what you asked for.

**A few things save straight away, without leaving the form:**
- a field with **Save as soon as this changes** turned on (dropdowns, True/False and dates; see
  [Field Types](Field_Types.md#field-options)), when you pick a new value, or finish typing a
  date;
- a **Button** field, which saves your changes before its script runs, so the script sees
  them;
- a **Timer**'s **Start**, or adding an **Image**, on a new record: they need the record to
  exist, so they save it first.

When one of these saves a new record, the form carries on as that record (its title changes
to **Edit**), so leaving afterward updates it instead of creating a second one.

## Cancel

**Cancel** throws away what you changed since you opened the form. If you changed something,
it asks *"Discard your changes?"* first: **Keep editing** goes back to the form, **Discard**
leaves without saving.

Anything that already saved during the visit (see the list above) stays saved: Cancel only
discards what hasn't been saved yet.

On a new record or a copy, Cancel is how you leave without creating it. On a copy it always
asks first.

## Required fields and values that aren't valid

- **A required field that's empty** keeps the form open when you try to leave. A message names
  the field: fill it in, or press **Cancel**. Those are the only two ways out. (Closing the
  Secluse window is refused the same way until you do one or the other.) A field the layout
  hides, or that its *Show when* is hiding right now, isn't required while it's hidden.
- **Some field types only accept characters that belong in them:** Date and Date & time (digits,
  `-`, `:` and a space), Whole number (digits and `-`) and Decimal number (digits, `-` and `.`).
  That applies to pasting too.
- **A value that's still not valid** (for example `2026-09-16 7:00` instead of `07:00`) shows a
  red message under the field as soon as you've edited it. Leaving the form lists every field
  that needs fixing and moves to the first one. The date and time pickers always write a valid
  value, so they're the easy way out of a date that won't take.

## Deleting a record

**Delete Record** (the trash can <img src="../images/icons/Delete_Record.png" alt="" width="22" align="absmiddle"> at the right of the title bar) deletes the record you're
looking at.

- It asks first: *"Delete record?"*, naming the record. **Delete** deletes it and closes the
  form; **Cancel** leaves everything as it was.
- **A parent with children** follows the children's *Belongs to* choice (see
  [When a parent is deleted](Tables_and_Records.md#when-a-parent-is-deleted)): with **Block** it
  says *"Can't delete"* and names the table that still has children, so move or delete them
  first; **Cascade** deletes the children too; **Ignore** keeps them, without a parent.
  Dropdown lookups and links to several records work the same way.
- **Record deleted** scripts run afterward, the same as when you delete from the grid.
- Because every view opens this form, this is how you delete from a List, Kanban or Calendar
  view, or straight from a [Search](Search.md) result.

## What's on the form

Without a [form layout](#form-layout), from top to bottom:

1. **ID**, the record's number, for an existing record. It's set by Secluse and can't be
   changed. A new record gets one when it's first saved.
2. **The table's fields, in their order** from **Settings → Tables and fields → Manage fields**
   (reorder them there). Each field's label is above its value.
3. **Capture current location**, right after the Latitude, Longitude, Altitude and Accuracy
   fields, if the table has them (see [Location capture](Field_Types.md#location-capture)).
4. **Linked records**, at the bottom of an existing record, if other records link to it (see
   [Linked records](#linked-records)).

With a layout, the ID still comes first, then everything as the layout arranges it.

**Read-only fields** (formulas, *Show a value from a linked record*, *Calculate from child
records*, *Calculate from linked records*) are shown greyed out. A formula updates as you type into the fields it uses, so you
see the result before leaving.

## Entering values

How each field type looks and works on the form (more about each in
[Field Types](Field_Types.md)):

| Field type | On the form |
|---|---|
| Text | Grows as you type. **Enter** adds a new line. With *Autocomplete suggestions* on (the default), it suggests values already used in this column; long text still wraps, but **Enter** picks or keeps a suggestion instead of adding a line: see [the keyboard](#the-keyboard). |
| Whole number, Decimal number, Currency, Percentage | A number box; Android shows the number keyboard. |
| True/False | A switch. |
| Date | Typed as `YYYY-MM-DD`, or **Set to today** and **Pick a date** (the icons on the right). **Clear** (×) empties it; it shows while there's a date, except on a required field. |
| Date & time | Typed as `YYYY-MM-DD HH:MM`, or **Set to now** and **Pick a date and time**. **Clear** (×) empties it, as for Date. |
| Time (24-hour) | `HH:MM`, with a clock picker. **Clear** (×) empties it, as for Date. |
| Choose one (dropdown lookup), Fixed list of options | A dropdown. **-** at the top leaves it empty (not offered on a required field). A value that isn't one of the options any more is kept and shown as *(not a listed option)*, so it's never lost by accident. |
| Belongs to (parent record) | A dropdown of the parent table's records. **-** leaves it without a parent (not offered on a required field). |
| Link to several records | A checkbox for each record you can link to (*Nothing to link to yet* if there are none). |
| Rating | Stars: tap or click one. |
| Link (URL) | Blue and underlined; **Open link** (the icon on the right) opens it. |
| Link to a file | **Browse...** (the folder icon) to choose a file, **Open file** to open it with its usual app. |
| Image | A preview, with **Camera** and **Choose photo** (Android) or **Browse...** and drag-and-drop (Windows), **Save...** to save a copy of the picture, and **Remove**. On a new record, adding an image saves the record first. |
| Color | A swatch that follows what you type (a hex value such as `#3366CC`), and **Pick a color**. |
| Barcode / QR code | Text, with a **Scan barcode** icon on Android. |
| Button (runs a script) | A button that runs its script (see [Saving](#saving)). |
| Timer (Start/Stop) | The total with **Start**/**Stop** and **Reset** (see [Reminders and Timers](Reminders_and_Timers.md#timer-field)). |
| Recurring reminder's *When* | A picker that fits the chosen timeframe (see [Reminders and Timers](Reminders_and_Timers.md)). |

## Linked records

At the bottom of an existing record's form, Secluse lists **the records in other tables that
link to this one**, grouped by table: a parent's children, for example *Tasks (3)*, *via
Project*. Expand a group to see its records (each shows its ID and first field), and tap or
click one to open its own form. Coming back, the list and the parent's child totals are
brought up to date.

This list is for looking only. To give a child another parent, or none, open the child and
change its *Belongs to* field there. To add children from the parent's form, give the form a
layout with [child records](#child-records). A layout can also put Linked records somewhere
other than the bottom; a table it already shows as child records isn't repeated here.

## Form layout

A **form layout** arranges a table's form: put fields in **sections** and on **tabs**, set
**two or three side by side**, add **help text**, **hide** a field, show a field or a section
only **when it applies**, and show a parent's **child records** with **Add**. A table without
a layout shows the form as described above.

The layout is stored with the table, so it **syncs to every device**, and the same layout works
on Windows and Android: on a narrow screen (a phone held upright) fields set side by side
stack one under another, and tabs scroll.

> **Before the first layout, update every device** to Secluse 1.0.20 or later. An older
> version doesn't know layouts: it would show one as an extra view in the bar above the
> table.

### Opening the layout editor

- **Settings → Tables and fields → Manage tables**, then **Form layout** next to the
  table;
- or **Edit form layout** in a form's title bar.

The editor lists the form from top to bottom: every field, plus the sections, tabs and other
items you add.

- **Drag** an item by its handle to move it.
- **Add** adds a **Section**, a **Tab**, **Linked records** or **Child records**.
- **Tap or click** an item for its options.
- **Style**, above the list: how this form looks (labels, values, field boxes, spacing).
  **Table's style** uses the table's; pick another to give this form its own. See
  [Styles](Styles.md).
- **Preview** shows the form as it will look (on Windows, choose a wide or a narrow screen).
  It's for looking only: nothing can be typed or saved there.
- **Save** keeps the layout. Leaving with unsaved changes asks whether to save them.

Fields you haven't placed, including a field added to the table later, go at the end of the
last section, so a field is never missing from the form.

### Sections and tabs

- **A section** is a heading with the fields after it, up to the next section or tab. Click or
  tap its heading on the form to close or open it. **Starts closed** makes it start closed
  (handy for details you rarely need). A closed section's fields are still checked when you
  leave the form.
- **A tab** holds everything after it, up to the next tab. Anything before the first tab
  stays above the tabs, on every tab. Tabs are optional: without them the form is one page.

Tap a section or tab in the editor to rename it, or **Remove** it (its fields stay, and move up
to what's before it).

### A field's options

- **Width**, as a percentage of the row, from 10% to 100% (the default). Type any whole
  number, or tap one of the quick picks: 25%, 33%, 50%, 67%, 75% or 100%. Fields fill a row
  left to right while their widths add up to 100% or less (25% + 75%, 38% + 62%, 25% + 25% +
  50%...); a field that doesn't fit starts the next row, and a row that doesn't reach 100%
  leaves the rest empty. On a narrow screen every field is full width.
- **Help text**, shown in small print under the field.
- **Hidden on the form.** The field isn't shown, but it keeps its value, scripts still see and
  change it, and it isn't required. (To remove a field altogether, use **Manage fields**.)

### Show when

A field or a section can be shown **only when the record matches**: for example *End* only when
*Timeframe* isn't *Once*, or a *Reminder* section only when *Notify* is on.

- **Add condition** in the field's or section's options: a field, a comparison and a value,
  the same comparisons as a [Filter Set](Filters.md#filter-sets) (*Equals*, *Not equals*,
  *Contains*, *Is empty*, *Greater than*, *Regex*...). A dropdown compares by the text you see.
- With several conditions, **all of them** must be true.
- They're checked **as you type**, against what's on the form, saved or not.
- While hidden, a field **keeps its value** and **isn't required**. A section that's hidden
  hides its fields too.

### Linked records

Without a **Linked records** item, the [linked records](#linked-records) list is at the bottom
of the form. Add one to put it elsewhere, for example on its own tab.

### Child records

**Add → Child records** shows, on a parent's form, its children from a table whose *Belongs to*
field points here: for example a Project's Tasks, or an Order's lines.

- Choose the **child table** (if it has more than one *Belongs to* field pointing here, each is
  offered), the **columns** to show, and optionally a **Sort by** field, **descending** if you
  like.
- On the form the children appear as a small table. **Tap or click one** to open its form;
  coming back, the table and the parent's totals (*Calculate from child records*) are brought
  up to date.
- **Add** opens a new child's form with its *Belongs to* already set to this record. On a new
  record, Add saves the record first, so the child has a parent.
- To delete a child, open it and use **Delete Record**.

### Several forms

A table can have **more than one form**, for example *Full* and *Quick add*. The editor's
**More** menu has:

- **New form...**: a new form, named by you, starting as a copy of the one on screen;
- **Rename form...**;
- **Make this the default form**: the default is the one **Add Record** and opening a record
  use, everywhere a view hasn't chosen another;
- **Delete this form** (or **Use today's form**, for the table's only one, which goes back to
  the form without a layout).

With more than one, a **Form** choice at the top of the editor switches between them. Each List,
Kanban and Tree view can choose its form in **Configure view**, and the Calendar per table in its
**Lists** panel (see [Views](Views.md)). A view whose form is deleted uses the default.

## New records and copies

- **A new record** starts with each field's **Default value**, if it has one (see
  [Field options](Field_Types.md#field-options)); otherwise empty.
- **A copy** starts with the values of the record it was copied from, except fields with
  **Carry value forward when copying** turned off, which start at their default or empty.
  The copy is a new record, created when you leave the form (see [Saving](#saving)); the
  original is never changed.
- **An image in a copy** shows the original record's picture until you add a new one. The two
  share that picture: replacing or removing it in one, or deleting either record, leaves the
  other's picture alone.

## The keyboard

- **Tab** moves to the next field.
- **Enter** adds a new line in a text field, except one that offers suggestions. Date and
  date-and-time fields stay on one line.
- **Suggestions:** in a text field that offers them, the first line of the list is exactly what
  you typed, so **Enter** or **Tab** keeps it. The down arrow moves to a suggestion, **Enter** or
  **Tab** then picks it, and **Escape** closes the list.
- **Every value at once:** type a period (**.**) alone in the field, or tap **▾** at its end, to
  list every value already used in the column. Picking one replaces the period. A field
  holding only a period is never saved: leave it and it goes back to what it held.

See also [Keyboard Shortcuts](Keyboard_Shortcuts.md).

## Scripts and the form

Scripts can react to what happens in a form (see [Scripts and Events](Scripts_and_Events.md)):

- **Form opened** runs when the form opens, **Form closed** when it closes, saved or not.
- **Record created**, **Record updated** and **Record saved** run when the form saves.
  **Field changed** runs for each field whose value really changed.
- **Button clicked** runs when a Button field is pressed.
- **Timer started** and **Timer stopped** run when a Timer field's **Start** or **Stop** is
  clicked.
- **Record deleted** runs after **Delete Record**.
- A script started from the form can call `closeForm()` to close the form when it finishes.
