# Field Formats
Last Reviewed: 2026-09-28

A field's format is chosen when you add it (**Settings → Tables and fields → Manage fields →
Add a field**, or in **New table**) and can be changed later in **Manage fields**. The format
decides how a value is shown and entered; changing it later never loses the data.

## The formats

| Format | What it does |
|---|---|
| Text | Plain text. As you type, it suggests values already used in the same column (turn *Autocomplete suggestions* off per field). |
| Whole number | A number without decimals. |
| Decimal number | A number with decimals, with an optional number of decimal places. |
| Yes/No | A checkbox in the grid and the form. |
| Date | A date, with a calendar picker and a **Today** button on the form. |
| Date & time | A date and time, with pickers and a **Now** button on the form. |
| Time (24-hour) | `HH:MM`, with a 24-hour clock picker. `9:5` becomes `09:05`. |
| Choose one (dropdown lookup) | Picks one record from another table. You choose the table, the field to show, and what happens when that record is deleted (see below). |
| Fixed list of options | A dropdown with a short list you type in yourself, such as Low / Medium / High. |
| Link to record(s) in another table | Links one or several records in another table, with the same delete choice. A link icon and picker in the grid, a list in the form. |
| Show a value from a linked record | Read-only: shows a field from the records a link points to. |
| Calculate from linked records | Read-only: the sum, average, minimum, maximum or count of a field across the linked records. |
| Currency | A number shown with a currency symbol and decimal places you choose. |
| Percentage | Typed and shown as a percentage (15), kept as a fraction (0.15) so calculations work. |
| Rating | Stars you tap, with a maximum you choose. |
| Link (URL) | A web address you can click. |
| Link to a file | **Browse** and **Open** buttons on the form. **Open** opens the file with its usual app, or a link such as `obsidian://…` in the app it belongs to. |
| Image | A picture: camera or gallery on Android, drag-and-drop or browse on Windows, with a preview. See [Hub and Sync](Hub_and_Sync.md#images) for how pictures reach other devices. |
| Color | A color, with a swatch and a picker. |
| Barcode / QR code | Text, with a camera **Scan** button on the Android form. |
| Calculated (formula) | Read-only: calculated from other fields. See [Formulas](#formulas). |
| Button (runs a script) | A button in the form and the grid that runs a script. See [Scripts and Events](Scripts_and_Events.md). |
| Timer (Start/Stop) | A running total of time spent. See [Reminders and Timers](Reminders_and_Timers.md#timer-field). |
| Geo Location | Not a format itself: it adds four decimal fields at once, Latitude, Longitude, Altitude and Accuracy. See [Location capture](#location-capture). |

**When a linked record is deleted** (dropdown lookups and links): **Block** stops the deletion
while something still points to it; **Cascade** deletes this record too; **Ignore** leaves this
record alone.

## Field options

- **Required:** the record can't be saved without a value. The form stays open until you
  fill it in or press **Cancel** (see [Forms](Forms.md#required-fields-and-values-that-arent-valid)).
- **Default value:** filled in for new records. Every format that isn't read-only can have
  one. A required field can't be added without a default.
- **Carry value forward when copying** (on by default): whether the value is copied by
  **Copy Record**, and by scripts that copy a record with `record.fields()` (such as the
  *Next occurrence* button in [Reminders and Timers](Reminders_and_Timers.md)). Turn it off for
  values that should start fresh each time: a status, a "done" checkbox, a timer's total. It
  only affects copies made afterward.
- **Save as soon as this changes** (dropdowns and Yes/No, off by default): picking a new value
  in the form saves the record straight away, so the field's **Field changed** scripts run
  without leaving the form. If a required field is still empty, nothing is saved until you
  fill it in. With the `closeForm()` script command, this turns a routine into one
  pick. For example, on an Agenda table: turn it on for Status, and bind a **Field changed**
  script to Status that creates the next occurrence when Status becomes *closed* and then
  calls `closeForm()`.

## Formulas

A **Calculated (formula)** field works out its value from other fields.

- **Arithmetic:** `+ - * /` and parentheses.
- **Joining text:** `||`, for example `{first} || ' ' || {last}`.
- **Comparisons:** `= != < <= > >=`
- **Functions:** `ROUND`, `IF`, `ABS`, `COALESCE`, `MIN`, `MAX`, `WEEKDAY`, `ELAPSED`.
- **Refer to a field** with `{field_name}`, its internal name, shown in **Manage fields** (not
  its label). Example: `IF({qty} = 0, 0, ROUND({total} / {qty}, 2))`.
- **Result type:** Number or Text. A number result has a decimal-places setting.

`WEEKDAY({field})` gives the day of the week of a date: `Mon` by default, or the full name with
`WEEKDAY({field}, 'dddd')` (`Monday`).

`ELAPSED({start}, {end}, 'minutes')` gives the time from one date or date-and-time to another:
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
them.

- **On Android,** it fills all four from the phone's GPS.
- **On Windows,** it fills them from the **Windows location service**, which works out where
  the PC is from the Wi-Fi networks it can see (or, without Wi-Fi, from its internet
  connection), so no GPS is needed. It's less exact than a phone: **Accuracy** (in meters)
  shows how close it is, often a street or a building with Wi-Fi, a town without. Altitude is usually
  left empty, since Windows doesn't measure it this way. Location must be allowed in **Windows
  Settings → Privacy & security → Location**, including **Let desktop apps access your
  location**; if it isn't, the button says so.

If the table also has a text field named exactly **Map Location**, the button fills it with
the street address, **on Android only**. That uses Android's location service, which may
involve Google's servers; without a Map Location field, nothing leaves the phone. On Windows,
Map Location is left as it is: type the address yourself if you want one.

The fields are recognized by their names: rename one, and the button disappears until the name
matches again.
