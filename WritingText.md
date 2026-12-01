Hi Geoff,

Here is a step-by-step guide for testing #232 (protection against two people overwriting each other's changes).

WHAT THE FEATURE DOES
Before this change, if two people had the same review open and both clicked Save, the second Save silently overwrote the first person's changes. Now CASRR checks, when you click Save, whether someone else saved the same review after you opened it. If they did, your Save is stopped, nothing is overwritten, and you see the message:
"This review was updated by another user. Please refresh to see the latest changes before saving."
Your unsaved changes stay on your screen, so nothing you typed is lost.
Note: the same review open in two browser tabs is treated the same way as two different people.

WHAT YOU NEED
Either two people (e.g. you and another CRO), or one person with the same review open in two browser tabs/windows. Use a QA review that is not locked.

TEST 1 – The second Save is stopped
1. Person A and Person B (or Tab A and Tab B) open the same review.
2. Both click Edit.
3. Person A types "TEST A" in Key Risks and clicks Save. The review saves normally.
4. Person B (without refreshing) types "TEST B" in Key Risks and clicks Save.
   Expected: Person B sees the "updated by another user" message; "TEST B" stays on Person B's screen; nothing is saved for Person B.
5. Person A refreshes the page.
   Expected: Person A still sees "TEST A" – it was not overwritten.

TEST 2 – Saving different tabs is also protected
Repeat Test 1, but Person A edits Key Risks and Person B edits a different tab (e.g. Scorecard comments).
   Expected: Person B's Save is still stopped. The check is for the whole review, so a person always sees the latest version before saving.

TEST 3 – What happens after the message (Refresh)
After the message in Test 1 or 2, Person B clicks Refresh. The latest version of the review loads (including Person A's changes), and a box "Restore unsaved changes?" appears with three choices:
- Restore and save – saves Person B's changes on top of the latest version. In the fields Person B changed, Person B's values replace Person A's. Use this when you are sure your values should win.
- Discard draft – throws away Person B's unsaved changes and keeps the latest saved version.
- Decide later – closes the box without saving, so Person B can first look at what Person A changed before deciding what to re-enter.
   Expected: each button behaves as described, and no change is saved without someone clicking Save or Restore and save.

TEST 4 – Normal work is not affected
One person, one tab: edit and save several times in a row, on different tabs, add and delete a covenant or policy exception.
   Expected: no "updated by another user" message appears at any point.

GOOD TO KNOW
- If a review is open in a browser from before the new version was deployed, the first Save may show the message once. Refreshing the page resolves it.
- Closing the message (X) keeps your unsaved changes on screen; you can copy anything you need before refreshing.

Happy to walk through this together on a call if that is easier.

Thanks,
Manikant
