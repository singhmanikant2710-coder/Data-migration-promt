UAT #264 – Review Type drop-down driven by the Selections table

REQUIREMENT (Geoff)
The Review Type drop-down (Samples / Load Samples) is a fixed list today. Point it to dbo.[03_LIBRARY_09_Selections]: Tab = "Samples", Section = "Review Type", Selection ID = auto number, Selection = Target, Portfolio, Underwriting, Grade Change, CCL (Geoff enters these himself; "Target" replaces today's "Targeted"). No "add new review type" option in the UI – managed only through the Selections table.

PHASE 1 – READ-ONLY DISCOVERY (no edits)
- Every place the Review Type list is defined or used with file:line: Load Samples grid / Edit / Add Customer, sample upload validation (CSV/XLSX – does it validate Review Type values?), Review Form (if editable), Review Queue/Progress filters, reports and exports.
- Any logic that depends on a specific value (e.g. "CCL" in load-samples/page.tsx ~109/1666, "Targeted", "Portfolio") – list it and say whether a renamed/new value would break it.
- How other drop-downs already read from Selections (existing API/lookup helper, e.g. getSelections / lookups.ts / Selections repository) – reuse that, no new endpoint unless needed.
- Distinct Review_type values stored today (give me a read-only SQL incl. NULL and counts), on Reviews and the sample load temp table.

PHASE 2 – PLAN (smallest generic change)
- Drop-down options = Selections rows (Tab "Samples", Section "Review Type"), ordered by Selection ID, values stored exactly as the Selection text.
- Existing stored values are never changed. If a row's current value is not in the list (e.g. "Targeted"/"Targetted"), still show it as the selected value (display only) until the user picks a new one.
- Upload validation (if any) uses the same Selections list.
- Keep value-dependent logic working (e.g. CCL); if any logic compares to "Targeted", report it.
- No schema change. Provide an idempotent DEV-ONLY scripts/sql/ seed (+ rollback) for the 5 rows, header "DEV ONLY – Geoff adds these in QA/Prod".
- Do NOT decide silently – list decisions with recommendations:
  1. If no Selections rows exist (e.g. before Geoff adds them in QA/Prod): show an empty list, or fall back to the current fixed list?
  2. Should existing "Targeted"/"Targetted" data be updated to "Target" (DBA script), or left as is?

STOP after Phase 2 and wait for my answers. Report in chat only.
