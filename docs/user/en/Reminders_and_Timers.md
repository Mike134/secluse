# Reminders and Timers
Last Reviewed: 2026-09-28

## Recurring reminders

A table gets recurring reminders automatically when it has all four of these fields, found by
their names:

- **Start** (Date & time): when the first occurrence is.
- **Timeframe** (a dropdown or fixed list): `Hourly`, `Daily`, `Weekly`, `Monthly`, `Yearly` or
  `Once` (capitals don't matter).
- **When:** the pattern within the timeframe. The form shows a picker for it:
  - **Repeat every** (1 to 30), for *every 2 days*, *every 2 weeks*, *every 3 months* and so on;
  - **Weekly** also needs a weekday;
  - **Monthly** also needs a day of the month, the last day of the month, or a position like
    *2nd Tuesday*.

  *When* isn't used for Hourly or Once. **For every other Friday:** Timeframe *Weekly*,
  Repeat every *2 weeks*, weekday *Friday*.
- **Notify** (Yes/No): a record only reminds you when this is on.

Two optional fields set how early the reminder comes:

- **Remind** (Whole number): how long before the occurrence. Empty or 0 means at the
  occurrence itself.
- **Remind Unit:** Minute(s), Hour(s), Day(s), Month(s) or Year(s). Months and years are
  real calendar months and years: *1 Month before March 15* is February 15, and *1 Year
  before* a birthday lands correctly every year, leap years included. Without this field,
  *Remind* is in minutes.

The notification names the record by its first field, for example *Appointments: Dentist*. If
a device was off for several occurrences, it shows the current one instead of all the missed
ones.

Reminders use the same background mechanism as scheduled scripts, which needs a one-time setup
on each device: see [Scripts and Events](Scripts_and_Events.md#running-in-the-background).

## Creating the next occurrence as its own record

A reminder always works from the same record: it doesn't create a new record for each
occurrence. If you'd like each occurrence as a separate record (to keep a history, or to change
one occurrence without touching the others), add a **Button (runs a script)** field and bind
this script to it (see [Scripts and Events](Scripts_and_Events.md)):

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
    notify('Already exists: "' + record.get('description') + '" on ' + next.start + '.');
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

This example is for an *Appointments* table with the fields Description, Start, Timeframe,
When, End and Status, and a *Status* table with a "none" record. Change the table and field
names to yours, using each field's **internal name** (shown in **Manage fields**). A name that
Secluse also uses for itself gets a number added, which is why *When* and *End* are `when_2`
and `end_2` here: check yours.

Pressing the button:
- creates a new record with Start (and End, if there is one) moved to the next occurrence,
  using the same rules as the reminders;
- sets its Status to "none", so the new occurrence starts fresh;
- does nothing if that occurrence already exists, and says so;
- leaves the original record as it is. Keeping or deleting old records is up to you.

Fields with **Carry value forward when copying** turned off start empty in the new record
(see [Field Formats](Field_Formats.md#field-options)).

**Doing it when you close an item:** with **Save as soon as this changes** on the Status field,
the same code can run from a **Field changed** script on Status, followed by `closeForm()`:
setting Status to *closed* then saves the record, creates the next occurrence and closes the
form in one pick.

## Timer field

For "how long did I spend on this" across several sessions (10 minutes now, 20 later: 30 in
total), add a field with the format **Timer (Start/Stop)**. It keeps a running total on the
record, without a history of each session.

- **In the form:** the total, in minutes (*1.1 min*), with **Start**/**Stop**. While it runs,
  it shows the time so far, updated every 30 seconds. On a new record, **Start** saves the
  record first.
- **In the grid:** the total, with a play/stop button.
- **It keeps running while Secluse is closed.** Stopping adds the time since it started.
- **It's stored in minutes,** so formulas, column footers and linked-record calculations can
  use it like any number. For hours, add a formula field `ROUND({time_spent} / 60, 2)` (with
  your field's internal name).
- **Reset:** the circular arrow next to Start/Stop in the form sets the total back to 0, and
  stops the timer if it's running (it asks first). It works on a saved record, in the form
  only.
- The total can't be typed over; only Start, Stop and Reset change it.
- **A hidden companion field**, *<name> (timer started)*, remembers when a running timer
  started. It never appears in the form, grid or views. **Manage fields** lists it: leave it
  alone, because deleting it stops the timer working.
- To have **Copy Record** or a *next occurrence* script start the timer at zero, turn off
  **Carry value forward when copying** on the Timer field.
- An existing field can't be changed into a Timer; add a new Timer field instead.

### Timers made with buttons and scripts

Before the Timer field existed, a timer could be built from two date and number fields and two
button scripts. Timers built that way keep working. For new tables, use the Timer field.
