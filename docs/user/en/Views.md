# Views
Last Reviewed: 2026-11-29

Views provide different ways of looking at a table's records. Every table has a **Grid**; you can add
**List** and **Kanban** views to any table, and the **Calendar** shows records from several
tables at once. Views reach every device. To show only some records in a view, use
[Filters](Filters.md).

## The View Bar

The bar above a table shows **Grid**, its List and Kanban views, its script buttons, and its
Filter Sets, in that order.

- **New view** <img src="../images/icons/New_View.png" alt="" width="22" align="absmiddle"> (after the view
  buttons) adds a List or Kanban view.
- **Right-click** (Windows) or **long-press** (Android) a View or Filter Set button for
  **Rename** and **Delete** options.
- **Manage views** <img src="../images/icons/Manage_Views.png" alt="" width="22" align="absmiddle"> provides reorder, rename, delete and restore options for views and, in their own section, Filter Sets.
- **Configure view** <img src="../images/icons/Configure_View.png" alt="" width="22" align="absmiddle"> (List and Kanban, next to Manage views) sets the open view's fields, sorting, grouping, Filter and Form, and for a List view its **Style** (see [Styles](Styles.md)).
- **Script buttons** run a script on the records the open view shows. They're made in
  **Manage events** with the **View bar button** event, and appear in every view of the table:
  see [View bar buttons](Scripts_and_Events.md#view-bar-buttons). Right-click or long-press one
  to open **Manage events**.
- When there are more buttons than fit, the bar shows a scrollbar you can drag (on Android you
  can also swipe).

## Grid

Spreadsheet-style: one row per record, one column per field. Click a cell to select it and
again (or double-click) to edit it; every grid edit is saved straight away (see
[Editing a record](Tables_and_Records.md#editing-a-record)). A Color cell has its swatch and **Pick a color**
while you edit it, as in the form; type a hex value such as `#3366CC`, or pick one.

- **The toolbar** has **Import from CSV** <img src="../images/icons/Import_from_CSV.png" alt="" width="22" align="absmiddle"> and **Export to CSV** <img src="../images/icons/Export_to_CSV.png" alt="" width="22" align="absmiddle"> (see
  [Import and Export](Import_and_Export.md)) and **Restore default view** <img src="../images/icons/Restore_Default_View.png" alt="" width="22" align="absmiddle">, which resets column
  widths, order, sort and filter on this device.
### Arranging columns

- **Sort:** click a column's title; click again to reverse, and once more to stop sorting
  (**F4** on Windows does the same). Text sorts ignoring capitals, so *apple* comes before *Banana*;
  numbers sort by value.
- **Move a column:** drag its title left or right.
- **Resize a column:** drag the right edge of its title. **Auto fit** in the column menu sizes
  it to its contents.
- **A column with a filter** shows a small filter icon next to its title (see
  [Filters](Filters.md)).

### The column menu

The column menu <img src="../images/icons/Column_Menu.png" alt="" width="22" align="absmiddle"> at the right of each column's title offers:

| Item | Does | Offered on |
|---|---|---|
| **Freeze to start** / **Freeze to end** / **Unfreeze** | Keeps the column in view at the left (or right) while the rest scrolls. | Every column |
| **Auto fit** | Sizes the column to its contents. | Every column |
| **Hide column** | Hides it on this device. **Set columns** brings it back. | Every column |
| **Set columns** | A list of every column with a box to show or hide each. | Every column |
| **Set filter** / **Reset filter** | Opens **Filters** for this column; **Reset filter** clears every filter (see [Filters](Filters.md)). | Every column |
| **Wrap text** | Shows long values on several lines instead of cutting them off. | Text and number columns |
| **Group by this column** / **Ungroup** | Groups the rows by this column's values, with a row per group you can expand or collapse; one column at a time. | Every column |
| **Filter by value…** | Pick one of the dropdown's choices to show only those records. | Dropdowns |
| **Set column footer…** | Adds a line under the column with its **Sum**, **Average**, **Min**, **Max** or **Count** (of the records showing, after any filter); **None** removes it. | Number, currency and percentage columns |
| **Use Color** / **Stop using color** | Colors each row's text (or its background, or both, as the table's [style](Styles.md#grid) says) with the record's color: from a **Color** field, or from a dropdown whose list has a Color field (a *Status* list with a color per status, for example). | Color fields, and dropdowns |

All of these are kept **per device**: arranging a grid on your PC doesn't change it on your
phone. Keyboard shortcuts for the grid are in
[Keyboard Shortcuts](Keyboard_Shortcuts.md).

## List

Records in a list, grouped by one field, with two levels of sorting, an optional extra line
under each record, and groups you can expand or collapse.

- **Group by date only** (in **Configure view**, when grouping by a date-and-time field)
  groups records by day instead of by exact time. Within a day, records stay in time order.

## Kanban

A board: one **Fixed list of options** or **dropdown lookup** field becomes the columns, and
you drag cards between columns to change that field. Records with an empty value go in
**(none)**, and a value that isn't one of the options gets a column of its own, so no record
is hidden.

- **Column order:** at first, **(none)** comes first, then the options in their own order (for a
  lookup, the order set by the lookup table's **Sort by** in **Manage tables**).
- **To move a column,** drag its title: on Windows, click and drag; on Android, long-press,
  then drag. The view remembers its own order on every device; other views and the field's
  dropdowns keep theirs. An option added later appears at the end.
- **Reset column order** in **Configure view** goes back to the options' own order. Choosing a
  different **Group field** starts from that field's own order.
- **Hide empty columns** in **Configure view** shows only columns with cards. While you drag a
  card, every column shows, so you can still drop it into an empty one.
- **Card color** in **Configure view**: a Color field, or a dropdown lookup (its list's colors),
  gives each card its record's color. The view's [style](Styles.md#kanban) says whether that
  colors an edge down the card (the default), the whole card or its title.
- **Style** in **Configure view**: how the cards and columns look. **Table's style** uses the
  table's. See [Styles](Styles.md#kanban).

## Filters in List and Kanban views

**Configure view** <img src="../images/icons/Configure_View.png" alt="" width="22" align="absmiddle"> has a **Filter** choice once the table has a Filter Set:
**None**, or one of the table's Filter Sets, kept with the view on every device. See
[Filter Sets](Filters.md#filter-sets).

## Forms in List, Kanban and Calendar views

When a table has [more than one form](Forms.md#several-forms), **Configure view** has a **Form**
choice: the default form, or another, used when this view adds or opens a record. It's kept
with the view on every device. The Calendar chooses one per table in its **Lists** panel (see
[Calendar](#calendar)).

## Calendar

**Calendar** <img src="../images/icons/Calendar.png" alt="" width="22" align="absmiddle"> in the sidebar shows records from any tables with a date or date-and-time field,
by **Day**, **Week** or **Month**.

- **Lists** <img src="../images/icons/Calendar_Lists.png" alt="" width="22" align="absmiddle"> chooses which tables appear. It stays open while you make several changes; close
  it with **Done**.
- **A Filter** appears under each chosen table that has Filter Sets: **None**, or a Filter Set
  applied as it would be in the grid. This choice is kept per device.
- **A Form** appears under each chosen table that has more than one form: the one an entry
  opens with. This choice is kept with the calendar on every device.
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
- **Style:** each entry looks as its table's [style](Styles.md#calendar) says. **Style** at the
  top of **Lists** can give the whole calendar one style instead. This choice is kept with the
  calendar on every device.
- Weeks start on Monday.
