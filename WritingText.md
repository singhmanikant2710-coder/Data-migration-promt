After the code setup, we will rebuild the application feature by feature, using the legacy code as the reference (like-for-like):

1. BSC dashboard statistics and open-requests summary
2. BSC requests list, record details and emails list
3. Email viewer (secure, no files written to the server)
4. Daily Operations Status and email subscription
5. Application launcher (AD group based), plus final regression and security testing

Each phase will be tested against the legacy application on DEV before moving to the next. After that: DEV → QA (UAT) → PROD deployment using the CASRR-style pipelines.
