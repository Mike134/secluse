# Views
Last Reviewed: 2026-10-03

Views provide different ways of looking at a table's records. Every table has a **Grid**; you can add
**List** and **Kanban** views to any table, and the **Calendar** shows records from several
tables at once. Views reach every device. To show only some records in a view, use
[Filters](Filters.md).

## The View Bar

The bar above a table shows **Grid**, its List and Kanban views, and its Filter Sets.

- **New view** <img src="../images/icons/New_View.png" alt="" width="16"> (after the view
  buttons) adds a List or Kanban view.
- **Right-click** (Windows) or **long-press** (Android) a View or Filter Set button for
  **Rename** and **Delete** options.
- **Manage views** <img src="../images/icons/Manage_Views.png" alt="" width="16"> provides reorder, rename, delete and restore view options.
- When there are more buttons than fit, the bar shows a scrollbar you can drag (on Android you
  can also swipe).

## Grid

Spreadsheet-style: one row per record, one column per field. Click a cell to select it and
again (or double-click) to edit it; every grid edit is saved straight away (see
[Editing a record](Tables_and_Records.md#editing-a-record)).

- **The toolbar** has **Import from CSV** <img src="../images/icons/Import_from_CSV.png" alt="" width="16"> and **Export to CSV** <img src="../images/icons/Export_to_CSV.png" alt="" width="16"> (see
  [Import and Export](Import_and_Export.md)) and **Restore default view** <img src="../images/icons/Restore_Default_View.png" alt="" width="16">, which resets column
  widths, order, sort and filter on this device.
- **The column menu** <img src="../images/icons/Column_Menu.png" alt="" width="16"> offers: resize, hide, freeze left
  or right, sort, filter, **Group by this column**, **Wrap text**, **Set column footer…** (sum,
  average, minimum, maximum or count), and, for dropdown columns, **Filter by value…**.

Column layout, sort, filter, grouping and footers are kept **per device**: arranging a grid on
your PC doesn't change it on your phone. Keyboard shortcuts for the grid are in
[Keyboard Shortcuts](Keyboard_Shortcuts.md).

## List

Records in a list, grouped by one field, with two levels of sorting, an optional extra line
under each record, and groups you can expand or collapse.

- **Group by date only** (in **Configure view**, when grouping by a date-and-time field)
  groups records by day instead of by exact time. Within a day, records stay in time order.

## Kanban

A board: one **Fixed list of options** or **dropdown lookup** field becomes the columns, and
you drag cards between columns to change that field. Records with an empty or unknown value
get a column of their own, so none is hidden.

## Filters in List and Kanban views

**Configure view** <img src="../images/icons/Configure_View.png" alt="" width="16"> has a **Filter** choice once the table has a Filter Set:
**None**, or one of the table's Filter Sets, kept with the view on every device. See
[Filter Sets](Filters.md#filter-sets).

## Calendar

**Calendar** <img src="../images/icons/Calendar.png" alt="" width="16"> in the sidebar shows records from any tables with a date or date-and-time field,
by **Day**, **Week** or **Month**.

- **Lists** <img src="../images/icons/Calendar_Lists.png" alt="" width="16"> chooses which tables appear. It stays open while you make several changes; close
  it with **Done**.
- **A Filter** appears under each chosen table that has Filter Sets: **None**, or a Filter Set
  applied as it would be in the grid. This choice is kept per device.
- **Where an entry goes:** each table's **Calendar field** (**Settings → Tables and fields →
  Manage tables**): a single date, or a start and end date for a range. If it's never set, the
  first date field is used.
- **Entry titles:** the table's **Calendar title** field (also in **Manage tables**), or the
  table's first field if none is chosen.
- **Times:** when the calendar field is a **Date & time** field, the time goes in front of the
  title (*09:00 Physical Therapy*), and a day's entries are sorted by time, with untimed ones
  first.
- **Text size and wrapping:** **Settings → Appearance → Calendar** sets the entry text size (in
  month view it also sizes the day numbers) and **Wrap entry text**, which shows long entries
  on several lines instead of cutting them off. *Both are per device*.
- **Colors:** an entry takes its color from the table's Color field, if you provided one.
- Weeks start on Monday.
