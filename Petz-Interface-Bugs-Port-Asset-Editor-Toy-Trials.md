# Toys only showed a Case picture in the Test Pen

[AI Asset Editor](Petz-Interface-Asset-Editor)

The editor picked a still frame for a toy because the live trial required a saved pet. A toy can have different artwork in the Case and in the room. Its spikes, moving parts or other changes may appear only on the room model.

The [Test Pen](https://github.com/PetzReframed/Reframed/blob/main/web/petz/browser-asset-trial.js) can now place a toy at the center of the room without opening a pet. For a custom file the [item reader](https://github.com/PetzReframed/Reframed/blob/main/web/petz/browser-item-file.js) identifies the original behavior, checks the visual resources and converts older filmstrips. Only those resources apply to the temporary actor. The normal room keeps its own sprites. A readable Case picture alone does not qualify a toy for live play.

The [browser check](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/check_browser_asset_editor.py) checks for a visible toy actor in the temporary room, switches to the Case picture, restarts the trial and returns to the empty pen.
