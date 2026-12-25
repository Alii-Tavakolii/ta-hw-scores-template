# Homework scores template

A formula-based Google Sheets template for teaching assistants. It keeps grades from individual homework sheets in one overview, matching students by ID rather than by row order.

[Open the template](https://docs.google.com/spreadsheets/d/1HvQXdai6oLC0aZx_lvu7yl8s43uxInv9x1Bim-5gtWM/edit?usp=sharing)

Use **File → Make a copy** to create your own editable version.

## Usage

- **Add homework:** duplicate an existing homework tab and name it `HW9` (or the next number). Insert the corresponding column before `overall` in the `Overall` sheet.
- **Add questions:** insert columns before the `overall` column of a homework sheet.
- **Add students:** add their IDs to the overview and relevant homework sheets, then copy the overview formulas down.

The overview retrieves scores automatically. Homework and question headers adjust to the inserted columns, and the homework overall is calculated from the question scores.

Sheet names and homework labels must match exactly. The template uses Google Sheets functions such as `MAKEARRAY`, `INDIRECT`, and `ARRAYFORMULA`; it is not designed for Excel or LibreOffice.

Released under the [MIT License](LICENSE).
