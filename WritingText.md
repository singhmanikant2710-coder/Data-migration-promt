Phase 4 accepted pending my browser check. Four follow-ups:

1. Dependencies: the report lists "HtmlSanitizer 1.10.88" and "HtmlSanitizer 1.11.26". List the exact package names and versions that are direct references (I assume one is AngleSharp), with publish dates and licences.
2. Inline cid images: the sanitiser removes data: images (EmailHtmlSanitizer.cs:68), but embedded cid images are delivered as data: URIs. Confirm (file:line) that cid embedding happens AFTER sanitising (only for images that passed the policy), and point to the test that proves an embedded inline image is present in the final body.
3. SecurityHeadersMiddleware.cs:54: an endpoint-set CSP must not be able to weaken the default. Restrict the override to the attachment-download endpoint only (e.g. an explicit endpoint metadata/attribute), and add tests: normal API responses always get the default CSP; the download gets "sandbox"; any other endpoint that tries to set a CSP still gets the default.
4. Download link: revoking the object URL after 1 second can cancel the save in some browsers. Revoke it after the click has been processed with a safe delay (or on the next tick plus a longer timeout), and keep nothing in browser storage.

Report CHANGED files (file:line) and test results. Do not start servers. Do not commit or push.
