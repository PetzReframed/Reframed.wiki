# Changing playmates could cost a baby another point of fullness

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

Apply **Play Together** or save a different appearance just after feeding a baby. Rebuilding the house could immediately lower fullness, energy and medicine by another point. A few quick changes could undo the fullness from a meal.

The original `XBrain::Update` (`0x49339d–0x49340b`) takes one step after a deadline measured in units of 17 ms. At the [rate for these values](Babyz-Feeding#hunger-and-fatness-over-time) it then waits 1,800 units. The house already kept that deadline on room changes. Rebuilding the page started every baby again at zero.

The [house](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/storage-page.mjs) now passes the next eligible time in the same one-use tab record as the [play minute](Babyz-Bugs-Port-Play-Minute-On-Switch). Each returning member of the group gets their own deadline. [Playback](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/entry-playback.mjs) accounts for the new page's clock origin and keeps the same time through repeated changes. A late update still takes one step. A new guest, a replacement starter, a new visit or a backup restore starts with a fresh clock. Blocking tab storage also starts fresh clocks.

The [house tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/babyz-storage.test.mjs) change the group, the lead baby, the launch day and the starter's identity. The [Kitchen tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/kitchen-feeding.test.mjs) follow all three values across repeated page changes and the next deadline.
