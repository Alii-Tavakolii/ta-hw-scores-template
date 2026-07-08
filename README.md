# HW Scores Template 📊

A Google Sheets template built for **Teaching Assistants (TAs)** to automatically manage, calculate, and track homework scores across a whole course — no scripts, no manual copy-pasting, just formulas.

🔗 **Template:** https://docs.google.com/spreadsheets/d/1HvQXdai6oLC0aZx_lvu7yl8s43uxInv9x1Bim-5gtWM/edit?usp=sharing

> ⚠️ This is a **view-only template**. Go to `File → Make a copy` to get your own editable version. Don't request edit access to the original.

---

## 🌟 Features

- **Automated score retrieval** — the `Overall` sheet automatically finds each student by ID and pulls their score from every HW sheet, using `MAKEARRAY` + `INDIRECT`. No manual linking between sheets.
- **Dynamic headers** — the HW1, HW2, ... headers on `Overall`, and the question (Q1, Q2, ...) headers on each HW sheet, are generated automatically based on where you place the `overall` column.
- **Dynamic overall calculation** — the `overall` column inside each HW sheet averages all question scores automatically, and adjusts itself whenever you add or remove a question.
- **Color scale** — the `Overall` sheet is conditionally formatted with a green color scale, so you can spot top/low performers at a glance.

---

## 🚀 Getting Started

1. Open the template link above.
2. `File → Make a copy` to save it to your own Google Drive.
3. Rename it for your course/semester.
4. Start editing — the sheet already contains a "How to Use" tab with the same instructions below, in case you need a refresher inside the sheet itself.

---

## 📝 How to Use

### Add a new homework (e.g. HW9)
1. Right-click an existing HW sheet tab (e.g. `HW8`) → **Duplicate**.
2. Rename the duplicated sheet to `HW9` — **the name must exactly match the HW number**.
3. Go to the `Overall` sheet and insert a new column **to the left of** the `overall` column.
   → The `HW9` header and every student's score for it will populate automatically.

### Add questions to an existing homework
1. Open the relevant HW sheet (e.g. `HW1`).
2. Insert a new column anywhere **to the left of** the `overall` column in that sheet.
   → The new `Q` header appears automatically, and the `overall` formula updates itself to include it.

### Add a new student
1. Add the student's ID to the bottom of the list in the `Overall` sheet.
2. Add the same ID to the bottom of the list in each HW sheet where they have a score.
3. Copy/drag down the `overall` column formula for that new row.

---

## ⚠️ Notes & Limitations
- Sheet names **must** exactly match the HW label used elsewhere (e.g. `HW9`, not `hw9` or `HW 9`).
- New HW/question columns must be inserted **to the left of** the `overall` column — inserting to the right will break the automatic detection.
- Since this uses Google Sheets–specific functions (`MAKEARRAY`, `ARRAYFORMULA`, `INDIRECT`), it won't work correctly if exported/opened in Excel or LibreOffice. Use it directly in Google Sheets.

---

## 🤝 Contributing
Found a bug in a formula or have an idea to make this more flexible (e.g. weighted homeworks, per-question point values)? Feel free to open an issue or a pull request.

## 📄 License
MIT — free to copy, modify, and use for your own course.
