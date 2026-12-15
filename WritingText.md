Hi Geoff, John, Ashok,

Good news – the CASRR record retention script (create-record-retention-objects.sql, #244) has now been executed in QA under ticket <QA ticket number>, and I've confirmed the objects are in place. Thank you all for your patience, and thanks to Lekkala for running it.

Geoff – you can go ahead and test #244 whenever convenient. I'm happy to set up a short Teams call to walk through it together; please let me know a time that works for you.

Ashok – when you get a chance, could you please raise the corresponding Production ticket based on the QA ticket, so the same script can be run as part of the next Prod release (as per the release schedule after the freeze)? The script is idempotent and can be re-run safely.

Please let me know if anything else is needed from my side.

Thank you so much!

Best regards,
Manikant
