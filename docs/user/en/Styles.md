# Styles
Last Reviewed: 2026-11-22

A **style** is the look of your records: the labels and values on a form, the grid's headers,
cells and row colors, and the List view's entries and group headers. You save a style with a
name and choose it for a table, a view or a form.

The **theme** (Settings → Appearance) is the look of the app itself: the accent, background,
sidebar, font and light or dark. A style sits on top of it, and anything a style leaves
unset comes from the theme. A new, empty style looks exactly like Secluse without one.

## Which style is used

1. A **List view** or a **form** that names its own style uses that one.
2. Otherwise the **table's** style, if it has one.
3. Otherwise **Default**.

Only one style is used at a time: a view's own style replaces the table's, it doesn't add to
it. To make a small change for one view, **Duplicate** the table's style and change the copy.

**Default** is always there. You can change and rename it, but not delete it. When you first
start a version with styles, your old **Row colors** settings are moved into Default, so
nothing changes on screen.

## The Styles list

Settings → Appearance → **Styles** lists your styles and which tables use them.

- **New style:** give it a name and start **Empty** or from a starter: **Compact** (closer
  fields, shorter grid rows), **Bold labels** (bold field names, grid headers and group
  headers) or **Boxed fields** (fields drawn in an outlined box).
- **⋮ → Rename**, **Duplicate** or **Delete**. Deleting a style that tables, views or forms
  use sends them back to Default.
- Tap a style to change it.

## Changing a style

The style's screen has three tabs, **Form**, **Grid** and **List**, and a **Preview** of that
tab's area. The preview's **Light / Dark** switch shows the style on a light or a dark theme,
so you can check it reads well on both. Every change is saved as you make it.

### Text

Each text item (field labels, values, grid headers…) opens to the same settings:

| Setting | What it does |
|---|---|
| **Font** | **Choose…** a font, or **Theme font**. |
| **Size** | A percentage of the item's normal size, 50–300%. Because it's a percentage, one style suits a phone and a large monitor; each device's own **Font size** still sets the overall size. |
| **Text color** | The text's color. |
| **Background color** | A highlight behind the text itself. |
| **Bold**, **Italic**, **Underline** | Each box goes from a dash (as the theme draws it) to ticked (on) to empty (off), then back to the dash. **Off** matters for text the theme already draws bold, such as grid headers. |
| **All caps** | Shows the text in capitals (labels, headings and headers). |

A color shows **Theme** when it's unset; **×** sets it back. **Reset … to the theme** clears
every setting of that item.

### Form

| Item | What it is |
|---|---|
| **Labels** | Every field name on the form, including the text beside a switch or a checkbox (such as **Skip missed occurrences**). A field with a problem still shows its label in red. |
| **Values** | What's typed or chosen in a field. |
| **Read-only values** | Fields that can't be changed, such as **ID** and formulas. They start from the normal look, not from **Values**. |
| **Section headings** | A form layout's section headings and tab titles. |
| **Help text** | The help shown under a field, from a form layout. |
| **Field box** | **Underline** (as before), **Outline** (a box around each field) or **Filled** (a shaded field). **Fill color** and **Border color** change them. |
| **Spacing** | **Comfortable** (as before) or **Compact**, which puts fields closer together. |

### Grid

| Item | What it is |
|---|---|
| **Column headers** | The field names along the top, and **Header background**. |
| **Cells** | The values in each row. |
| **Grid lines** | The lines between cells. |
| **Row colors** | **Alternate row colors**, the **Stripe color**, and **Text on stripes** for when a dark stripe makes the normal text hard to read. |
| **Use Color** | When a column's menu has **Use Color** on, each row takes its record's color. Choose whether it colors the **Text** (as before), the **Background** (the row is tinted with the color, and its text turns black or white to stay readable) or **Both** (a light tint behind the colored text). The selected row is always shown in the accent color. |
| **Row height** | **Rows** and **Wrapped rows**, as a percentage of each device's own row heights (Settings → Appearance). |

**Use Color** itself (which column colors the rows) is still chosen from the column's menu,
on each device.

### List

| Item | What it is |
|---|---|
| **Entries** and **Second line** | Each record's first line and the line under it. |
| **Group headers** | The heading above each group. |
| **Row colors** | **Alternate entry colors** and **Alternate group header colors**, each with its own stripe color and text color. Entries start fresh in each group; group headers alternate among themselves. |

## Choosing a style

- **A table:** Settings → Tables and fields → **Manage tables**, select the table, then **Style**.
- **A List view:** **Configure view**, then **Style**. (Kanban and Calendar don't use styles yet.)
- **A form:** the form layout editor, **Style** above the list of items.

Each offers **Default** (or, for a List view or form, **Table's style**) and every style you've
saved.

## Shared with your devices

Styles, and which style each table, view and form uses, are shared by all your devices. Sizes
and row heights are percentages, so each device keeps its own **Font size** and row heights.
See [What Is Shared and What Is Not](What_Is_Shared.md).
