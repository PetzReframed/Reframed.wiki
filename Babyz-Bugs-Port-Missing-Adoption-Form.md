# An imported baby could lose its stock appearance without a code

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

An original save can have an empty or unreadable adoption code and still carry the name of its stock form. Import used the appearance selected for the current baby and skipped the saved variation and colors. Even a different line ending or eyelid color in one of the two appearance records could hide a form named in both.

The original `Linez::GetOneStrVal` (`0x4b9b68`) keeps the `[Little one]` name in its own field. `LnzInfo` writes the two caches separately (`0x5e89c9` and `0x5e89db`). `BabySprite::UpdateLinezFileStuff` averages the forms (`0x58beb4`) before applying the [separate binary colors](Babyz-Save-Layout#saved-colors) (`0x58bf48`).

The [form lookup](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/save-copy.mjs) gives a valid header code precedence. For a missing or invalid code the [layout reader](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/save-layout.mjs) checks the complete save and requires one `[Little one]` section with one filename in each primary record. The names must identify the same one of the sixteen stock forms, ignoring case. Paths, repeated names, duplicate sections and unknown or conflicting names leave the selected appearance in use. No file is opened by that name.

When the records differ, the house uses the identified stock form, saved variation and separately marked colors. It leaves both sets of drawing rows untouched. This fallback does not reproduce the original averaging or authorize [writing new spots](Babyz-Save-Layout#illness-in-an-existing-file).

The [import tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/babyz-storage.test.mjs) generate babies, change the preview, restore a backup and compare the downloaded appearance records. The [drawing tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/house-appearance.test.mjs) check the separate colors with a dependent baby in the file. The [original resource comparison](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_adoption.py) checks the filename for each stock form.
