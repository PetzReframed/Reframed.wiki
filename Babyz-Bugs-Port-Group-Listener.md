# Play Together could reset a listener's reactions

After a toy lesson, adding a playmate let the first baby repeat a word immediately. A continuing baby also forgot recent corrections and could react to a sound twice in quick succession.

[Play Together](Babyz-Storage#play-together) passes the listener's timing to the same baby across the change. The end of the 42-update lesson wait counts only that baby's updates. A loud sound can trigger a new response after 28 full house updates. The count of times told no still drops by one on the 420-frame house clock. The same baby keeps recent cries, speech, calls on pickup and reactions to clothing. Dressing a baby a second time shortly after changing the group can still get a quieter response. Each history keeps one more timestamp than its largest urgency draw to allow for [how the original shifts the list](Babyz-Bugs-Original-A-Drama-Variable-Forgets-Its-Second-Oldest-Occurrence).

The same clock keeps the [search delay](Babyz-Bugs-Port-Lost-Standing-Wait).

[Playback](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/entry-playback.mjs) starts fresh for a new arrival. These counters belong to the visit and stay out of the baby file. [Group changes](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/babyz-storage.test.mjs) check two successive handoffs, a new listener and a fresh visit. [Lesson and search tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/idle-goal.test.mjs) check which clock advances each wait.
