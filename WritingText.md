#262 – Fixed (per your decisions). Tested in Dev and pushed to the develop branch. Not yet deployed to QA.

What changed:
- Initial Memo, Final Memo and CAS Linesheet now use the same formatting rules for every comment field:
  • One Enter = next line with no extra space; two or more Enters = one blank line.
  • Separate paragraphs pasted from Word or web pages keep a blank line between them; line breaks pasted from a PDF are kept as they are.
  • 11pt for narrative sections and 10pt for comments inside tables; bold, italic, underline, lists, tables and pictures are kept.
  • Fonts, font sizes and colours that come in with pasted text are not shown; colours and highlights added with the CASRR toolbar are kept.
  • An empty Scorecard comments section is hidden in all three reports.
- The Linesheet no longer merges pasted Word paragraphs or loses their bold/italic.
- Pasting into the Review Form comment boxes now removes the hidden Word/PDF/web formatting (fonts, sizes, colours, spacing) automatically, while keeping bold, italic, underline, lists, tables and pictures.
- Missing hyphens: Word sometimes stores hyphens as special characters (e.g. "non-breaking hyphen", as in "quarter-by-quarter" in review 21738 in QA) that the PDF font could not print. These now print correctly in all PDF reports.

Note: text alignment (centred/justified) is kept as entered – please let me know if you'd prefer all comments left-aligned.

Tested in Dev: one/two/several Enters, bold and coloured large-font text pasted from Word, special hyphens, and an empty Scorecard comment – all three reports showed identical formatting.

Please re-test with review 21865 (and your hyphen example) once deployed to QA.
