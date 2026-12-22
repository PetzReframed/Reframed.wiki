# An imported baby could forget word practice on reload

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

Some imports have readable care but a word list the house cannot locate
or interpret. The baby could still practice a pronunciation using the
house dictionary. The improvement disappeared when the player switched
babies or reopened the house.

[The house](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/storage-page.mjs) now keeps those lessons
with the individual baby, including practice as a playmate. Restoring a
single `.baby` keeps that practice in the browser. **Download .baby** and
File Manager preserve the original word data. Use
[Back Up](Babyz-Storage#back-up) to take the lessons to another browser.

[Generated tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/babyz-storage.test.mjs) teach
the same word to a baby with no known list location and one with an
out-of-range score. They check the downloaded bytes, recall after a
single-file restore and practice carried through a household backup.
