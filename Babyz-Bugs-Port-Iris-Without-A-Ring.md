# Drawing an iris without a ring could stop a portrait

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

A saved iris can have no ring. A ring wide enough to fill the iris also
becomes a solid circle in the original drawing. In both cases the
[eye renderer](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/ball-model-drawing.mjs) left out the
ring colour, then passed an undefined colour to the shared drawing routine.
That routine accepts an explicit empty outline or a colour.

The renderer now asks for an empty outline whenever the iris has no
separate ring. The [eye check](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/eyes.test.mjs) checks
the fill at the centre. The [download check](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/babyz-storage.test.mjs)
draws a portrait from an imported baby with plain irises and a visible outfit.
