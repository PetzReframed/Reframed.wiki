# An interrupted camera press could block the room map

Press the camera, switch to another window and release there. The house could keep waiting for that finger or mouse button. A new press on Nav could then do nothing. A cancelled press could also leave the bar or a room button lit.

The [house controls](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/house-travel.mjs) release the matching pointer on cancellation. Losing focus or hiding the page releases the bar and map buttons, stops panning, and returns an unfinished bar drag to its starting corner. A destination chosen on press still opens after [two updates](Babyz-Travel).

The [navigation tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/house-travel.test.mjs) cover an unrelated finger lifting, focus loss during a camera press or bar drag, a hidden tab during panning or travel, and a cancelled touch on Nav or the map.
