UAT #257 follow-up – Align the CRM Summary and CRM Findings & Observations Excel exports with the newer report Excel layout (#256)

REQUIREMENT (Geoff)
"I love what you did with the new Excel Reports. Could you update the original CRM Summary and CRM Findings and Observations Excel exports to be similar to their sister reports in format and layout?"
Geoff's specific comments from issue 257:
<PASTE Geoff's comments here>

PHASE 1 – READ-ONLY DISCOVERY (no edits)
- Current CRM Summary and CRM Findings & Observations export branches in reports/page.tsx (file:line): sheets, columns, formats, file names.
- The #256 builder (lib/reportExcelExport.ts, reportExcelSheets.ts): what it provides (Filters sheet, frozen header, autofilter, real dates/numbers/currency, text IDs, formula guard, wrap for rich text #257, reportFileName naming).
- Which "sister" report each one should resemble (e.g. CRM Summary ↔ CRM Summary for Management; CRM Findings & Observations ↔ CRM Findings for Management) and how their layouts differ.

PHASE 2 – PLAN
- Move both exports onto the #256 builder (add LAYOUTS entries), keeping all current data and columns unless Geoff's comments say otherwise.
- Apply Geoff's comments exactly; list each comment with how it is handled.
- Formats: Balance/Commitment/Exposure as currency, dates as real dates, IDs/customer numbers as text, rich text cleaned (#257), CRM Component display consistent with #261 if requested.
- File names per reportFileName (e.g. "CRM Summary.xlsx", "CRM Findings and Observations.xlsx") + Filters sheet.
- Do NOT decide silently – list decisions with recommendations (e.g. one row per finding vs separate Reviews/Findings sheets for CRM Summary, where RRJ currently repeats on every finding row).
- PDFs unchanged; other exports unchanged.

STOP after Phase 2 and wait for my answers. Report in chat only.
