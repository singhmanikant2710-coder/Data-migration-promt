UAT #238/#239/#240 follow-up – Notification emails go to a single recipient (no Cc/Bcc)

REQUIREMENT (Geoff)
- #239 CRO Complete → "Draft Review Complete" notification email: To = CRO_manager_email only. No Cc, no Bcc (do not pre-fill the CRO).
- #240 MGR Approval → "Review Approved" notification email: To = CRO_email only. No Cc, no Bcc (do not pre-fill the manager).
- Regular memo emails (Email button, Document Type) keep the #238 Bcc pre-fill exactly as today.

CHANGE (smallest)
- In the notification preset (useSaveAndNotify / ShareEmailDialog notification mode), leave Cc and Bcc empty. The user can still type addresses manually if they want.
- Nothing else changes (prompts, subject/body, save flow, server validation, memo emails, #253 attachments).

REPORT (in chat): CHANGED (file:line), before/after for both notifications and for a normal memo email, npx tsc --noEmit, npm run build, git status. Do not commit or push.
