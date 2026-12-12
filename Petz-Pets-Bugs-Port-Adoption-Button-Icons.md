# Pet icons crossed the button edge

In the Petz 4 Adoption Center the pet icons already have a four-pixel left
inset and a two-pixel top inset. Adding the Petz 5 offset placed the bottom
four rows outside the button.

[Button geometry](https://github.com/PetzReframed/Reframed/blob/main/web/petz/native-adoption-geometry.js) now uses
the restored icon anchors directly for both pet slots. The
[geometry test](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/native-adoption-geometry.test.mjs)
checks both rows with the buttons up and down.
