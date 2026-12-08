#264 – Implemented. Tested in Dev and pushed to the develop branch. Not yet deployed to QA.

What changed: The Review Type drop-downs on Load Samples (Add/Edit Customer and the Review Type filter) now read their options from the Selections table – Tab "Samples", Section "Review Type" – in Selection ID order. There is no "add new" option in the drop-down; the list is managed only through the Selections table.

Action needed in QA and Production: please add the five rows in Library Maintenance → Selections (Tab = Samples, Section = Review Type): Target, Portfolio, Underwriting, Grade Change, CCL. Until these rows exist, the drop-down keeps today's list so sample loading is not interrupted.

Notes:
- Existing reviews keep their current Review Type (e.g. "Targeted"); it is still shown when a row is edited, and nothing is changed in the stored data.
- The Review Type filter now shows the same list, so "Special Assets" no longer appears there and "CCL" has been added.

Tested in Dev: drop-down shows the Selections list, a new Selections row appears in the drop-down, and saving a Review Type works.

I will confirm here once deployed to QA.
