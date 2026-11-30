UAT #237 follow-up – Add the same Excel Export to the Review Progress screen

REQUIREMENT (Geoff)
The Review Queue Excel Export (#237) "works perfectly". Add the same exact feature to the Review Progress screen (frontend/src/app/review-status). Review Progress is mainly used for a single sample covering all CRO assignments.

PHASE 1 – READ-ONLY DISCOVERY (no edits)
- Review Progress end to end with file:line: page, toolbar/header buttons, data source (API/repository), status buckets/tiles (Borrowers Sampled / All Status, In Progress, Draft Completed, Approved, Distributed, Finalized, Cancelled…), the date column ("Status Date" for All Status, #251), filters (sample, CRO, text filter), sorting and paging (client or server).
- What fields each row already has vs the #237 export columns (Sample Type, Review Type, Sample Name, Review ID, Customer #, Customer Name, Unit, Portfolio Sub Segment, CRO Name, Status, Exposure, Bank PD, CAS PD, Completed, Approval, Distributed, Finalized, Cancelled Date, Cancelled Reason). Are any missing from this screen's data?
- The #237 export code (lib/reviewQueueExport.ts, review-queue/page.tsx) – what can be reused as-is.

PHASE 2/3 – PLAN + IMPLEMENT (smallest generic change)
- Reuse the #237 export builder (same columns, same order, same formats, same formula-injection guard, same Status text and Exposure logic as the screen) – no second copy. If the builder is queue-specific, generalise it minimally so both screens call one function.
- Export the rows of the current view (selected sample, status bucket, filters, sort), all pages – same as #237.
- Button "Excel Export" placed like on Review Queue (next to Home), same style, spinner while exporting, error toast without stack traces.
- File name via reportFileName: "Review Progress Export.xlsx".
- If a needed column is not in this screen's data, add it to the existing query at the end (no change to what the screen shows) – report it.
- Review Queue export and both screens otherwise unchanged.
- Do NOT decide silently – list any decision (e.g. if the screen's status buckets differ from the queue's Status text).

PHASE 4 – VERIFY + REPORT (in chat, not in a file)
- ADDED / CHANGED (file:line), on-screen before/after (button position).
- Confirm file row count = screen count for: one sample (all statuses), a status bucket, a CRO filter; columns and formats identical to the Review Queue export.
- Read-only SQL giving the expected rows for one sample.
- dotnet build (if backend touched), npx tsc --noEmit, npm run build.
- git status (restore next-env.d.ts / tsconfig.tsbuildinfo; leave pre-existing SQL scripts, test-data/ and devin-output/ alone).
- Do not commit or push.
