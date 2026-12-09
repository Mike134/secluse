# Subscription Tracker

Every repeating cost, what it adds up to in a year, and what to keep or cancel.

- **Download:** [Subscription Tracker.secluse-pack](https://secluse.app/packs/Subscription%20Tracker/Subscription%20Tracker.secluse-pack)
- **Made by:** Secluse
- **Reviewed:** 2026-11-30
- **Rate it:** [discussion](https://github.com/Mike134/secluse/discussions/3)
- **Pack hash (SHA-256):** `2bf697173523a7595d96cb537634acdfe9918faa0973a8de209106c8397f26ad`

## How to use

Keep every repeating cost in one list and see what they add up to.

Add each subscription with its Cost and Time Frame (monthly, yearly and so on); Yearly Cost works out what it costs in a year, and the column footers give the totals. Class sorts subscriptions by kind, Importance says how much each matters and Disposition what to do about it: keep, review or cancel. Payment Source is the card or account it's paid from; it starts empty, so add your own.

When you change Last Date, the Last Date Changed script works out Next Date from the Time Frame. It arrives turned off: read it, then turn its event on in Settings, Automation, Manage events.

## What's in it

- **Subscription Tracker** (3 records): Subscription, Domain, Used By, Class, Period, Count, Cost, Yearly Cost, Payment Source, Importance, Disposition, Last Review, Start Date, Last Date, Next Date, Link, Active, Notify, Remind, Remind Unit, Remind Time, Note
- **Domain** (4 records): Domain, Description, Active, Position, Color
- **Class** (5 records): Class, Description, Active, Position, Color
- **Time Frame** (9 records): Period, Unit, Multiplier, Description, Active, Position, Color, Per Year
- **Payment Source**: Name, Type, Description, Active, Position, Color
- **Importance** (5 records): Importance, Description, Active, Position, Color
- **Disposition** (4 records): Disposition, Description, Active, Position, Color
- **Account Type** (8 records): Account Type, Abbreviation, Description, Active, Position, Color
- **Unit** (15 records): Unit, Abbreviation, Description, Active, Position, Color
- **Scripts** (they arrive turned off): Last Date Changed

[How to import a pack](../README.md#how-to-import-a-pack)
