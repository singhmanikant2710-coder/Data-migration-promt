CASRR – Monthly Upload fails for large files: "Unexpected token '<', "<!DOCTYPE"... is not valid JSON"

Context: John uploaded this month's Data Mart file on the Monthly Upload Process screen. Sizes: 01_DATA_01_Data Mart Trial.csv = 107 MB, .txt = 107 MB, Trial3.csv = 85.6 MB. The upload fails and the screen shows the raw JSON parse error. Likely cause: the API/IIS rejects the request body (413 / 404.13 HTML page), or processing exceeds the Azure App Service ~230 s request timeout. Expected monthly files can be 100–150 MB.

PHASE 1 – Read-only discovery (no changes). Report with file:line:
1. Frontend: the Monthly Upload page, how the file is sent (fetch/axios, FormData, through a Next.js API route/proxy or directly to the .NET API), and where response.json() is called without checking response.ok / content-type.
2. Next.js: any API route or rewrite/proxy in between and its body size limit (bodyParser sizeLimit, middleware, proxy timeout).
3. Backend: the upload/parse controller action(s), any [RequestSizeLimit]/[RequestFormLimits]/[DisableRequestSizeLimit], Kestrel MaxRequestBodySize, FormOptions.MultipartBodyLengthLimit, web.config maxAllowedContentLength / requestTimeout, and any client/HttpClient timeout.
4. Processing: whether the whole file is read into memory (ReadToEnd, MemoryStream, IFormFile.CopyTo, loading all rows into a list/DataTable), how rows are inserted (row-by-row vs SqlBulkCopy/batched), and roughly how long 1 MB takes.
5. Which file types are accepted (.csv/.xlsx/.txt) and how delimiter is detected.
Tell me the exact current limit that a 107 MB file hits and the most likely failing layer.

PHASE 2 – Plan the smallest generic fix (wait for nothing, but list it before coding):
a) Raise the size limit ONLY on the monthly upload endpoint(s) to 300 MB (endpoint attributes + FormOptions + web.config maxAllowedContentLength for IIS/Azure). Do not raise global limits for other endpoints.
b) Stream the file: read it line by line from the request stream (no full in-memory copy) and insert with SqlBulkCopy in batches (e.g. 10,000 rows) inside the existing transaction/staging logic. Keep the existing validation rules and column mapping unchanged.
c) If total processing can still exceed ~200 s for 150 MB, propose the smallest safe pattern (e.g. return 202 with a job id and let the page poll status) – explain, but implement it only if Phase 1 proves it is needed.
d) Frontend: before calling response.json(), check response.ok and content-type. Show clear messages: 413 → "The file is too large (max 300 MB)."; timeout/5xx with HTML → "The upload could not be completed. Please try again or contact support."; keep the backend's JSON error message when JSON is returned. Validate size on the client before upload.
e) No SQL schema change unless truly required; if needed, idempotent script in scripts/sql/ only.

PHASE 3 – Implement only the planned changes. Do not touch other uploads/screens, reports, or unrelated files.

PHASE 4 – Verify and report:
- Root cause (which layer and which limit).
- ADDED (file:line) and REMOVED/CHANGED (file:line).
- On-screen before/after (small file, 107 MB file, file > limit, wrong file type, empty file, rows with NULL/blank values).
- Approximate processing time for a 100 MB test file (generate a synthetic CSV locally with the same header; do not commit it).
- Confirm other upload endpoints and screens are unaffected and their limits are unchanged.
- Backend and frontend build results, git status.
Do not commit or push.

a) Make the monthly upload size limit configurable (appsettings: MonthlyUpload:MaxFileSizeMb, default 500). Apply it ONLY to the monthly upload endpoint(s) via endpoint attributes/FormOptions, and set web.config maxAllowedContentLength to match (IIS/Azure). Do not raise global limits for other endpoints. The frontend size check must use the same limit (expose it from the API or runtime config, not hard-coded).
