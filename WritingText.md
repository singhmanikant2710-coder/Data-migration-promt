Hi John, thanks for confirming. That matches what I found – the server's upload limit is set too low, which is why both the CSV and .txt versions (and last month's file) were rejected before the import even started.

I'm raising the allowed size for the monthly upload (to 500 MB, configurable so we can increase it further if needed) and updating the import so it handles large files efficiently. The screen will also show a clear message instead of the technical error.

I'll test it in Dev with a file of the same size and let you know once it's ready for QA/Prod.

Thanks,
Manikant
