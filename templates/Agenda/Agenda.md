# Agenda

Tasks, appointments, occasions and holidays, with reminders, repeats, a timer, and Today, Next 7, Overdue and Calendar views.

- **Download:** [Agenda.secluse-pack](https://secluse.app/packs/Agenda/Agenda.secluse-pack)
- **Made by:** Secluse
- **Reviewed:** 2026-12-17 (version 3)
- **Rate it:** [discussion](https://github.com/Mike134/secluse/discussions/1)
- **Pack hash (SHA-256):** `756e218dd35c819061569216680671da8ec1ab0d04d4a07783412673f5c7916b`

## How to use

Keep tasks, appointments, occasions and holidays in one place. An entry has a Start, an End if it needs one, and a Timer for the time you spend on it.

Filter Sets do most of the work: Calendar, Today, Tomorrow, Next 7, Overdue and Not Closed. Apply any of them in the Grid. Calendar chooses what the Calendar shows. Today, Next 7 and Not Closed are also List views, grouped by date and in time order. All but Calendar leave out entries that are closed or cancelled, so you see what's still to do. Two Kanban views arrange entries by Priority and by Status; drag a column's title to put them in your order.

For an entry that repeats, set its When. Next Occurrence creates the next entry straight away; otherwise it's created when you set the Status to closed. Secluse never makes the same entry twice. Occurrences you missed are skipped: a daily entry for the 18th closed on the 20th creates the 20th, not the 19th. To change that, use "If finished late, the next one is" in the entry's When: choose After today for a chore whose late finish also counts for today, or The next one missed to get every one.

Setting the Status to cancelled works like closed: the timer stops and keeps its time, the reminder stops and the form closes. For an entry that repeats, Secluse asks whether to cancel the series or just this one.

Set a reminder to be told some time before the Start.

The two scripts, Agenda - Status Change and Agenda - Create Next Occurrence, arrive turned off. Read them, then turn their events on in Settings, Automation, Manage events.

## What's in it

- **Agenda** (3 records): Activity, Event Type, Start, Day, End, Time Spent, Status, Next, Timeframe, When, Priority, Tag, Domain, Notify, Remind, Remind Unit, Location, File, Link, Note, Status Change
- **Event Type** (5 records): Event Type, Description, Active, Position, Color
- **Status** (11 records): Status, Description, Active, Position, Color
- **Time Frame** (9 records): Period, Unit, Multiplier, Description, Active, Position, Color, Per Year
- **Priority** (5 records): Priority, Description, Active, Position, Color
- **Domain** (4 records): Domain, Description, Active, Position, Color
- **Unit** (15 records): Unit, Abbreviation, Description, Active, Position, Color
- **Scripts** (they arrive turned off): Agenda - Create Next Occurrence, Agenda - Status Change

[How to import a pack](../README.md#how-to-import-a-pack)
