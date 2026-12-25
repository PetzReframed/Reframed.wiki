# The adoption certificate could show bare eye circles

The sitting portrait drew lashes and then added plain iris circles over
the picture. It skipped the eyelids and the clipping used for eyes in the room.

[The portrait](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/live-models.mjs) now uses the game's
[eye drawing](Babyz-Live-Drawing) with the irises centered and the lids
in their starting position. Both twins use their own colors. A page without
lid colors keeps the simple overlay.

[Generated portraits](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/eyelashes.test.mjs) check
the lid edge, the iris, the lashes and both certificate pictures during a
blink. The [stock appearance checks](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_adoption.py)
compare an adoption with the same appearance read back from its file.
