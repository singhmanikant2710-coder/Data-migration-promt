Next steps after the code setup – TM Dashboard

Once the project foundation is aligned with the CASRR setup, we will rebuild the application feature by feature, using the legacy code as the functional reference (like-for-like behaviour, no new features unless confirmed):

Phase 2 – BSC Dashboard statistics
- Rebuild the "BSC Tracking Requests" panel (Requests Received/Closed, Status Changes for Today/MTD/YTD, average days open/to complete) and the BSC inbox count.
- Rebuild the open-requests summary with the Status / TMSO / Product / Owner views.
- Same SQL logic as legacy, rewritten as parameterised queries.

Phase 3 – BSC Requests and Record Details
- Requests list with filters, record details page, record search and the linked emails list.
- Access restricted to BSC users (as per the business decision).

Phase 4 – Email Viewer
- Display stored BSC emails and attachments securely (sanitised content, attachments streamed – no files written to the server).

Phase 5 – Daily Operations Status
- Active/archived issues list, "Last Updated" rule, and the email subscription (single safe transaction).

Phase 6 – Application Launcher and final hardening
- AD-group-based launcher for the live applications, "moved to TMIS Portal" handling, quick links.
- End-to-end regression testing against the legacy application, accessibility checks and security scan (Veracode).

For each phase:
- Compare the new screen and data with the legacy application on DEV.
- Unit tests, build and security checks must pass before moving to the next phase.
- Code is committed to the new Azure DevOps repository once it is created.

After all phases: deployment to DEV → QA (UAT with the business) → PROD, using the CASRR-style pipelines set up by the cloud team.
