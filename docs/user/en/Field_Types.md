# Field Types
Updated: 2026-12-15

A field's **type** is chosen when you add it (**Settings → Tables and fields → Manage fields →
Add a field**, or during **New table** creation) and can be changed later in **Manage fields**. The field
type decides what the field holds and how a value is entered; changing it later never loses
the data.

## The field types

| Field type | What it does |
|---|---|
| Text | Plain text. As you type, it suggests values already used in the same column; type **.** alone or tap **▾** to list them all (turn *Autocomplete suggestions* off per field). |
| Whole number | A number without decimals. |
| Decimal number | A number with decimals, with an optional number of decimal places. |
| True/False | A checkbox in the grid and the form. Wherever you type its value (a default, a filter) it's **true** or **false**, or **1** or **0**; an unticked box is false. Scripts get a real `true` or `false`. |
| Date | A date, with a calendar picker and a **Today** button on the form. |
| Date & time | A date and time, with pickers and a **Now** button on the form. |
| Time (24-hour) | `HH:MM`, with a 24-hour clock picker. `9:5` becomes `09:05`, and `0630` or `630` becomes `06:30`. |
| Choose one (dropdown lookup) | Picks one record from another table. You choose the table, the field to show, and what happens when that record is deleted (see below). |
| Fixed list of options | A dropdown with a short list you type in yourself, such as Low / Medium / High. |
| Belongs to (parent record) | Goes in a **child** table and picks its one parent record in another table: each Task belongs to one Project. The main way to relate tables; see [Relating tables](Tables_and_Records.md#relating-tables-parents-and-children). A link icon and picker in the grid, a dropdown in the form. |
| Show a value from a linked record | Read-only: shows a field from the record a *Belongs to*, *Link to several records* or linked dropdown (*Choose one*) field points to, for example the Project's due date on each Task, or the Per Year of the chosen Period. |
| Calculate from child records | Read-only, on the **parent**: the sum, average, minimum, maximum or count of a field across its children, for example a Project's total hours. |
| Link to several records (advanced) | Links a record to several records in another table, each of which can be linked from other records too (many-to-many). A link icon and picker in the grid, a checkbox list in the form. |
| Calculate from linked records (advanced) | Read-only: the sum, average, minimum, maximum or count of a field across the records a *Link to several records* field points to. |
| Currency | A number shown with a currency symbol and decimal places you choose. |
| Percentage | Typed and shown as a percentage (15), kept as a fraction (0.15) so calculations work. |
| Rating | Stars you tap, with a maximum you choose. |
| Link (URL) | A web address you can click. |
| Link to a file | **Browse** and **Open** buttons on the form. **Open** opens the file with its usual app, or a link such as `obsidian://…` in the app it belongs to. |
| Image | A picture: camera or gallery on Android, drag-and-drop or browse on Windows and Linux, with a preview. See [Hub and Sync](Hub_and_Sync.md#images) for how pictures reach other devices. |
| Color | A color, with a swatch and a picker. |
| Tags | Any number of tags, shown as chips. Type a tag and press **Enter**, space or comma to add it; the form suggests tags already used in the table. A tag can have subtags, written with **/** (`finance/bank`). Capitals don't matter when matching. A [Tree view](Views.md#tree) can build its tree from tags, and the **Has tag** filter finds a tag and its subtags (see [Filters](Filters.md)). |
| Barcode / QR code | Text, with a camera **Scan** button on the Android form. |
| Calculated (formula) | Read-only: calculated from other fields. See [Formulas](#formulas). |
| Button (runs a script) | A button in the form and the grid that runs a script. See [Scripts and Events](Scripts_and_Events.md). |
| Timer (Start/Stop) | A running total of time spent. See [Reminders and Timers](Reminders_and_Timers.md#timer-field). |
| Geo Location | Not a field type itself: it adds four decimal fields at once, Latitude, Longitude, Altitude and Accuracy. See [Location capture](#location-capture). |

**When the linked record is deleted** (dropdown lookups and links; for *Belongs to*, **when a
parent is deleted**): **Block** stops the deletion while something still points to it;
**Cascade** deletes the records pointing to it too; **Ignore** keeps them, with the link cleared.
See [When a parent is deleted](Tables_and_Records.md#when-a-parent-is-deleted).

## Setting up a list to choose from

There are two ways to let someone pick a value instead of typing it:

| | **Fixed list of options** | **Choose one (dropdown lookup)** |
|---|---|---|
| **Use it for** | A short list that rarely changes: Low / Medium / High | A list that grows, is shared by several tables, or has details of its own, such as a fee or a color |
| **Where the list is** | In the field itself | In another table, one record per choice |
| **To add a choice later** | Edit the field in **Manage fields** | Add a record to that table |

**A fixed list:**

1. In **Manage fields**, choose the table and press **Add a field**. Type the **Field name** and
   choose **Fixed list of options**. (It isn't offered while making a new table: create the table
   first.)
2. Press **Add option** for each choice and type it in one of the two boxes. **Stored value** is
   what's kept in the record, **Shown as** is what you see. Leave the other box empty to use the
   same word for both; fill in both only if you want them to differ.
3. Drag the options into the order you want, then press **Add Field**.

For a **Default**, type the option's *Stored value*. To reword a choice later, change only its
**Shown as**: records that use it then show the new wording.

**A dropdown lookup:**

1. Make the list's table first, for example *Categories* with a **Name** field, and add a record
   for each choice.
2. In the other table, add a field of type **Choose one (dropdown lookup)**.
3. **Linked to table:** your list. **Which field to show:** its *Name* (*(row id)* would show
   numbers). **When the linked record is deleted:** leave it at **Block** if you're not sure.

The choices are in alphabetical order. To set your own, see **Sort by** in
[Modifying a table](Tables_and_Records.md#modifying-a-table).

## Showing and totaling linked records

Three field types read from records you've linked. The link comes first; then add one of these in
**Manage fields**:

| You want | Add this field | To this table | Then choose |
|---|---|---|---|
| A member's fee, kept in their Membership Type | **Show a value from a linked record** | The one that has the link (*Members*) | **Which link field** (*Membership*), then **Which field on the linked table** (*Yearly Fee*) |
| All a member has paid | **Calculate from child records** | The parent (*Members*) | **Which children** (*Payments*), **Aggregate** (*Sum*), **Which of the children's fields** (*Amount*) |
| The total across a *Link to several records* field | **Calculate from linked records** | The one that has the link | **Which link field**, **Aggregate**, then the field |

**Aggregate** is *Sum*, *Average*, *Minimum*, *Maximum* or *Count*. *Count* needs no field; for the
others, when the records have any number fields, only those are offered.

## Field options

- **Required:** the record can't be saved without a value. The form stays open until you
  fill it in or press **Cancel** (see [Forms](Forms.md#required-fields-and-values-that-arent-valid)).
- **Default value:** filled in for new records. Every field type that isn't read-only can have
  one. **Date**, **Date & time** and **Time** fields can also default to a word, worked out for
  each new record: `Today`, `Tomorrow`, `Yesterday`, `Today + 7` or `Today - 3` for a date;
  `Now`, `Now + 2 hours`, `Now + 30 minutes` or `Tomorrow 09:00` for a date and time; `Now` for a
  time. Existing records stay empty when such a field is added.
- **Carry value forward when copying** (on by default): whether the value is copied by
  **Copy Record**, and by scripts that copy a record with `record.fields()` (such as the
  *Next occurrence* button in [Reminders and Timers](Reminders_and_Timers.md)). Turn it off for
  values that should start fresh each time: a status, a "done" checkbox, a timer's total. It
  only affects copies made afterward.
- **Save as soon as this changes** (dropdowns, True/False, Date and Date & time, off by default):
  a new value in the form saves the record straight away, so the field's **Field changed** scripts run
  without leaving the form, and the form then shows what they changed, including a Timer they
  started or stopped. If a required field is still empty, nothing is saved until you
  fill it in. With the `closeForm()` script command, this turns a routine into one
  pick. For example, on an Agenda table: turn it on for Status, and bind a **Field changed**
  script to Status that creates the next occurrence when Status becomes *closed* and then
  calls `closeForm()`. A date saves when you pick it, use Today or Now, clear it with **×**, or
  finish typing it (press Enter or move to another field), never on each keystroke. For
  example, turn it on for a Subscription Tracker's Last Date, and its Next Date fills in as soon
  as you enter a Last Date.
- **Offer only** (dropdowns, *Belongs to* and *Link to several records*): **All records**, or
  one of the linked table's Filter Sets, so the field offers only the records it lets through,
  for example only the *Active* Event Types. Records that already have a value keep it. See
  [Offering only some choices](Tables_and_Records.md#offering-only-some-choices).

## Formulas

A **Calculated (formula)** field works out its value from other fields.

- **Arithmetic:** `+ - * /` and parentheses.
- **Joining text:** `||`, for example `{First Name} || ' ' || {Last Name}`.
- **Comparisons:** `= != < <= > >=`
- **Functions:** `ROUND`, `IF`, `ABS`, `COALESCE`, `MIN`, `MAX`, `WEEKDAY`, `ELAPSED`.
- **Refer to a field** by its name in braces, as it appears on the form: `{Quantity}`. Capitals
  don't matter. Or tap the field under **Insert a field**. Example:
  `IF({Quantity} = 0, 0, ROUND({Total} / {Quantity}, 2))`. Renaming a field later doesn't
  break the formula: it shows the new name the next time you open it. A name the table doesn't
  have is pointed out as you type.
- **Result type:** Number or Text. A number result has a decimal-places setting. Choose **Text**
  when the answer is words.

**To add one:** in **Manage fields**, choose the table, press **Add a field**, and choose
**Calculated (formula)**. Type the formula, or build it by tapping fields under **Insert a field**.

| To get | Formula | Result type |
|---|---|---|
| A line's total | `{Quantity} * {Price}` | Number |
| A price with 8% tax | `ROUND({Price} * 1.08, 2)` | Number |
| A full name | `{First Name} \|\| ' ' \|\| {Last Name}` | Text |
| A word that depends on a number | `IF({Quantity} < 5, 'Order more', 'OK')` | Text |
| What's still owed, counting an empty Paid as 0 | `{Price} - COALESCE({Paid}, 0)` | Number |
| Days between two dates | `ELAPSED({Start}, {End}, 'days')` | Number |

Words go in single quotes; field names go in braces.

**What formulas can't do:** they don't know today's date, and can't add days to a date. To find
what's due or overdue, use a filter with a [date word](Filters.md#date-words). To set a date from
another one, use a [script](Scripts_and_Events.md).

`WEEKDAY({Start})` gives the day of the week of a date: `Mon` by default, or the full name with
`WEEKDAY({Start}, 'dddd')` (`Monday`).

`ELAPSED({Start}, {End}, 'minutes')` gives the time from one date or date-and-time to another:
`'seconds'`, `'minutes'` (the default), `'hours'` or `'days'`. It's blank if either date is
missing, and negative if the end is before the start.

**A simple task timer:** add *Start* and *End* date-and-time fields and an `ELAPSED` formula
field, then use each field's **Now** button to stamp the times. (For time added up over
several sessions, use a [Timer field](Reminders_and_Timers.md#timer-field) instead.)

A formula or function that can't be worked out, for example because a field is empty, simply
shows nothing.

## Location capture

A table with **Latitude**, **Longitude**, **Altitude** and **Accuracy** fields (added together
with **Geo Location**) shows a **Capture current location** button on its form, right after
them. Which fields they are is set in **Manage tables → Location fields**, so you can rename
them, or use decimal fields you already have.

- **On Android,** it fills all four from the phone's GPS.
- **On Linux** the button is greyed out: there's no location service to ask.
- **On Windows,** it fills them from the **Windows location service**, which works out where
  the PC is from the Wi-Fi networks it can see (or, without Wi-Fi, from its internet
  connection), so no GPS is needed. It's less exact than a phone: **Accuracy** (in meters)
  shows how close it is, often a street or a building with Wi-Fi, a town without. Altitude is usually
  left empty, since Windows doesn't measure it this way. Location must be allowed in **Windows
  Settings → Privacy & security → Location**, including **Let desktop apps access your
  location**. If it isn't, Windows usually offers to turn it on when you press the button;
  otherwise Secluse says where to turn it on.

If the table also has a text field named exactly **Map Location**, the button fills it with
the street address, **on Android only**. That uses Android's location service, which may
involve Google's servers; without a Map Location field, nothing leaves the phone. On Windows,
Map Location is left as it is: type the address yourself if you want one.

**To capture the location automatically,** turn on **Capture the location when a new record
opens** in **Manage tables → Location fields**. A new record, or a copy made with **Copy Record**,
then fills the location as soon as its form opens, without pressing the button. If the location
can't be read, you get the same message as from the button, and the record saves as usual. The
location alone doesn't count as a change: leaving an otherwise untouched new record still saves
nothing. Turn off **Carry value forward when copying** on the location fields, so a copy whose
capture fails is left empty rather than showing the previous record's place.

**Which fields are which:** fields added with **Geo Location** are set up already. For other
fields, choose them in **Manage tables → Location fields** (Latitude, Longitude, Altitude,
Accuracy and, optionally, Map Location). Until you do, fields with exactly these names are used.
