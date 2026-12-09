# Filters
Last Reviewed: 2026-10-03

Filters show only the records you want to see: *Status* is *open*, *Due date* is in the next 7
days, and so on. You build them in the grid, and save them as **Filter Sets** to use in List,
Kanban, Tree and Calendar views too (see [Views](Views.md)).

## Filtering the grid

Open **Filters** from a column's menu. Build one or more conditions with **Add Filter**,
**Remove Filter** and **Clear Filters**, then **Close** to apply them.

- **Every condition must be true** (they're combined with AND), even two on the same column.
  To match one of several values in a single condition, use the **Regex** type, for example
  `^(Appointment|Occasion|Holiday)$` (see [Using Regex](#using-regex-in-filters)).
- **Dropdown columns** are filtered by the text you see, not by hidden ids.
- **True/False columns** are filtered with **true** or **false**, or **1** or **0** (capitals
  don't matter). An unticked box is false, so **Is Empty** never matches one: use **Equals
  false**.
- **Not equals** is right after Equals in the type list.
- **Has tag** is for a [Tags field](Field_Types.md#the-field-types): **Has tag** *finance*
  matches a record tagged *finance* or any tag under it, such as *finance/bank*. Capitals don't
  matter.
- **Is Empty** and **Is Not Empty** need no value: leave the value box blank. For example,
  *Received Date* **Is Empty** shows only the records with no received date yet.
- A column with a filter shows a small filter icon <img src="../images/icons/Filter_Set.png" alt="" width="22" align="absmiddle"> next to its title. It's only an indicator;
  change the filter through the column's menu.

## Date words

On a date or date-and-time column, the value can be a word instead of a date: **Today**,
**Tomorrow**, **This week**, **Next 7 days** or **Last 7 days** (any number works: *Next 30
days*, *Last 3 days*). Buttons under the filter fill them in for you.

- **Equals** matches anything within that period.
- **Greater than** and **Less than** (and their *or equal to* versions) use it as a boundary:
  *Greater than: Today* means anything after today.
- *Next N days* starts today; *Last N days* ends today. *This week* starts on Monday.
- A saved Filter Set that uses a date word stays relative: next week, *This week* means next
  week.

## Filter Sets

**Save as Filter Set…** names and saves the current conditions. Each Filter Set becomes a
button on the view bar above the grid, and can be used by List, Kanban, Tree and Calendar views
(see [Views](Views.md)).

**To change a Filter Set:** press its button to load its conditions, change them in
**Filters**, then **Save as Filter Set…** with the **same name** (capitals don't matter). It's
updated in place, and every view using it follows. A different name creates a new Filter Set.

**To reorder, rename or delete Filter Sets:** use **Manage views** <img src="../images/icons/Manage_Views.png" alt="" width="22" align="absmiddle"> on the view bar. Filter Sets have their own section there; drag them into the order you want their buttons to appear.

**Using a Filter Set in other views:**
- **List, Kanban and Tree:** once a table has at least one Filter Set, **Configure view** <img src="../images/icons/Configure_View.png" alt="" width="22" align="absmiddle"> has a **Filter** choice: **None** (every record) or one of the table's Filter Sets. The
  choice belongs to the view and reaches every device, so an *Active items* view and an *All
  items* view of the same table each keep their own filter.
- **Calendar:** under each table in **Lists**, choose **None** or a Filter Set; this is kept *per
  device* (see [Calendar](Views.md#calendar)).
- **Dropdowns that point at this table:** in another table's dropdown or link field, **Offer
  only** can name one of this table's Filter Sets, so that field offers only the records it lets
  through: an *Active* Filter Set on an Event Type list hides retired types from Agenda's Event
  Type dropdown (see [Offering only some choices](Tables_and_Records.md#offering-only-some-choices)).

## Using Regex in filters

Regex (a "regular expression") is a small pattern language for matching text, for anything
the other filter types can't do: one of several exact values, "doesn't contain", and so on.
Two things work differently from the other types:

- **It matches anywhere in the value.** `close` matches "closed", "disclosed" and "close". To
  match the whole value, add `^` and `$`: `^closed$`.
- **It's case-sensitive,** unlike the other types. `closed` won't match "Closed". Write both:
  `[Cc]losed`, or `(closed|Closed)`.

| Symbol      | Means                                  | Example       | Matches                       |
| ----------- | -------------------------------------- | ------------- | ----------------------------- |
| Plain text  | Itself                                 | `closed`      | any value containing "closed" |
| `.`         | Any one character                      | `c.t`         | "cat", "cot", "c9t"           |
| `^`         | Start of the value                     | `^Task`       | a value starting with "Task"  |
| `$`         | End of the value                       | `Done$`       | a value ending with "Done"    |
| `^...$`     | The whole value                        | `^closed$`    | exactly "closed"              |
| `\|`        | Or                                     | `Task\|Event` | "Task" or "Event"             |
| `( )`       | A group                                | `(ab)+`       | "ab", "abab", …               |
| `[...]`     | One character from a set               | `[aeiou]`     | any one vowel                 |
| `[^...]`    | One character not in a set             | `[^0-9]`      | anything but a digit          |
| `?`         | Zero or one of the previous            | `colou?r`     | "color" or "colour"           |
| `*`         | Zero or more                           | `ab*c`        | "ac", "abc", "abbbc"          |
| `+`         | One or more                            | `ab+c`        | "abc", "abbc", not "ac"       |
| `{n}`       | Exactly n                              | `\d{4}`       | exactly 4 digits              |
| `{n,m}`     | Between n and m                        | `\d{2,4}`     | 2 to 4 digits                 |
| `\d` / `\D` | A digit / not a digit                  |               |                               |
| `\w` / `\W` | A letter, digit or `_` / anything else |               |                               |
| `\s` / `\S` | A space or tab / anything else         |               |                               |

To match one of the special characters `. ^ $ * + ? ( ) [ ] { } | \` literally, put a
backslash in front of it: `\$` matches a dollar sign.

**Useful patterns:**

- One of several exact values: `^(Appointment|Occasion|Holiday)$`
- Anything except one value: `^(?!closed$).*$`
- Doesn't contain any of several words: `^(?!.*(spam|draft)).*$`
- Starts with one of several prefixes: `^(INV|PO)-`
- Only digits: `^\d+$`
- A phone number shape: `^\d{3}-\d{3}-\d{4}$`

**If a Regex filter shows nothing,** check the pattern: a mistyped pattern simply matches
nothing, without an error. You can test it at regex101.com with the "JavaScript" flavor, which
follows the same rules as Secluse.
