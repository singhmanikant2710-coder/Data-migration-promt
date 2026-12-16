CASRR – Samples page: Sample Year filter should default to blank (not 2026)

Geoff's report: on the Samples / Load Samples page ("Select Sample" section), the Sample Year filter defaults to 2026. Users must clear it every time to see current open samples (e.g. a 2027 sample). Geoff's preference: Sample Year should default to blank (no year filter). Closed = No should remain the default.

PHASE 1 – Read-only discovery (no changes). Report with file:line:
1. Where the Sample Year default is set (frontend state/initial value, URL params, saved filters/localStorage, or backend default) – is it hard-coded "2026" or computed from the current year?
2. What happens on Clear (does it reset to blank or back to 2026?) and on page reload.
3. What the search API does when Sample Year is empty (no year filter vs error).
4. Any other hard-coded year defaults (e.g. "2026") anywhere in the frontend or backend – list only; do not change them.

PHASE 2 – Plan the smallest change: Sample Year initial value = blank/null; Clear also resets it to blank; all other defaults (Closed = No, dates, Sample Name) unchanged. Any saved/persisted filter state must not bring back 2026.

PHASE 3 – Implement only that change.

PHASE 4 – Verify and report:
- Root cause, ADDED and REMOVED/CHANGED (file:line).
- On-screen before/after: page open (Sample Year blank, open samples of all years listed), typing 2026 or 2027 and Search (filters correctly), Clear (blank again), reload.
- Edge cases: empty year with other filters, invalid year text.
- Other pages unaffected; builds (tsc, npm run build; dotnet build if backend touched); git status (restore next-env.d.ts and tsconfig.tsbuildinfo).
Do not commit or push.
