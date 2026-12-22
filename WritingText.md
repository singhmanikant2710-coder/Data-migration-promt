UI POLISH – the shell and pages are in place, but the finish is not yet at CASRR's level. Compare side by side with fhn-casrr (READ ONLY) and fix the following. Frontend only; no backend/data changes.

SIGN-IN PAGE
1. Logo: use the same First Horizon wordmark asset/style as CASRR (icon + "FIRST HORIZON." as one crisp image, correct size, left-aligned inside the logo block). No separate tiny icon with a large gap. Use an SVG or a high-resolution asset so it is not blurry.
2. Title on ONE line: "Sign in to TM Dashboard". Put the full name in the description: "Use your Microsoft credentials to access the Treasury Management Services Dashboard."
3. Card width equal to the logo block (same as CASRR), consistent padding, and the grey footer band for the access/acceptable-use note, exactly like CASRR. Remove the empty gap above the footer text.
4. Button: same navy style, size and icon placement as CASRR's "Sign in with Microsoft". In Local mode keep the label "Continue as Local Test User" in the same navy style, with the existing amber warning box below it.
5. Environment label top-right in the card, styled like CASRR (subtle), showing Local/Dev/QA; hidden in Production.

HEADER AND SIDEBAR
6. Header: same wordmark logo as CASRR + a vertical divider + "Treasury Management Services Dashboard"; consistent vertical alignment and spacing.
7. Sidebar item labels must never truncate. Do not show "COMING SOON" pills in the sidebar; show disabled items with muted text and a small "Soon" indicator or a tooltip only, so the full labels "BSC Requests" and "Daily Operations Status" are visible.
8. Fix the horizontal scrollbar at the bottom of the sidebar (no horizontal overflow anywhere).
9. Add the copyright text at the bottom of the sidebar like CASRR, and keep the main-content footer consistent.

HOME PAGE
10. Application Launcher: align the Log In button vertically with the dropdown (same height, bottom-aligned on one row). Put the helper text "Log In will be available in a later release." below the whole row, aligned to the left, not under the button.
11. Tiles: equal height, consistent accent bar colours (same palette as CASRR: navy/blue for primary, green for secondary – no faint/washed colours). With 3 tiles, use a 3-column grid on wide screens (2 on medium, 1 on small) so there is no empty slot.
12. Consistent vertical spacing between sections (one spacing scale), equal card heights in each row, and the same card border/shadow/radius as CASRR.
13. Check at 1366×768, 1920×1080 and a narrow width: no overlap, no truncation, no horizontal scroll.

Keep all rules: work only inside C:\Users\CC438\source\repos\TMDashboard, nonce CSP intact, accessibility (keyboard, focus, contrast AA). Update UI-PATTERNS.md with any new rule.

VERIFY + REPORT (chat only): CHANGED/ADDED files, before/after description per numbered item, typecheck/lint/build/audit results, backend tests still pass. End with "Do not commit or push."
