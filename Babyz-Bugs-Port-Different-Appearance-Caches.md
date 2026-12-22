# Different appearance records hid clothes and saved colors

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

An imported baby could arrive in default clothes and lose its individual colors in the room. An outfit change could also stay behind on download. The stock house ignored the wardrobe and the separate color record if the two saved appearance descriptions differed, even by a line ending.

The [reader](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/save-layout.mjs) locates the wardrobe after the second cache and checks the rest of the body before returning offsets. The [wardrobe](Babyz-Clothing#taking-an-outfit-with-a-saved-baby) still requires known garments. When the two descriptions disagree, the house uses neither one's text for appearance. A verified adoption code can still identify the form for [binary color changes](Babyz-Save-Layout#saved-colors).

The [storage regression](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/babyz-storage.test.mjs) changes one cache in a generated save with a dependent. It checks the live outfit and eyelids, changes clothes, downloads and restores them, and compares the cache, dependent and portrait bytes. [Drawing checks](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/house-appearance.test.mjs) cover marked balls, inactive flags and paint groups. The [original instruction comparison](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_save_layout.py) checks the separate cache reads, clothing load and color application.
