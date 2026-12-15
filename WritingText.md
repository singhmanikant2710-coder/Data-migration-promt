Hi John, Ashok,

Thanks, Geoff. To make this easy, here are the details:

Script to run in QA (CASRR database):
- scripts/sql/create-record-retention-objects.sql (record retention tables/objects for #244). The script is idempotent – it can be re-run safely.

Quick check to confirm whether it has already been run (read-only):

SELECT name, type_desc, create_date
FROM sys.objects
WHERE name LIKE '%Retention%'
ORDER BY name;

When I last checked, this returned no rows in QA, so it looks like the script has not been run yet. Once it's run, the same query should list the record retention objects.

These objects will also need to go to Prod along with the release, so it would be good to include the same script in the Prod change request.

Could you please confirm once it's done, or let me know if anything is blocking? I'm happy to join a quick call to walk through it.

Thanks,
Manikant
