Hi John, thanks for flagging this – I'm back and looking into it now.

The message means the upload request returned an error page instead of a normal response, so the real error is hidden behind it. Based on the screenshot, the most likely causes are the file size (this month's Data Mart file is large and may exceed the server's request limit or time out) or the file format – the file selected is a .txt file, while the upload expects CSV or XLSX.

Could you please try saving the file as CSV (UTF-8) and uploading again? If it still fails, please let me know the file size and I'll check the server logs and fix it on our side today. I'll also improve the screen so it shows a clear message instead of this technical error.

Thanks,
Manikant
