Phase 3 browser test passed functionally (all four groupings open the list; filters and sorting work). Now a UI polish pass for the portal tables and the requests list – frontend only, no data/logic changes. Target: premium enterprise look consistent with CASRR.

1. Table headers never wrap: "Record #" on one line (not "#" on a second line), "# Records" → "Records", "Oldest Record" on one line. Same header style everywhere (font size, weight, letter-spacing, colour, uppercase rule).
2. Cells: no wrapping for short values (names, status, dates, record #). Use sensible min/max column widths; long text (customer, product) truncates with ellipsis and shows the full value in a tooltip/title. All rows have a consistent height (comfortable density, ~44–48px).
3. Numbers and dates: right-aligned with tabular numbers (font-variant-numeric: tabular-nums) in the statistics card, the summary table and the list.
4. Requests list header area: show the result count next to the category chip (e.g. "468 requests"), and a "Clear filters" button when any filter is set.
5. Sticky table header inside the table's scroll area; subtle row hover; record # styled as a brand link (underline on hover, visible focus ring).
6. Trim category labels (the Owner label currently ends with a space: label=Workflow+Automation+).
7. Typography and colour consistency between the home page and child pages: one font family (same as CASRR), one type scale (page title, card title, table header, body, caption), primary text / secondary text / border colours from the design tokens only. Same card padding, radius and shadow on all pages. Breadcrumb shows the category: Home / BSC Requests / Status: In Progress.
8. Sort indicators: inactive columns show a neutral icon, the active column a clear up/down arrow; aria-sort set correctly.
9. Check at 1366×768 and 1920×1080: no wrapping headers, no horizontal scroll on the page (table may scroll inside its card if needed).

Update UI-PATTERNS.md with the table rules. Report CHANGED files and typecheck/lint/build/test results. Do not start servers. Do not commit or push.
