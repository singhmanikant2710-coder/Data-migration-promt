UI polish round 2 (frontend only). Compare with fhn-casrr (READ ONLY).

SIGN-IN PAGE
1. Make the logo block and the sign-in card wider, matching CASRR's proportions (both the same width, roughly max-w-3xl / ~768px on desktop, responsive on small screens). The current box looks too small.
2. The access/acceptable-use note must sit in a separate light-grey footer band at the bottom of the card (full card width, top border), exactly like CASRR.
3. Keep everything else (navy "Continue as Local Test User" button, amber local warning, "Local" label, session length).

HOME PAGE
4. Header (still not fixed): the environment badge, user name, avatar and menu must be on the SAME line as the logo and title, vertically centred and right-aligned. The header must be a single row.
5. Remove the duplicate full-width footer at the bottom of the page; keep only the copyright at the bottom of the sidebar, like CASRR. Keep the version text "TM Dashboard v0.3.0".
6. Duplicate heading (still not fixed): rename the lower placeholder section from "Daily Operations Status" to "Operations Issues".
7. Disabled sidebar item tooltip: show it to the RIGHT of the sidebar item (not overlapping the welcome banner), small and aligned with the item.
8. Application Launcher: no large empty area on the right. Either limit the card width to its content (e.g. max-w-3xl, left-aligned) or place the launcher and a short help/info panel side by side.

Check at 1366×768 and 1920×1080. Do not start servers (I run them myself). Report CHANGED files and typecheck/lint/build results. Do not commit or push.
