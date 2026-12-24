PHASE 4 – Email Viewer: DISCOVERY ONLY (read-only, no code changes yet). Report in chat.

Map the legacy email viewer completely with file:line:
1. Emails.aspx / Emails.aspx.vb: how an email is loaded (by id from Lookup/Emails), every query, which columns (the Email image column, attachments), how the body is decoded and rendered (HTML/plain/MSG/EML), how attachments are listed and downloaded, any file-system access (the Emails/ folder, paths), and response headers/content types.
2. ExchangeEmails.asmx usage (GetBSCInbox and any other methods): endpoint, auth, what data comes from Exchange vs the database.
3. Access control in legacy for Emails.aspx (expected: none – confirm).
4. Security risks in the legacy implementation: XSS through email HTML, path traversal, unsafe content types, large files, script/active content in attachments, sensitive data exposure.
5. Data on DEV: how many emails exist, typical sizes, formats found (sample metadata only – do NOT print email content, addresses or attachment contents).

Then propose the secure design for the new app (no code yet):
- endpoints (metadata, body, attachment download), BscAccess + 404 rules, record-to-email link check (an email can be opened only through a record the user may see);
- HTML sanitisation approach (server-side allow-list, no scripts/styles/remote images by default, CSP for the viewer), plain-text fallback;
- attachment download: Content-Disposition attachment, safe file names, content-type allow-list, size limits, no inline execution, nosniff, no-store;
- audit logging of email/attachment access (never the content);
- what stays out of scope (e.g. the committed Emails/ folder must NOT be copied).

List open questions for me. Do not commit or push.
