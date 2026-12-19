# Pets moved outside the live Test Pen

[AI Asset Editor](Petz-Interface-Asset-Editor)

The first live preview left room for a window frame and menus inside the pen. A fixed client could also inherit the previous room’s widescreen offset, cutting off the pet. Ordinary Playpen movement allows pets to cross the visible edge.

The [Test Pen](https://github.com/PetzReframed/Reframed/blob/main/web/petz/browser-native-stage.js) uses the main game window beside the editor. It resets the display origin and applies the Playpen sizing rules to the remaining space. The [Playpen trial](https://github.com/PetzReframed/Reframed/blob/main/web/petz/browser-asset-trial.js) centers the pet and applies the stricter resize limits throughout the trial. The [scene helper](https://github.com/PetzReframed/Reframed/blob/main/web/petz/browser-asset-trial-scene.js) restores the usual movement limits when the trial ends.

The [browser check](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/check_browser_asset_editor.py) checks the room and sidebar at two window sizes, requests a live frame, and checks that the original room and Case return unchanged.
