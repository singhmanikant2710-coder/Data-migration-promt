Hi Srinivas,

Please find below a summary of the TM Dashboard use case and the launcher applications.

1. Purpose of the TM Dashboard
- BSC Tracking (main use): the Business Service Center team uses it to monitor request statistics (Today / MTD / YTD), the open request queue by Status / TMSO / Product / Owner, record details and the linked emails.
- Daily Operations Status: active and archived operational issues, with email subscription for alerts.
- Application Launcher: a single entry point to the TM applications, based on AD group access.

2. Launcher applications (from the legacy code, Login.aspx.vb)
- Total entries in the launcher: 24
- Still active: 10. These open from the TM Dashboard after the AD group check.
- Moved: 14. These have already moved to the Treasury Management Integrated Services (TMIS) Portal. In the current application, selecting one of them only shows a message with a link to the TMIS Portal (QA URL in the legacy config: https://tmutil-qa.ftbco.ftn.com/portal).

3. Approach for the new application
- The 10 active applications will work as they do today (AD group check, then login).
- For the 14 moved applications, I will keep the same behaviour as legacy by default. If the business prefers, they can be replaced with a single "TMIS Portal" link to avoid confusion.
- I will share the exact names of the 14 applications shortly.

Please let me know your preference.

Thanks,
Manikant
