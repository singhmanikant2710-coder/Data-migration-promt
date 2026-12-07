Hi Lekkala,

Hope you're doing well. Could you please check whether the CASRR record retention script (create-record-retention-objects.sql) has been run in QA? I can't see the objects in the QA database yet, and the business user (Geoff) is waiting to test this feature.

You can verify with this query:

SELECT name, type_desc, create_date
FROM sys.objects
WHERE name LIKE '%Retention%'
ORDER BY name;

If it returns no rows, the script hasn't run yet. Could you please run it when you get a chance? If a separate DBA ticket is needed, let me know and I'll raise it.

Thank you so much for your help!
Manikant
