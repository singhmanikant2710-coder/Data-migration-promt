Hi Geoff, thanks for testing – glad the upload worked in Prod.

What was happening with John's file:
- This month's Data Mart file was 107 MB (last month's was also large). The current upload sends the whole file to the server in one request. Azure blocks requests above its size limit (roughly 100 MB) and returns an error page, which the screen showed as the "Unexpected token '<' … is not valid JSON" message. Your test file was smaller, so it went through without any problem.

What I changed in Dev:
- The CSV file is now checked in the browser, in small pieces, using the same validation rules as before (header match, DelinquentID, row count, preview of the first rows).
- On Save, the rows are sent to the server in batches of 2,000 rows (about 3 MB each), as before – so no single request is large and the Azure limit is never reached.
- The allowed file size is now 500 MB (configurable).
- If something fails, the screen shows a clear message (e.g. "The file is too large" or "Only .xlsx or .csv files are supported") instead of the technical error.
- Tested in Dev with John's 107 MB file: all 85,916 rows loaded.

One note from your test: the column headers must match the CASRR field names exactly (e.g. "PMNumber", not "PM Number"), and all expected columns must be present – so John's file may need the same header adjustment before loading.

Thanks,
Manikant
