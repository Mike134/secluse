# Import and Export
Last Reviewed: 2026-10-04

Export to CSV <img src="../images/icons/Export_to_CSV.png" alt="" width="22" align="absmiddle"> and Import from CSV <img src="../images/icons/Import_from_CSV.png" alt="" width="22" align="absmiddle"> are on the toolbar of a table's grid.

## Export to CSV

Saves exactly what the grid shows as a CSV file, which spreadsheet programs can open:

- with the grid's current filter and sort;
- with the values as you see them (the name chosen in a dropdown, not a hidden id);
- without hidden columns.

## Import from CSV

Brings rows from a CSV file into Secluse, step by step:

- **Into this table:** match each CSV column to one of the table's fields.
- **Or into a new table:** made from the CSV's column headings.

Values are converted to each field's type (dates, numbers, true/false and so on). A value that
doesn't fit its field is kept as plain text and listed in the summary at the end; a row whose
required field is empty is skipped and listed too.

**When creating a new table,** the import offers the plain field types (text, number, date and
so on). Fields that link to another table are added afterward, in **Manage fields**.
