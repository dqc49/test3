# Tier List · Google Sheets version

One `index.html` page. The languages come from one Google Sheet, so you edit the data in the sheet, not in the code.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole page: HTML, CSS, JavaScript and the config block |
| `sheet-template.xlsx` | Starter data to import into the sheet (the same 12 sample languages as the JSON version) |

## Set up (once)

1. **Create the sheet.** In Google Sheets, create a new spreadsheet. Then **File** > **Import** > **Upload** > choose `sheet-template.xlsx` > **Replace spreadsheet**. Keep only one tab, and keep the first row as the column headers.
2. **Share it.** **Share** > **General access** > **Anyone with the link** > **Viewer**. The page reads the sheet through its CSV export link, so the sheet must be viewable by anyone with the link.
3. **Set the link.** In `index.html`, `sheetCsvUrl` in the `CONFIG` block is already set to this sheet's export link: `https://docs.google.com/spreadsheets/d/<ID>/export?format=csv`, where `<ID>` is the long string in the sheet's URL between `/d/` and `/edit`. If you use a different sheet, replace the ID. Keep the quotes.
4. **Open the page** by double-clicking `index.html`, or host the file (see below).

## Edit the languages

Edit the sheet, then reload the page. No code change is needed.

| Column | Meaning |
|---|---|
| `id` | Unique, lowercase, no spaces (for example `csharp`). Required. |
| `name` | Shown on the chip and in the panel. Required. |
| `badge` | 1 to 3 characters in the coloured circle. Defaults to the first two letters of the name. |
| `color` | Hex colour such as `#3776ab`. Invalid values fall back to grey. |
| `averageSalary` | Text, for example `$125,000`. Use `TBD` if you don't have a figure. |
| `salaryYear` | Year shown after the salary. |
| `difficulty` | Text, for example `Easy`, `Medium` or `Hard`. |
| `primaryUseCase`, `jobMarket`, `fact` | Text. |
| `trend` | Exactly `up`, `flat` or `down`. Anything else shows as `flat`. |
| `sourceLabel` | Name of the source shown in the panel. |
| `sourceUrl` | Link to the source. Must start with `http://` or `https://`. |

**Order:** rows are shown in the order they appear in the sheet. To add a language at the top of Unranked, insert a row at the top (under the header row).

**Removing:** delete the row. A language that is already placed in a tier disappears on the next load.

**Tiers and page text** (tier labels, colours, title, description, disclaimer) are in the `CONFIG` block in `index.html`, not in the sheet.

## Notes

- Anyone with the published link can read the sheet, even if only you can edit it. Don't store anything private in it.
- Google can take a few minutes to publish a change. If an edit doesn't show, wait and reload.
- The board state is kept in the browser tab only (`sessionStorage`), so a new browser session starts with everything Unranked.
- To host the page for free, upload `index.html` to GitHub Pages or any static host. The sheet link works from any address.
