# A prepared house could lose newly learned words on Restore

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

A baby on a house page prepared with `--saved-baby` and `--voice` could learn new ways to say a toy's name. **Download .baby** kept the scores of the original sounds and omitted the new ones. For a baby with a partial vocabulary, restoring that very copy could clear the new sounds from the browser too.

[House storage](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/storage-page.mjs) now compares the prepared offsets with the browser's full reading of the save. When both agree, the [word writer](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/care-fields.mjs) appends missing pronunciations to the copy. A baby who started with an empty list gets the complete [dictionary](Babyz-Save-Layout#word-memory) with practice applied. If the page knows only individual fields, the download keeps the original list length and **Back Up** carries the new practice.

[Restore](Babyz-Storage#restore) checks every added pronunciation and its strength, removes the additions from a temporary copy and compares the rest as before. A prepared page still accepts older downloads. When the original list length is unchanged it restores scores in existing slots and keeps browser additions.

[Generated tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/babyz-storage.test.mjs) check each list type, a dependent, an earlier copy and a page with only individual offsets. They also check that an incomplete dictionary or a change to the starting weight prevents the restore. The [original comparison](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_save_layout.py) covers how the game learns and stores each new sound.
