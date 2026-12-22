# An imported baby could miss the welcome home from Grandma

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

Some imported babies could play in the house but every visit counted as
their first. The house could not locate the saved visit count or found a
negative number. Bringing the baby back from Grandma's skipped the usual
welcome home.

The original game increments the count on load (`0x58cbf3–0x58cc0f`).
For these imports, [the house](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/storage-page.mjs)
starts counting with the first visit here. The count stays with this baby
through room changes, play with other babies and a single-file restore.
**Download .baby** leaves the original data intact. Use
[Back Up](Babyz-Storage#back-up) to take the count with you.

[Generated tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/babyz-storage.test.mjs) bring both
kinds of baby home through File Manager and check the one-time greeting,
the unchanged download and the next visit after Restore. They also cover a
quiet exit, another tab closing late and a backup when browser storage is full.
