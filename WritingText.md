SELECT name, type_desc, create_date
FROM sys.objects
WHERE name LIKE '%Retention%'
ORDER BY name;


Hi Lekkala,

Hope you're doing well. Thanks again for completing DBA-18809.

Could you please help with one more item for CASRR in QA? We need the record retention database objects created, so the business owner (Geoff) can test the record retention enhancement (#244):

scripts/sql/create-record-retention-objects.sql

The script only creates the database objects used by the feature; it does not delete or change any existing data, and it can safely be re-run. A rollback script (rollback-create-record-retention-objects.sql) is also available if needed.

If a separate DBA ticket is required for this, please let me know and I'll raise it. Geoff is planning the Production release for the last week of December, so it would be great if this could be done in QA this week.

Thank you!
Manikant
