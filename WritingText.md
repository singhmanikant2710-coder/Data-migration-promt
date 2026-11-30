UAT #262 – Memo / Linesheet comment formatting: implement agreed rules + hyphens dropped in PDFs

Use your earlier #262 discovery (HtmlRichText, Linesheet <div style="font-size:11px"> wrapper, empty paragraphs dropped, no paste clean-up).

GEOFF'S DECISIONS (final)
1. One Enter = next line, NO extra gap. Two Enters (empty paragraph) = ONE blank line.
2. Three or more Enters = collapse to ONE blank line.
3. Pasted Word paragraphs (separate paragraphs / "space after") = blank line between them.
4. Keep CASRR toolbar formatting (bold, italic, underline, lists, toolbar colour/highlight). Drop pasted fonts, font sizes, colours, backgrounds, line-height, margins and mso-* styles.
5. Text pasted from a PDF: keep its line breaks (no joining).
6. Pasted tables and pictures stay as today (#193/#194).
7. All memos/Linesheets re-render with the new rules (generated on demand).
8. Empty Scorecard comments: hide the section in all three PDFs (no "-").
9. 11pt for full-width narratives, 10pt for comments inside tables, in all three PDFs.

NEW BUG (same ticket): hyphens are dropped in PDF output. Review Form shows "pre- and post-distribution" and "year-to-date"; Initial/Final Memo and CAS Linesheet show "pre  and post distribution" and "year to date". QA example: review 21865 (2025 Tax Equity Partners Sub-25, LLC), Risk Rating Justification.

PHASE 1 – READ-ONLY (short)
- Hyphen root cause with file:line: ensureHyphenationDisabled / Font.registerHyphenationCallback splitting on "-" and dropping it? non-breaking hyphen (U+2011), soft hyphen (U+00AD), en dash or other Unicode hyphens missing from Helvetica/DejaVuSans? an HTML entity or text-normalising regex? Check all three PDFs and every other PDF that uses the same callback/font.

PHASE 2/3 – IMPLEMENT (smallest generic change)
A. PDF rendering (do first): implement rules 1–3, 5, 8, 9 as an opt-in mode of HtmlRichText used by Initial Memo, Final Memo and CAS Linesheet only (all their comment fields). Remove the Linesheet <div style="font-size:11px"> wrapper and pass the base size instead. Align the memos' plain-text fallbacks with the same rules. Other PDFs (CRM Summary, CRM Summary Table, Summary for Management, Findings for Management, Findings & Observations, UTR, Checklist) must not change.
   - Keep #194 one-line-per-<br> splitting and #241 page-break behaviour; update #241 height estimates for the new spacing.
   - Word fake bullets (Symbol "•", \uF0B7) render as "•".
   - Pasted font-size/font-family/colour/background ignored in these PDFs; toolbar colour/highlight kept (decide how to tell them apart and report it – e.g. toolbar output form vs pasted spans).
B. Hyphens: fix so every hyphen/dash typed or pasted appears in all PDFs exactly as in the Review Form; no change to hyphenation being disabled (no auto word-splitting).
C. Paste clean-up in the editor (rule 4): onPaste handler in RichTextEditor, enabled ONLY for Review Form comment boxes (Help Tips and Email modal keep current behaviour). Keep p/div/br, b/i/u/strong/em, lists, tables, images; drop style/class/font/span styling, mso-*, <o:p>, Word conditionals; Word blank paragraphs → one empty paragraph; keep PDF-pasted line breaks. Must work with #248 Undo, #177 drafts and #254/#263 staging.

Do NOT decide silently – list any open decision with a recommendation.

PHASE 4 – VERIFY + REPORT (in chat, not in a file)
- Hyphen root cause, ADDED / CHANGED / REMOVED (file:line).
- Before/after renders for: one Enter, two Enters, five Enters, Shift+Enter, Word paste (paragraphs, bold, bullets, 14pt Calibri, coloured text), PDF paste, web paste, toolbar colour/highlight, table, image, hyphens/dashes ("pre- and post-distribution", "year-to-date", en dash, em dash, non-breaking hyphen), empty Scorecard comments – in all three PDFs, showing they now match.
- Confirm other PDFs and the #257 Excel exports unchanged.
- npx tsc --noEmit, npm run build, unit tests.
- git status (restore next-env.d.ts / tsconfig.tsbuildinfo; leave pre-existing SQL scripts and devin-output/ alone).
- Do not commit or push.
