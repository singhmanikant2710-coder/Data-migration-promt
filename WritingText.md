Hi Gangai,

I hope you are doing well.

I am working on the new TM Dashboard application (replacing the legacy TM Dashboard web app). Srinivas confirmed that it will follow the same setup as CASRR, and that you would help with the infrastructure. Whenever convenient, could you please help with the following?

1. Azure DevOps
   - A new repository for TM Dashboard
   - Backend and frontend CI/CD pipelines (same structure as CASRR), with dev/qa/prod environments

2. Hosting (dev/qa/prod)
   - Two Web Apps for Containers (API and Web), same as CASRR
   - Container registry access, Key Vault and Application Insights

3. Entra ID app registration (same pattern as CASRR)
   - Sign-in for the web app, an API scope, and Microsoft Graph User.Read
   - The required AD security groups added to the app's group claims (I can share the exact list)

4. Network connectivity (important)
   Unlike CASRR, this application uses on-premises SQL databases:
   - DEV: FEDV2K16SQL01\SQLDEV01
   - QA: FETS2K16SQL01\SQLTEST01
   - PROD: FEPR2K16SQL01\SQLPRD01
   It also calls an on-premises Exchange web service. Could you please confirm whether the Azure web apps can reach these, or what would be needed?

I have a detailed checklist (service connections, resource names, settings) that I can share, or we can go over it on a quick call if that is easier for you.

Thank you so much for your help.
