UI/UX ALIGNMENT – make TMDashboard look and feel like CASRR (premium enterprise product)

Read fhn-casrr (READ ONLY) and reuse its visual design system for TMDashboard: colours, typography, spacing, shadows, the sign-in page, the header, the left sidebar navigation and the page layout. Copy only the visual patterns and component structure – never CASRR business code, names, menu items, URLs, IDs or secrets.

Implement in TMDashboard (frontend only; no backend, API or data changes):

1. Sign-in page (/auth landing) – same style as CASRR: full-page navy gradient, First Horizon logo block, white card with "Sign in to Treasury Management Services Dashboard", short description, "Sign in with Microsoft" button, session length text, environment label, access/acceptable-use note. In Local test mode show a clearly marked "Continue as Local Test User" button instead.

2. App shell:
   - Header: First Horizon logo + "Treasury Management Services Dashboard", right side user avatar with initials, display name, environment badge (Local/Dev/QA – hidden in Production), sign-out in a user menu.
   - Left sidebar "MAIN MENU" (pin/collapse like CASRR) with: Home (Portal), BSC Requests, Daily Operations Status. Items for features not yet built must be visibly disabled with a "Coming soon" tooltip – no broken links.
   - Main content area using the full width, page title + breadcrumb, consistent card style.
   - Footer under the sidebar like CASRR: "© {year} First Horizon National Corporation. All Rights Reserved."

3. Portal (Home) page layout, prepared for upcoming phases:
   - "Welcome, {name}" header section.
   - Application Launcher card (current dropdown + Log In) styled like CASRR form controls.
   - Placeholder cards (skeleton/empty state, clearly labelled "Available in a later phase") for: Open Requests summary, BSC Tracking Requests statistics, Daily Operations Status – in the same positions the legacy page uses, so later phases only fill them in.

4. Design system:
   - Put shared tokens (colours, spacing, radius, shadows, font sizes) in one place (Tailwind theme / CSS variables) and update UI-PATTERNS.md with the rules and examples.
   - Reuse/extend the existing components (Card, Button, Select, LoadingState, EmptyState, ErrorBanner); add Sidebar, PageHeader, Avatar, Badge, Tooltip.
   - Responsive (sidebar collapses on small screens), accessible (keyboard navigation, focus states, ARIA labels, colour contrast AA).
   - Hide the Next.js dev indicator (devIndicators: false).

5. Rules: all existing rules apply (work only inside C:\Users\CC438\source\repos\TMDashboard, no temp files outside it, no backend/data changes, no secrets). Keep the nonce CSP working (no inline styles/scripts).

VERIFY + REPORT (chat only): ADDED / CHANGED / REMOVED file list, screenshots or a clear description of the sign-in page, shell and portal, accessibility checklist, typecheck/lint/build/audit results, and confirm backend tests still pass (119/119). End with "Do not commit or push."

3. Home (Portal) page – match the CASRR home page layout exactly in style:
   - Welcome banner: full-width navy strip with a TMDashboard app icon + short name "TM Dashboard" on the left, "Welcome back, {display name}" in the centre, and today's date (e.g. "Tuesday, December 22, 2026") on the right.
   - Application Launcher card (dropdown + Log In) directly below the banner, styled like CASRR form controls.
   - Navigation tiles in a 2-column grid (1 column on small screens), same style as CASRR tiles: icon, bold title, short description, coloured left accent bar, subtle shadow, hover state, whole tile clickable, keyboard accessible:
       • BSC Requests – "Open requests, statistics and record details"
       • Daily Operations Status – "Active and archived issues, subscription"
       • Email Viewer – "BSC request emails and attachments" (only reachable from a record; show as info tile, not a link)
     Tiles for features not built yet must be visibly disabled with a "Coming soon" label – no broken links.
   - Below the tiles, placeholder sections for the BSC statistics, open-requests summary and Daily Operations Status, each in a card with an empty state "Available in a later phase", so later phases only fill them in.
   - Small version text at the bottom (e.g. "TM Dashboard v0.3.0"), read from package.json/runtime config.
   - Header right side: user display name, initials avatar, environment badge (hidden in Production) and a user menu with Sign out. Do not add a settings icon unless it has a real function.
   - Sidebar: active item highlighted like CASRR; collapsible "MAIN MENU" with Home, BSC Requests, Daily Operations Status.
