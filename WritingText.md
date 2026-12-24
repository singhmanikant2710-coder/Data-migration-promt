UI PREMIUM POLISH – one consolidated pass (frontend only; no API, data or logic changes). Goal: look as good as CASRR or better, consistent on every page. Use fhn-casrr (READ ONLY) as the visual reference for section bars and tables; copy only visual patterns.

1. Section header bars (every card/page section, like CASRR "REVIEW HISTORY"):
   - navy bar with the section title (white, semibold, uppercase, letter-spacing), optional actions on the right (e.g. Home link, Reset, grouping control);
   - card body white, 1px navy-tinted border, consistent radius and soft shadow.

2. Tables (statistics, open requests summary, requests list, linked e-mails – one shared component/style):
   - header row navy background, white bold uppercase 12–13px text with letter-spacing, sticky;
   - whole table framed with a navy border and rounded corners;
   - rows: consistent height (~48px), very subtle zebra striping, hover highlight, clear focus ring;
   - no wrapping: short values on one line; long text (Customer, Product, Received By, TMSO, RM, Subject) truncates with ellipsis + tooltip;
   - alignment rule: header aligned exactly like its cells; short/fixed columns (Record #, Date Opened, Status, # Records, Oldest Record, Today/MTD/YTD) CENTRED; text columns left-aligned; numbers use tabular figures;
   - no horizontal scroll at 1366px and above with the sidebar expanded (fixed narrow widths for short columns, remaining space shared by text columns); scroll inside the card only below 1280px;
   - the 3-column Open Requests table must never scroll sideways.

3. Status badges: show Status values as coloured pills from design tokens (e.g. In Progress = blue, BSC = amber, Completed = green, Waiting… = slate, Unassigned/blank = neutral outline). One mapping in one file; unknown statuses fall back to neutral.

4. Requests list page:
   - top bar like CASRR: "TOTAL: 468 requests" pill on the left, Rows per page on the right;
   - filters in a "Filters" panel: 5 equal-width dropdowns in a grid, labels above each box, all boxes the same height and aligned on one row (wrap to 2 rows on small screens), "Clear filters" right-aligned; active filters also shown as removable chips;
   - pagination bar under the table: "Showing 1–50 of 468" left, Previous / page numbers / Next right.

5. Home page:
   - KPI strip under the welcome banner using data the page already loads (no new endpoints): Open Requests (1529), In Progress, BSC, BSC Inbox Emails – each a small tile with label, big number, subtle icon; clicking a tile opens the same view as today's click (no new logic);
   - Statistics and Open Requests cards with the new section bars, same height in the row, no empty gaps.

6. Record details page:
   - header card: large "Record #701180", status badge, Date Received, Received By;
   - details in a clean 3-column definition grid (label small/grey, value dark), empty values "—";
   - Comments in its own card; Linked e-mails in the shared table style.

7. Typography and colour system (one source of truth in tokens):
   - one font family (same as CASRR), one type scale: page title, section title, table header, body, caption;
   - text colours: primary (near-black navy), secondary (slate), muted; borders and backgrounds from tokens only;
   - consistent spacing scale (8px grid), icon set and sizes, 150ms transitions, prefers-reduced-motion respected;
   - contrast AA for all text, including white-on-navy headers and badges.

8. Keep everything that works: CSP (no inline styles/scripts), accessibility (keyboard, aria-sort, focus), URL state, existing tests. Update or add tests for shared table/badge logic, and update UI-PATTERNS.md with all rules and examples.

Check at 1366×768, 1536×864 and 1920×1080: no wrapped headers, no page-level horizontal scroll, no truncated column without a tooltip.

Report: ADDED / CHANGED / REMOVED files (file:line), a short before/after per numbered item, and typecheck/lint/build/test/audit results. Do not start servers. Do not commit or push.
