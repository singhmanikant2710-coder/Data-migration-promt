Hi John, the monthly upload fix is done and tested in Dev with this month's 107 MB CSV file – all 85,916 rows loaded successfully.

What changed:
- Large CSV files are now checked and loaded in smaller pieces, so the file size limit on the Azure side no longer blocks the upload. The allowed size is now 500 MB (configurable).
- If something goes wrong, the screen now shows a clear message instead of the technical error.

A few notes:
- Please use CSV for large files (.txt is not supported; very large .xlsx files may still be slow).
- Please keep the browser tab open until the "Saved ... rows" message appears.

I'll let you know once it's deployed to QA/Prod so you can run this month's load.

Thanks,
Manikant
