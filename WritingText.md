Hi Geoff,

I checked the rules for the Distributed Date – here's a short summary:

Why it gets locked:
1. UAT #212 – Distributed Date can only be entered or edited when a MGR Approval date exists. This was added so a review can't be marked as distributed before it's approved.
2. UAT #249 – If the sample is Closed and the review has a Finalized date, Distributed Date is fully locked, even for Managers.
3. When a review is unlocked (General, Reconsideration or Appeal), the MGR Approval and Finalized dates are cleared, but the Distributed Date is kept. Because there is no longer a MGR Approval date, rule 1 then locks the Distributed Date – which is why it looked "locked once saved, even for Managers/Admins".

About your workaround:
Entering a temporary MGR Approval date makes the Distributed Date editable, so you can clear it, and then clearing the approval date again before saving works. It's safe to use for clearing the date, but it isn't an intended path – it works because the screen doesn't undo the cleared value when the approval date is removed.

Options for the future (your choice):
- Allow Managers/Directors to clear or edit the Distributed Date directly, even without a MGR Approval date, while keeping the Closed/Finalized lock (#249) as it is.
- Optionally, also clear the Distributed Date automatically when a review is unlocked, so it doesn't get stuck.
- And close the workaround gap so it only works for Managers/Directors.

Please let me know which option you prefer, and whether "Admins" should be included along with Managers/Directors. I can pick it up in January after the Prod release.

Have a great weekend!

Manikant
