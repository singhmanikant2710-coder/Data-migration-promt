Hi Geoff, John,

Thank you for raising this, and sorry for the delay on it. Here is the current status:

- The script for #244 is scripts/sql/create-record-retention-objects.sql (idempotent – safe to re-run).
- I raised a ticket to run it in QA (<ticket number>) and followed up with Lekkala on 12/7, but I haven't received a confirmation yet, and the record retention objects are still not visible in the QA database.

To confirm (read-only):
SELECT name, type_desc, create_date FROM sys.objects WHERE name LIKE '%Retention%' ORDER BY name;
No rows = the script has not been run yet.

John/Ashok – could one of you please help run it in QA, or let me know who should pick up the ticket? The same script will also need to be included in the Prod change request.

Once it's done, I'll verify the objects and set up a short call with Geoff to test #244.

Thanks,
Manikant


Hi Lekkala, a gentle follow-up on the CASRR record retention script (create-record-retention-objects.sql) for QA – ticket <ticket number>. Geoff is waiting on this as the last open UAT item. Could you please let me know if it can be run today, or if anything is blocking? Thanks a lot!
