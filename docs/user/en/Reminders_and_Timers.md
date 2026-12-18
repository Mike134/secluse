# Reminders and Timers
Updated: 2026-12-17

## Recurring reminders

A table gets recurring reminders when it has a Start, a Timeframe and a Notify field. Choose
which fields they are in **Manage tables → Recurring reminders** (once chosen, renaming them
doesn't matter); a table that hasn't had them chosen uses the fields with exactly these names:

- **Start** (Date & time, or Date): when the first occurrence is. A Start with only a date,
  such as a renewal date, reminds at 9:00 on the day unless the record has a Remind Time.
- **Timeframe** (a dropdown or fixed list): `Hourly`, `Daily`, `Weekly`, `Monthly`,
  `Quarterly` (every 3 months), `Biannual` (every 6 months), `Yearly` or `Once` (capitals
  don't matter).
- **Notify** (True/False): a record only reminds you when this is on.
- **When** (Text, optional): the pattern within the timeframe. The form shows a picker for it:
  - **Repeat every** (1 to 30), for *every 2 days*, *every 2 weeks*, *every 3 months* and so on;
  - **Weekly** also has a weekday, which is Start's own until you choose another;
  - **Monthly** also has a day of the month (Start's own until you choose another), the last
    day of the month, or a position like *2nd Tuesday*;
  - **If finished late, the next one is**, for every timeframe but Once: which occurrence
    follows an entry you finish late. See
    [When you finish one late](#when-you-finish-one-late).

  Hourly, Quarterly and Biannual have no pattern, only *If finished late, the next one is*. Once uses no
  When at all. **For every other Friday:**
  Timeframe *Weekly*, Repeat every *2 weeks*, weekday *Friday*. Without a When field, each
  occurrence falls on Start's own weekday or day of the month.

Three optional fields set when the reminder comes:

- **Remind** (Whole number): how long before the occurrence. Empty or 0 means at the
  occurrence itself.
- **Remind Unit:** Minute(s), Hour(s), Day(s), Month(s) or Year(s). Months and years are
  real calendar months and years: *1 Month before March 15* is February 15, and *1 Year
  before* a birthday lands correctly every year, leap years included. Without this field,
  *Remind* is in minutes.
- **Remind Time** (Time): the time of day the reminder comes, when Remind is in days, months
  or years, or empty. *Remind 1 Day(s)* and *Remind Time 08:00* on a 14:00 appointment reminds
  at 08:00 the day before. Minutes and hours already give an exact time, so Remind Time isn't
  used with them. Empty means the occurrence's own time (9:00 for a Start with only a date).

The notification names the record by its first field, for example *Appointments: Dentist*. If
a device was off for several occurrences, it shows the current one instead of all the missed
ones. Click or tap the notification to open the record.

- **On Windows** a reminder stays on screen until you close it, snooze it or click it.
- **On Linux** a reminder is an urgent desktop notification, with **Snooze**; most desktops keep
  it on screen until you close it.
- **On Android** reminders pop up on screen, and have their own **Reminders** notification
  setting, separate from script notifications.
  - Secluse asks for permission to show notifications the first time a reminder is due. If you
    said no, turn them on in Android's **Settings → Apps → Secluse → Notifications**: without
    it, reminders never show.
  - A reminder added or changed on another device reaches the phone within seconds, with
    Secluse closed too, as long as the phone stays connected to the hub (see
    [Hub and Sync](Hub_and_Sync.md#staying-connected-with-secluse-closed)). The same goes for a
    PC.

Each occurrence reminds once on each device. A newly paired device doesn't repeat reminders that
were due before it joined. If you change Remind, Remind Unit or Remind Time
after it has reminded you, it reminds you again at the new time, as long as that is later than
when it reminded you: change *Remind 10 Day(s)* to *5 Day(s)* and it comes back 5 days before.

### Snoozing a reminder

To be reminded again later, snooze it:

- **From the notification:** choose **Snooze…**. Secluse opens a small Snooze dialog for that
  record.
- **From the record:** a table with reminders has a **Snooze reminder** box in the form, under
  its reminder fields.

Either way, enter a number and choose **Minutes**, **Hours**, **Days**, **Weeks** or **Months**
(Minutes unless you choose otherwise), then **Snooze**. The form then shows **Snoozed until**
and the date and time, with **Cancel snooze** to undo it.

- **On every device:** a snooze syncs, so the reminder stays quiet on all your devices and comes
  back on each of them at the snooze time.
- **Even past the date:** snoozing a reminder 10 days before a renewal for 2 weeks still
  reminds you after 2 weeks, even though the renewal date has gone by.
- **The next occurrence reminds as usual:** a snooze is over once it has reminded you.

Snoozing doesn't run the record's scripts. It is kept in a hidden field the table gets the first
time one of its records is snoozed.

**For example, renewal reminders in a subscriptions table** with a *Next Date* (Date) and a
*Period* dropdown: add a **True/False** field *Notify*, a **Whole number** field *Remind* and a
fixed-list *Remind Unit* (Minute(s), Hour(s), Day(s), Month(s), Year(s)) and a **Time** field
*Remind Time*. In **Manage tables → Recurring reminders** choose *Next Date* for Start, *Period*
for Timeframe, and Notify, Remind, Remind Unit and Remind Time. A monthly subscription renewing
on the 4th, with Notify on, Remind *3 Day(s)* and Remind Time *07:30*, then reminds at 07:30 on
the 1st of every month.

Reminders use the same background mechanism as scheduled scripts, which needs a one-time setup
on each device: see [Scripts and Events](Scripts_and_Events.md#running-in-the-background).
With [encryption](Security.md#reminders-and-scheduled-scripts) on, Secluse hands them to
Windows or Android ahead of time instead, so they still come while it's locked. Linux takes
none ahead: there, reminders come while Secluse is open and unlocked, or with **Let the keyring
hold the key for background tasks** on.

## Creating the next occurrence as its own record

A reminder always works from the same record: it doesn't create a new record for each
occurrence. If you'd like each occurrence as a separate record (to keep a history, or to change
one occurrence without touching the others), add a **Button (runs a script)** field and bind
this script to it (see [Scripts and Events](Scripts_and_Events.md)):

```javascript
var next = record.nextOccurrence('Start', 'Timeframe', 'When', 'End');

if (next === null) {
  notify('No further occurrences for "' + record.get('Description') + '".');
} else {
  var existing = table('Appointments').find({
    Description: record.get('Description'),
    Start: next.start
  });

  if (existing.length > 0) {
    notify('Already exists: "' + record.get('Description') + '" on ' + next.start + '.');
  } else {
    var copy = record.fields();
    delete copy.id;
    copy.Start = next.start;
    copy.End = next.end;
    copy.Status = 'none';

    table('Appointments').create(copy);

    // Only the newest record reminds you.
    record.set('Notify', false);
    record.save();

    notify('Created next occurrence: ' + next.start);
  }
}
```

This example is for an *Appointments* table with the fields Description, Start, Timeframe,
When, End, Status and Notify, where Status is a dropdown with a *none* choice. Change the table
and field names to yours, as they appear on the form.

**Why Notify is turned off on the original:** every record with Notify on is a recurring
reminder of its own. If the original kept Notify on, a *Daily* item would remind you once for
every copy you have made, every day.

Pressing the button:
- creates a new record with Start (and End, if there is one) moved to the next occurrence,
  using the same rules as the reminders;
- skips the occurrences you missed, unless the record's When says otherwise (see
  [When you finish one late](#when-you-finish-one-late)). Completing an entry on its day or
  early always creates the next one;
- sets its Status to "none", so the new occurrence starts fresh;
- does nothing if that occurrence already exists, and says so;
- turns Notify off on the original record and otherwise leaves it as it is. Keeping or
  deleting old records is up to you.

### When you finish one late

**If finished late, the next one is** in a record's When decides which occurrence follows:

- **Today or later** (the usual choice): the ones you missed are skipped. If the entry also falls
  on today, you still get today's. Good for a medicine.
- **After today:** the ones you missed are skipped, and finishing late counts for today too. Good
  for a chore: yesterday's dishes, done this morning, don't come back until tomorrow.
- **The next one missed:** nothing is skipped. You get the occurrence right after the record's
  own, even if that's in the past.

For example, finished on Friday the 18th:

| Record | Today or later | After today | The next one missed |
|---|---|---|---|
| Daily, for Wednesday the 16th | Friday the 18th | Saturday the 19th | Thursday the 17th |
| Every 3 days, for Tuesday the 15th | Friday the 18th | Monday the 21st | Friday the 18th |
| Every Friday, for the 11th | Friday the 18th | Friday the 25th | Friday the 18th |
| Every Monday, for the 7th | Monday the 21st | Monday the 21st | Monday the 14th |

The first two differ only when the record also falls on the day you finish it. Each keeps the
record's own time of day and its own rhythm. Hourly records go by the hour instead: **This hour or
later** and **After this hour**.

The choice is copied to each new record, so you set it once for a series. The When column shows
*after today* or *keeps missed* when it isn't the usual one. Up to version 2.2.3 this was a
checkbox, **Skip missed occurrences**: records that had it on say *Today or later*, and those that
had it off say *The next one missed*. Update Secluse on all your devices before choosing *After
today*: changing a record's When on an older version loses the choice.

A script can decide for itself with an extra option, whatever the record says: `{skipToday: true}`
for *After today*, or `{skipMissed: false}` for *The next one missed*. For example:
`record.nextOccurrence('Start', 'Timeframe', 'When', 'End', {skipToday: true})`.

### Doing more with a script

Fields with **Carry value forward when copying** turned off start empty in the new record
(see [Field Types](Field_Types.md#field-options)).

**Doing it when you close an item:** with **Save as soon as this changes** on the Status field,
the same code can run from a **Field changed** script on Status, followed by `closeForm()`:
setting Status to *closed* then saves the record, creates the next occurrence and closes the
form in one pick.

**Cancelling a recurring item:** when you cancel one occurrence, you may or may not want the
series to end. A script can ask with `confirm()`. This **Field changed** script on Status
treats *cancelled* like *closed*, but first asks whether to stop repeating:

```javascript
var status = record.get('Status');

if (status === 'closed' || status === 'cancelled') {
  record.set('Notify', false);
  record.save();

  var next = record.nextOccurrence('Start', 'Timeframe', 'When', 'End');

  if (next !== null && status === 'cancelled' &&
      confirm('Also cancel future occurrences of "' + record.get('Description') + '"?',
              {yes: 'Cancel the series', no: 'Just this one'})) {
    next = null; // the series ends here
  }

  if (next !== null) {
    var existing = table('Appointments').find({
      Description: record.get('Description'),
      Start: next.start
    });
    if (existing.length === 0) {
      var copy = record.fields();
      delete copy.id;
      copy.Start = next.start;
      copy.End = next.end;
      copy.Status = 'none';
      copy.Notify = true;
      table('Appointments').create(copy);
      notify('Created next occurrence: ' + next.start);
    }
  }
  closeForm();
}
```

- **Cancel the series:** no next occurrence is created, so the cancelled one is the last.
  Occurrences you created earlier stay as they are.
- **Just this one:** the next occurrence is created, as when you close the item.
- **Closing the question any other way** (Back, Escape, a tap outside it) answers **No**.
- **A question needs a screen:** a script that runs in the background (on a schedule, or when
  a form closes) gets **No** straight away, without asking.
- A script waits as long as the question is open; that time doesn't count toward its
  5-second limit. One run can ask up to 10 questions.

## Timer field

For "how long did I spend on this" across several sessions (10 minutes now, 20 later: 30 in
total), add a field of the type **Timer (Start/Stop)**. It keeps a running total on the
record, without a history of each session.

- **In the form:** the total, in minutes (*1.1 min*), with **Start**/**Stop**. While it runs,
  it shows the time so far, updated every 30 seconds. On a new record, **Start** saves the
  record first.
- **In the grid:** the total, with a play/stop button.
- **It keeps running while Secluse is closed.** Stopping adds the time since it started.
- **It's stored in minutes,** so formulas, column footers and linked-record calculations can
  use it like any number. For hours, add a formula field `ROUND({Time Spent} / 60, 2)`, with
  your Timer field's name (see [Formulas](Field_Types.md#formulas)).
- **Reset:** the circular arrow next to Start/Stop in the form sets the total back to 0, and
  stops the timer if it's running (it asks first). It works on a saved record, in the form
  only.
- The total can't be typed over; only Start, Stop and Reset change it.
- **A hidden companion field**, *<name> (timer started)*, remembers when a running timer
  started. It never appears in the form, grid or views. **Manage fields** lists it: leave it
  alone, because deleting it stops the timer working.
- **In a script:** the Timer field holds the total in minutes, and *<name> (timer started)* holds
  when it started (`YYYY-MM-DD HH:MM:SS`, local time), or nothing when it's stopped. To stop it
  from a script, add the minutes since that moment to the total and set the companion to `null`.
  To start it, set the companion to `localTime.iso()`.
- **Scripts on Start and Stop:** in **Manage events**, bind a script to **Timer started** or
  **Timer stopped** and choose the Timer field. They run when **Start** or **Stop** is clicked,
  in the form or the grid; **Reset** runs neither. See the example below.
- To have **Copy Record** or a *next occurrence* script start the timer at zero, turn off
  **Carry value forward when copying** on the Timer field.
- An existing field can't be changed into a Timer; add a new Timer field instead.


### Example: a log of each session

The Timer keeps only the total. To keep a row for every session as well, on a *Tasks* table
with a Timer field *Time Spent*:

1. On *Tasks*, add a **Date and time** field *Session Start*.
2. Add a table *Time Log* with a **Text** field *Task* and **Date and time** fields *Start* and
   *End*.
3. In **Manage events** for *Tasks*, bind this script to **Timer started** (*Time Spent*):

   ```javascript
   record.set('Session Start', localTime.iso());
   record.save();
   ```

4. And this one to **Timer stopped** (*Time Spent*):

   ```javascript
   table('Time Log').create({
     Task: record.get('Name'),
     Start: record.get('Session Start'),
     End: localTime.iso(),
   });
   ```

Each Start and Stop now adds a row to *Time Log*. For each session's length, add a formula
field `ELAPSED({Start}, {End}, 'minutes')` to *Time Log* (see [Formulas](Field_Types.md#formulas)). Use the name of your own task field in place
of *Name*.
