# Hair edits disappeared on import

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

The [house](Babyz-Storage) could choose a baby's saved variation but always drew the original hair for that variation. Changes in the two Linez caches disappeared even if the cached style had all the same strands.

The [save reader](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/save-layout.mjs) accepts matching caches with up to 64 integer attachment rows. The [live model](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/live-models.mjs) keeps the original order, groups and parents. A visible ball in group zero can take its saved position, color, diameter, outline, fuzz and a recognized stock texture. The house leaves hidden attachments alone. The original uses them for more than drawing, including the [toy landing point](Babyz-Autonomous-Play).

After the stock rows, a save can add cosmetic balls in group zero attached directly to the body. An explicit head area turns with the head. Area zero follows the parent. The house requires the original order and a matching form for these extensions. If any extra row cannot be used, the entire extension is skipped so a connecting line never picks up a different endpoint.

The [fixture tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/house-appearance.test.mjs) cover invalid sizes, offsets, references and textures. A [generated baby](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_adoption.py) with a changed strand, two extra curls and a line between them also matches the reference conversion from four angles. Changes to a stock parent and custom bitmaps remain outside this path.
