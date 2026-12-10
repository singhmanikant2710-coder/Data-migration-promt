Geoff's marked-up files are now in test-data/geoff-markups/. Use only this folder – do not scan other folders, do not print data rows, do not copy the files anywhere.

My reading of the markup (verify against the files – the files win if different):
- Non-Compliant Covenants: NEW Customer # (CORE_Reviews.Customer_number), Portfolio (CORE_Reviews.Internal_portfolio), Portfolio Segment (CORE_Reviews.Portfolio_sub_segment).
- Credit Policy Exceptions: NEW Customer #, Portfolio, Portfolio Segment (same sources).
- CRM Scorecard Results: NEW Customer #, Relationship Manager (CORE_Reviews.Relationship_mgr_name), Portfolio Manager (CORE_Reviews.Portfolio_mgr_name), Portfolio, Portfolio Segment. MOVED: Scorecard Assessment (to the right of Scorecard Type).
- CRM Summary (Reviews tab) and CRM Summary for Management: NEW columns marked in red (e.g. Portfolio Segment = CORE_Reviews.Portfolio_sub_segment) and the date columns at the far right.
- PD-LGD Grade Changes and CRO Review Production: only the Review Status row on the Filters tab – already done, no change.
- The yellow "Review Status – Finalized" row in every file is the Filters tab row – already done.
- All dates MM/DD/YYYY (real Excel dates).

Continue Phase 1 from step 1: give me the exact required column order per report (from the files), current vs required, source field availability (file:line), DB data types, and questions. Stop after Phase 1 for my confirmation.
