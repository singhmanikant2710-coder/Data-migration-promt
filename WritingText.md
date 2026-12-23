Accepted. Please also add `npm test` to the frontend Validate stage in the pipeline.

New issue: on the first load of the portal, the "BSC Request Statistics" card takes long / does not show its data; after clicking Reset it appears immediately. Please:
1. Measure and report the timings of /api/v1/bsc/stats and /api/v1/bsc/inbox-count on first load vs after Reset (API logs + browser network).
2. Make sure the statistics and the inbox count are fully independent: the stats card must render as soon as /stats returns, and the inbox row loads separately (its retries/back-off must never block or delay the statistics). Check that the initial fetch is actually triggered on first render (no missing dependency, no state that only Reset sets).
3. Show a skeleton/loading state while loading, and a timeout with "Try again" if the API does not answer.
4. If the delay is the first SQL connection (cold start), say so and how long it takes; do not add caching without asking me.
Report the root cause, the fix (file:line) and test results. Do not start servers. Do not commit or push.
