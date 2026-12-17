CASRR – Distributed Date lock rules (READ-ONLY investigation, no code changes)

Geoff's question: Distributed Date is locked once saved, even for Managers/Admins. He wants to know exactly which rules prevent editing it, and why. He also found a workaround on a cancelled review: Edit → enter a MGR Approval date → clear Distributed Date → clear MGR Approval date → Save. That worked.

Report with file:line (frontend and backend):
1. Every rule that makes Distributed Date read-only or disabled: role checks, Locked/Cancelled status, dependency on MGR Approval / CRO Complete / Finalized dates, "once saved" logic, and any backend validation that rejects a change.
2. The exact condition under which the field becomes editable again (explains Geoff's workaround). Is the workaround an intended path or a gap?
3. Backend validation on Save: can Distributed Date be changed or cleared through the API when the UI disables it? Which date-order rules apply (e.g. Distributed requires MGR Approval; Distributed >= Approval)?
4. Can the workaround leave inconsistent data (e.g. a Distributed Date without a MGR Approval date, or Finalized without Distributed)? Show the exact sequence if yes.
5. Any comments, commit messages or UAT/bug references (git log -S on the relevant condition) that explain why it was locked down – e.g. Access parity or a Geoff request.
6. What the smallest change would be to let Managers/Admins edit/clear Distributed Date directly (list only, do not implement).

Do not change any code. Do not commit or push.


Hi Geoff, thanks for the details – and good find on the workaround! It's fine to use for now on the cancelled reviews.

I'll check the exact rules that lock the Distributed Date, the reason it was locked down, and why the workaround allows it to be cleared, so we can make sure it can't leave the dates in an inconsistent state. I'll send you a short summary, and if you'd like Managers/Admins to be able to edit it directly, I can propose a clean option for that in January.

Enjoy your day off and have a great weekend!

Manikant
