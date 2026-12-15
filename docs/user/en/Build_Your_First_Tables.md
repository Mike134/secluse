# Build Your First Tables, Step by Step
Updated: 2026-12-15

This page builds something real from nothing: a tracker for a small club's **members**, their
**membership types** and their **payments**. Follow it once, and you can build almost anything
else the same way: customers and orders, projects and tasks, plants and waterings.

You need no experience with databases. Stop after any part: what you have by then works.

- [Before you start: plan it](#before-you-start-plan-it)
- [Part 1: a list to choose from](#part-1-a-list-to-choose-from)
- [Part 2: the main table](#part-2-the-main-table)
- [Part 3: payments that belong to a member](#part-3-payments-that-belong-to-a-member)
- [Part 4: let Secluse do the adding up](#part-4-let-secluse-do-the-adding-up)
- [Part 5: payments on the member's form](#part-5-payments-on-the-members-form)
- [Part 6: who needs to renew?](#part-6-who-needs-to-renew)
- [Part 7: other ways to look at it](#part-7-other-ways-to-look-at-it)
- [Part 8: a button that does the work (optional)](#part-8-a-button-that-does-the-work-optional)
- [Make it your own](#make-it-your-own)
- [If something doesn't look right](#if-something-doesnt-look-right)

## Before you start: plan it

If you've kept this in a spreadsheet, it was probably one big sheet. In Secluse, each *kind of
thing* gets its own table, so you type each fact only once. Ask three questions:

| Question | For the club |
|---|---|
| **What kinds of things do I keep track of?** Each is a **table**. | Members, payments, membership types |
| **What do I want to know about each one?** Each is a **field**. | A member's name, email, phone, when they're paid until |
| **Does one have many of another?** The "many" side **belongs to** the "one" side. | One member has many payments, so each payment *belongs to* a member |

Then there's a fourth kind of link: **a short list you pick from**. A member's membership type
(Adult, Family, Student) is chosen from a list, and the list is a small table too, so each type
can carry its own fee.

**Make the tables in this order: lists first, then the main table, then what belongs to it.** A
field can only point at a table that already exists.

## Part 1: a list to choose from

1. Open **Settings → Tables and fields → New table**.
2. **Table name:** `Membership Types`.
3. Under **Initial fields**, add two fields. For each, type the **Field name**, choose its
   **Field type**, then press the large **+** to its right:

   | Field name | Field type |
   |---|---|
   | Name | Text |
   | Yearly Fee | Currency |

4. Press **Create Table**.
5. Open **Membership Types** in the sidebar (on Android, the drawer: the **☰** button at the top
   left). It says *No records yet*.
6. Press **Add Record** <img src="../images/new_record.png" alt="" width="22" align="absmiddle"> in the title bar. Type `Adult` and `60`, then leave the form with
   the back arrow. **There's no Save button: leaving the form saves it.**
7. Add two more the same way: `Family`, `100` and `Student`, `25`.

## Part 2: the main table

1. **Settings → Tables and fields → New table** again. **Table name:** `Members`.
2. Add these fields, pressing **+** after each:

   | Field name | Field type | Also choose |
   |---|---|---|
   | Name | Text | |
   | Email | Text | |
   | Phone | Text | |
   | Joined | Date | |
   | Membership | Choose one (dropdown lookup) | **Linked to table:** *Membership Types*. **Which field to show:** *Name* |
   | Paid Until | Date | |

   Leave **When the linked record is deleted** at **Block**: it stops you deleting a membership
   type that someone still has.
3. Press **Create Table**, open **Members** in the sidebar, and add two or three members. Use
   made-up ones if you like. **Membership** is a dropdown of the types you made. Give one of them
   a **Paid Until** two weeks from now, and another one a date last month, so there's something to
   find in Part 6.

**Already have the members in a spreadsheet?** Save it as a CSV file, open the Members table, and
use **Import from CSV** in the grid's title bar (see [Import and Export](Import_and_Export.md)).
Dropdowns such as Membership can't be imported, so choose those afterwards.

## Part 3: payments that belong to a member

1. **New table** once more. **Table name:** `Payments`.
2. Add these fields, pressing **+** after each:

   | Field name | Field type | Also choose |
   |---|---|---|
   | Member | Belongs to (parent record) | **Parent table:** *Members*. **Which field to show:** *Name* |
   | Date | Date | |
   | Amount | Currency | |

   When you choose the parent table, Secluse says what you've set up: *Each "Payments" record
   belongs to one "Members" record. A "Members" record can have many "Payments" records.*
3. Press **Create Table**.

**Now two finishing touches,** in **Settings → Tables and fields → Manage fields**. Choose
**Payments** at the top.

- **Fill in today's date by itself:** click **Date** in the list. In **Default (optional)**, type
  `Today`, then **Save**.
- **Add how it was paid:** press **Add a field**. **Field name:** `Method`. **Field type:** *Fixed
  list of options*. Press **Add option** three times and fill in **both boxes** of each, with the
  same word:

  | Stored value | Shown as |
  |---|---|
  | Cash | Cash |
  | Check | Check |
  | Card | Card |

  Then press **Add Field**. (An option with only one box filled in isn't kept.)

Open **Payments** and add a payment or two.

## Part 4: let Secluse do the adding up

Two fields on Members fill themselves in. In **Manage fields**, choose **Members**, and press
**Add a field** for each:

| Field name | Field type | Also choose |
|---|---|---|
| Yearly Fee | Show a value from a linked record | **Which link field:** *Membership*. **Which field on the linked table:** *Yearly Fee* |
| Total Paid | Calculate from child records | **Which children:** *Payments (via Member)*. **Aggregate:** *Sum*. **Which of the children's fields:** *Amount* |

Open **Members**. Each member now shows their fee and everything they've paid. You can't type in
these two: change a fee in Membership Types, or add a payment, and they follow.

## Part 5: payments on the member's form

Open a member (in the grid, **Open form** <img src="../images/icons/Open_Form.png" alt="" width="22" align="absmiddle"> at the end of the row). Their payments are already listed at the
bottom. To add one from here too, give the form a layout:

1. **Settings → Tables and fields → Manage tables**. Beside **Members**, press **Form layout** (on
   a phone it's in the **⋮** menu).
2. Press **Add** (the **+** at the top), then **Child records**.
3. **Child table:** *Payments*. Tick the **Columns** *Date*, *Amount* and *Method*. Press **OK**,
   then **Save**.

Open a member again. Their payments are in a small table with its own **Add**, which opens a
payment already filled in with that member.

## Part 6: who needs to renew?

1. Open **Members**, in **Grid**.
2. Open the column menu <img src="../images/icons/Column_Menu.png" alt="" width="22" align="absmiddle"> at the right of the **Paid Until** title, and choose **Set filter**.
3. Press **Add Filter**. The first box says *Paid Until*. Press the **Next n days** button under
   it, then change the 7 to 30, so the last box reads `Next 30 days`.
4. Press **Save as Filter Set...**, name it `Renew soon`, and **Save**. Then **Close**.

The grid now shows only those members, and **Renew soon** is a button in the bar above it. It stays
right as time passes: next month, it means the 30 days from then.

Make a second one for the people you missed: **Set filter** again, change the middle box to
**Less than** and the last to `Today`, and save it as `Overdue`.

**To see everyone again:** open **Set filter**, press **Clear Filters**, then **Close**.

## Part 7: other ways to look at it

**A list grouped by membership type:**

1. In the bar above the grid, press **New view** <img src="../images/icons/New_View.png" alt="" width="22" align="absmiddle">. Choose **List**, name it `By type`, and press **Create**.
2. The new view says it needs a Primary field. Press **Configure view**.
3. **Primary field (Line 1):** *Membership*. **Secondary field (Line 2):** *Name*. Tick **Group by
   primary field**, and under **Additional Line 2 fields** tick *Paid Until*. Press **Save**.

Each type is a heading you can open or close, with a count. Its members are under it: the type on
the first line, the name and date on the second.

**A board:** the same, choosing **Kanban**. **Group field (columns):** *Membership*. **Primary field
(card title):** *Name*. Drag a card to another column to change that member's type.

**A calendar of renewals:**

1. **Settings → Tables and fields → Manage tables**, and click **Members**. Under **Calendar
   field**, choose **Single date** and *Paid Until*; for **Calendar title**, *Name*. Press
   **Save**.
2. Open **Calendar** in the sidebar, press **Lists** <img src="../images/icons/Calendar_Lists.png" alt="" width="22" align="absmiddle">, tick **Members**, and press **Done**.

## Part 8: a button that does the work (optional)

When a member renews, you'd move *Paid Until* a year ahead and add a payment. A **script** can do
both from one button. You don't need to know how to program: copy this one.

**1. Make the button.** In **Manage fields**, choose **Members** and **Add a field**. **Field name:**
`Renew`. **Field type:** *Button (runs a script)*. **Button label:** `Renew for a year`. Press **Add
Field**.

**2. Write the script.** Open **Scripts** in the sidebar and press **+**. **Name:** `Renew a member`.
Paste this in the large box, then leave with the back arrow, which saves it:

```javascript
var today = localTime.iso().substring(0, 10);
var from = record.get('Paid Until') || today;
var until = (Number(from.substring(0, 4)) + 1) + from.substring(4);
record.set('Paid Until', until.replace('-02-29', '-02-28'));
record.save();
table('Payments').create({
  Member: [record.get('id')],
  Date: today,
  Amount: record.get('Yearly Fee')
});
notify(record.get('Name') + ' is paid until ' + record.get('Paid Until'));
```

**3. Connect them.** **Settings → Automation → Manage events**. **Table:** *Members*. Press **Add
binding**. **Event:** *Button clicked*. **Field:** *Renew*. **Script:** *Renew a member*. Press
**Add**.

**Try it on a made-up member.** Press **Renew for a year**: *Paid Until* moves a year ahead (a year
from today, if it was empty), and a payment of their yearly fee appears. Every press adds another
year and another payment, so press it once.

The script finds tables and fields by name. If you named yours differently, change the names in
quotes to match. More in [Scripts and Events](Scripts_and_Events.md).

## Make it your own

The same three shapes cover most things:

| You want to track | A list to choose from | The main table | What belongs to it |
|---|---|---|---|
| A club | Membership Types | Members | Payments |
| Repairs to a house | Contractors | Jobs | Expenses |
| A garden | Plant Types | Plants | Waterings |
| Vehicles | Service Types | Vehicles | Services |
| Students | Subjects | Students | Lessons |

Good next steps:

- **Be reminded** before a date: [Recurring reminders](Reminders_and_Timers.md#recurring-reminders).
- **Arrange the form** with sections, tabs and fields side by side:
  [Form layout](Forms.md#form-layout).
- **Calculate** one field from others: [Formulas](Field_Types.md#formulas).
- **Make a backup** before your real data goes in:
  [Protecting your data](Getting_Started.md#protecting-your-data).
- **Someone's private details?** Turn on encryption first: [Security](Security.md).

**Finished with the practice tables?** Delete them in **Manage tables**. Delete Payments first,
then Members, then Membership Types.

## If something doesn't look right

| What you see | Why, and what to do |
|---|---|
| **Add Field** or the **+** is grey | Something is still missing: a name, or the table the field points at. |
| A dropdown offers numbers instead of names | It's showing the record's number. In **Manage fields**, click the field and set **Which field to show** to the name. |
| The table you want to link to isn't in the list | It doesn't exist yet. Make it first. |
| *Calculate from child records* has no children to choose | The other table needs its **Belongs to** field first (Part 3). |
| You can't open a column menu or set a filter | An empty table shows only *No records yet*. Add a record first. |
| A new view is empty and asks for a field | Press **Configure view** and choose its fields (Part 7). |
| A field landed in the wrong place | In **Manage fields**, drag it by the handle on its right. |
| You chose the wrong field type | Click the field in **Manage fields** and change it. Your data isn't lost, but text already typed doesn't turn into links: choose those again. |
| The button does nothing | Check that its script is connected in **Manage events**, and its switch there is on. |
| A message names a script and shows an error | A table or field name in the script doesn't match yours. |

Still stuck? See [Support](Support.md).
