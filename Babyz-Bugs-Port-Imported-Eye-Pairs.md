# Imported babies used the stock iris pairs

An edited baby with two different eye colors could show the wrong color
on each side. The house kept the colors of the individual balls but
ignored the saved list that pairs each eye with its iris.

The original writes `[Eyes]` at `0x4f0f62`. It skips the two irises in
the ordinary draw order and draws each one inside its own eye
(`0x48d401–0x48d442`, `0x48da55–0x48da96`). The first row names the
right and left eyes. The next row names the right and left irises.

The [save reader](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/save-layout.mjs) and
[live model](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/live-models.mjs) follow the
[prepared pose](https://github.com/PetzReframed/Reframed/blob/main/tools/babyz/pose_preview.py). The two saved
appearance records must agree and the four indices must name distinct
base balls of the selected form. The second eye takes the left eyelid
and lashes. A duplicate section, a malformed row or an invalid index
keeps both stock pairs. An independent eyelid color still applies.

[Generated saves](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/house-appearance.test.mjs)
exercise the live iris colors, the side of the lid and the new portrait.
[Restore](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/storage-page.mjs) also recognizes a
picture taken with the stock pairs. Its [regression check](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/babyz-storage.test.mjs)
accepts that earlier portrait and rejects a copy with one pixel changed.
