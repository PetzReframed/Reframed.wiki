# File Manager refused custom clothing with a different shape

[File Manager](Interface-Local-Files) | [Interface bugs](Interface#bugs)

A garment built from an existing hat can use the Shirt slot and attach
to a different part of the pet. File Manager compared the new garment
row by row with the original hat. Even a valid model with its own
closet ID failed that comparison.

The [item reader](https://github.com/PetzReframed/Reframed/blob/main/web/petz/browser-item-file.js) checks a
self-contained Add Clothing model against the
[clothing slots](https://github.com/PetzReframed/Reframed/blob/main/web/petz/native-clothing-categories.js).
The first ball attaches to the pet. A cat and a dog can use separate
anchors. Each following ball refers to an earlier ball in the garment,
and lines must join two distinct balls in that model. The game uses
the checked rows while File Manager keeps the original upload for download.

A second check rejected resized Petz 4 closet pictures because it
expected the original unpacked pixel offsets. The
[filmstrip converter](https://github.com/PetzReframed/Reframed/blob/main/web/petz/browser-item-sprites.js)
checks each offset against the total area of the preceding frames
in its sequence. Frame counts, sequence names and encodings still
have to match the stock animation.

The [import tests](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/browser-item-file.test.mjs)
decode both species, check the stock replacement restriction and
reject broken attachments, texture references and frame offsets.
