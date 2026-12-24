Excellent discovery. Answers, then implement Phase 4.

1. Email styling: strip all inline CSS and <style>. Keep basic structure tags (p, br, b, strong, i, em, u, ul, ol, li, table, thead, tbody, tr, th, td, a, h1–h6, blockquote, pre, span, div) so emails stay readable.
2. Inline cid: images: embed server-side as data: URIs, only png/jpeg/gif (never SVG), max 2 MB each and 10 MB per email; otherwise show them in the attachment list. Allow img-src data: only if the viewer needs it, and document the CSP change.
3. Remote images: always blocked (no "Show images" button). Document as an intentional deviation.
4. Attachments: BLOCK executable/script types (exe, dll, com, bat, cmd, ps1, psm1, vbs, vbe, js, jse, wsf, hta, msi, msp, scr, jar, lnk, reg, cpl, svg) – listed as "Blocked for security" and not downloadable. Allow-listed types download with their content type; everything else (html, htm, eml, msg, zip, wav, unknown) as application/octet-stream.
5. Limits: display up to 25 MB per email, attachments up to 25 MB. Check DATALENGTH(Email) in SQL BEFORE loading the blob, so oversized emails are never read into memory.
6. Nested .eml/.msg: download only.
7. Emails linked to several records: allowed through any linked record the user can see (link check per request).
8. To/CC: show them (as legacy); never log them.
9. Audit only opening an email and downloading an attachment (not listing). Retention: follow the platform log settings; add a TODO in DEPLOYMENT.md "Confirm audit log retention with FHN security".
10. Unlinked emails stay unreachable – confirm with a test.
11. Yes: add MimeKit and HtmlSanitizer (Ganss.Xss) – pinned versions, at least 7 days old, no known vulnerabilities, MIT-compatible licences; report versions.
12. Date Received: M/d/yyyy hh:mm tt in the BusinessTime time zone; source = XML DateTime element or the MIME Date header.

Implement the secure design exactly as proposed (record-scoped endpoints only, one read-only SQL constant, in-memory parsing, XML without DTD/external entities, sandboxed iframe, attachment headers, audit category TMDashboard.Audit.EmailAccess, no disk writes, nothing copied from the legacy Emails/ folder). Add tests for every rule above: authorisation and 404s, link check, sanitiser (script, event handlers, javascript: links, style, remote images, SVG), cid embedding limits, blocked and octet-stream types, file-name cleaning (.., \, /, control chars, empty), size limits, malformed XML/MIME, audit entries without content.

Frontend: e-mail subjects on the record page open the email view (header fields as text, body in the sandboxed iframe, attachment list with download buttons and "Blocked for security" labels), loading/error/too-large states, Back to the record.

Report the SECURITY CHECKLIST (all 10 items, PASS / N/A with file:line), a legacy vs new comparison on DEV for at least 5 emails (XML and MIME, with and without attachments – metadata only, no content printed), ADDED / CHANGED / REMOVED files with file:line, and build/test/lint/typecheck/audit results. Do not start servers. Do not commit or push.

Also: your two copies of the discovery report show different figures (Lookup rows 2,084,600 vs 2,284,600; MIME sample with attachments 253 vs 440 and largest 10.2 MB vs 19.2 MB; newest-500 XML with attachments 0 vs 411). Re-run those metadata counts (read-only) and report the correct values, including the exact number of duplicate/multi-record Lookup links and unlinked emails, measured directly rather than derived.
