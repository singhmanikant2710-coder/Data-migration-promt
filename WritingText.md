UI refinements from the browser check (frontend only):

1. Home – Open Requests card: the section bar is crowded (title, Go to Record and the grouping control stacked on two lines). Make the bar one row: title on the left, the Status/TMSO/Product/Owner segmented control on the right, vertically centred. Remove "Go to Record #" from this card.

2. Global "Go to Record #": move the quick lookup into the main top header (right side, before the environment badge / user name) as a compact input with a search icon and Enter-to-submit (button optional), available on every page. Same validation as now (digits only, max 10, inline message). Remove the duplicate lookup from the BSC Requests page header.

3. Requests list toolbar: put "TOTAL: N requests", the search box (flexible width) and "Rows per page" on ONE toolbar row above the Filters panel – no large empty area. Wrap neatly on small screens.

4. E-mail header display (display only, no data change): split To / CC on ";" and ",", trim, drop empty parts; show "—" when nothing is left (e.g. CC ";"). Show multiple recipients as a comma-separated list; long lists truncate with a tooltip.

Keep all existing rules (one-row headers, no horizontal scroll at 1366px+, tokens, accessibility, CSP). Update UI-PATTERNS.md. Report CHANGED files and typecheck/lint/build/test results. Do not start servers. Do not commit or push.
