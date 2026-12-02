TREASURY MANAGEMENT / IOLTA – USER MEETING QUESTIONS

1. Scope
   1. Is this the "IOLTA Enhancements" project (TMUTIL-4557 / DEPSYS-884)?
   2. Is 31 Jan 2027 still the target go-live date?
   3. Which modules are in scope: Administration, ACH, Remittance, Fee Charging, Account Clean-up?
   4. Are the IOLTA monthly reports also part of the new application?

2. Users & Roles
   5. Who uses the application today, and how many users are there?
   6. Who can add or edit data, and who can only view it?
   7. Is there an approval or maker-checker step anywhere?

3. Current MS Access Application
   8. Can you walk us through the application live, screen by screen?
   9. What tasks are done daily, monthly, and quarterly?
   10. Can you share a copy of the Access file (.accdb/.mdb)?
   11. Is it linked to SQL Server, Excel, or any other source?
   12. Which forms, reports, and macros are still used, and which are obsolete?

4. Data Sources
   13. How does IOLTA account data come from Hogan (file extract, DB feed, or manual entry)?
   14. How often is the data refreshed?
   15. How are IOLTA accounts identified (only Hogan SubProduct 58, or other criteria too)?
   16. Is the TM_PLATFORM_TEST database related to this application?

5. Business Logic
   17. How are fees calculated and charged to the master account?
   18. How is interest calculated on IOLTA accounts?
   19. Who receives the remittance (e.g., state bar foundation), and how is it calculated?
   20. Can you share sample input data and expected output from past months for validation?

6. ACH & Remittance
   21. Do we generate an ACH/NACHA file? Where is it sent?
   22. Who reviews or approves it before it is sent?
   23. Is there a fixed file format we must follow?

7. Reports & Outputs
   24. What is published to TM SharePoint, and in what format (Excel/PDF)?
   25. Who consumes the output, and is any other system or team dependent on it?

8. Pain Points & Expectations
   26. What are the biggest problems or manual steps today?
   27. What are the must-have features for go-live, and what can come in a later phase?

9. Security & Compliance
   28. Do you need an audit trail (who changed what and when)?
   29. Are there record retention or compliance requirements?
   30. Should access be controlled through AD groups?

10. Next Steps
   31. Who is our primary SME for day-to-day questions?
   32. Is there an existing BRD/FRD or any requirement document?
   33. Who will perform UAT?
   34. Can we get access to the Access file, the Jira tickets, SharePoint, and the database?
   35. How often should we meet for follow-ups?
