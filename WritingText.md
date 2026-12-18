Subject: TM Dashboard Web App – Access Required to Start Migration

Hi Srinivas,

I hope you are doing well.

Thank you for sharing the WillTell Confluence pages. They were very helpful. I have gone through the TM Dashboard Web App documentation and identified the access I would need to start the migration.

Application overview:
- Application: TM Dashboard Web App (Treasury Management sign-in portal and BSC request dashboard)
- Tech stack: ASP.NET Web Forms (VB.NET), .NET Framework 4.7.2, hosted on IIS
- Latest release: 5.5.1 (branch: release/5.5.1)
- Dev server: dc0dtmu02.FTBCO.FTN.COM

Access required:

1. Source code (Bitbucket)
   - Repository: firsthorizon/tmutil-iis-webapp-tmdashboard
   - It currently shows "Repository not found", so I believe I need to be added to the repository.

2. Database (DEV – read access for my Windows account)
   - Server: FEDV2K16SQL01\SQLDEV01 (Integrated Security)
   - Databases: TMSYSTEMSDEV, TMBCSDEV, OPS_STATUS_DEV
   (The QA databases on FETS2K16SQL01\SQLTEST01 use the application SQL login documented on the Treasury Management Dashboard Confluence page.)

3. AD groups (DEV and QA), required for login, BSC details and redirect testing
   - G-TMD-BSC_TRACKING_DEV_BSCUSER / G-TMD-BSC_TRACKING_QA_BSCUSER
   - G-TMD-BSC_TRACKING_DEV_BSCADMIN / G-TMD-BSC_TRACKING_QA_BSCADMIN
   - G-TMD-OPERATIONS_STATUS_DEV_OPSUSER / G-TMD-OPERATIONS_STATUS_QA_OPSUSER
   - G-TMD-DOCUMENT_ARCHIVE_DEV_DOCARCUSER / G-TMD-DOCUMENT_ARCHIVE_QA_DOCARCUSER
   - G-CINC-AcctMgmt_User_DEV / G-CINC-AcctMgmt_User_QA

4. Jenkins (view access)
   - Job: TMWebApps/TMDashboard_WebApp, to understand the current build and deployment process

Could you please guide me on the process to request these, or let me know whom I should reach out to? I would be happy to raise the requests myself if needed.

Thank you for your time and support.

Best regards,
Manikant Singh
