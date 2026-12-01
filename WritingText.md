Hi Samuel,

Quick update on the CASRR Veracode scan (webapp-casrr, sandbox casrr/api-qa, scan casrr/api-20261124.3):
- We reviewed the reported flaws. Two real issues were found during the review and fixed: HTML loaded into the rich-text editor is now sanitized with DOMPurify before rendering, and the leave-page navigation now only allows relative (same-site) paths.
- The remaining flagged items are false positives (e.g. a React hook named "execute" flagged as SQL, Help Tip HTML already sanitized with DOMPurify, and array .push() calls flagged as redirects). After the next QA scan, I'll submit "Mitigate by Design" proposals for these, together with the pending #64/#65/#66, with the technical justification for each.

Please let me know if you'd like to review any of them together.

Thanks,
Manikant
