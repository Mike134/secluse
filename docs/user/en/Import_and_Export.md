# Import and Export
Updated: 2026-12-15

Export to CSV <img src="../images/icons/Export_to_CSV.png" alt="" width="22" align="absmiddle"> and Import from CSV <img src="../images/icons/Import_from_CSV.png" alt="" width="22" align="absmiddle"> are on the toolbar of a table's grid.

## Export to CSV

Saves exactly what the grid shows as a CSV file, which spreadsheet programs can open:

- with the grid's current filter and sort;
- with the values as you see them (the name chosen in a dropdown, not a hidden id);
- without hidden columns.

## Import from CSV

Brings rows from a CSV file into Secluse. From a spreadsheet, first save the sheet as **CSV
(UTF-8)**, with the column names in its first row.

1. Open any table's grid and press **Import from CSV** <img src="../images/icons/Import_from_CSV.png" alt="" width="22" align="absmiddle"> in the title bar.
2. Choose **Existing table** and pick the table, or **New table** to make one from the file.
3. Press **Pick CSV file...**.
4. Say where each column goes:

   - **Existing table:** match each CSV column to one of the table's fields, or leave it at *Don't
     import this column*.
   - **New table:** check each field's name and type. Every field starts as *Text*, so choose
     *Date*, *Currency* and so on now.
5. Look over the preview, then import. A summary says what came in and what didn't.

Values are converted to each field's type (dates, numbers, true/false and so on). A value that
doesn't fit its field is kept as plain text and listed in the summary at the end; a row whose
required field is empty is skipped and listed too.

**Fields that choose from or link to another table can't be imported,** into a new table or an
existing one. Add them in **Manage fields**, and choose their values in Secluse. For a column like
*Category*, you can import it as plain text first, add the dropdown beside it, fill it in, then
delete the text field.
