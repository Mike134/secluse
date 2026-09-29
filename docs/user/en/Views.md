# Views
Last Reviewed: 2026-09-28

Every table has a **Grid** (see [Tables and Records](Tables_and_Records.md)). You can add
**List** and **Kanban** views to any table, and the **Calendar** shows records from several
tables at once. Views reach every device.

## The view bar

The bar above a table shows **Grid**, its List and Kanban views, and its Filter Sets.

- **Right-click** (Windows) or **long-press** (Android) a view or Filter Set button for
  **Rename** and **Delete**.
- **Manage views** (the icon on the bar) reorders, renames, deletes and restores views.
- When there are more buttons than fit, the bar shows a scrollbar you can drag (on Android you
  can also swipe).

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

Once a table has at least one **Filter Set** (see
[Tables and Records](Tables_and_Records.md#filter-sets)), **Configure view** (the tune icon)
has a **Filter** choice: **None** (every record) or one of the table's Filter Sets. The choice
belongs to the view and reaches every device, so an *Active items* view and an *All items*
view of the same table each keep their own filter.

## Calendar

**Calendar** in the sidebar shows records from any tables with a date or date-and-time field,
by **Day**, **Week** or **Month**.

- **Lists** chooses which tables appear. It stays open while you make several changes; close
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
  on several lines instead of cutting them off. Both are per device.
- **Colors:** an entry takes its color from the table's Color field, if it has one.
- Weeks start on Monday.
