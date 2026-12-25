# A toy chest could hang in midair

Lift the closed Frog, Hippo or red Chest above the floor. Releasing it used to leave it floating at the release point. A baby looking at it during the drag could also stop updating. The baby tried to read a translation from the outer layer when only the design inside it moved.

[The chest controls](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/chest.mjs) sample the hand once per 30 ms update. A short press on the lid still opens it. After a drag, [the room](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/intercom.mjs) moves the chest with the same floor rules as other toys and the [chest's own speed limit, friction and floor offset](Babyz-Rooms#the-travelling-toy-chest). Its toys keep their slots. [Drawing order](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/draw-order.mjs) uses the height above the floor during a fall. A moving chest cannot support a falling toy. [The baby's glance](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/entry-playback.mjs) uses the outer layer's room coordinates.

The page used to start a drag anywhere on the closed design. Mouse and pen now use the original grip at the top centre of the current frame, including while catching the Frog mid-drop. Pressing the lower body leaves both the chest and any cabinet behind it alone.

The grip and lid overlap. To keep a tap available there, the browser starts a drag after three room pixels of movement. For touch, the grip expands to at least 24 by 24 CSS pixels where the lid allows it, and movement under five CSS pixels still counts as a tap. These are browser choices. Switching room or design during a fall starts the remaining drop without the old velocity. The exact path across that switch in the original game is unverified.

## Checks

[The chest tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/chest.test.mjs) drop a loaded Frog past a shelf, throw all three designs, catch a falling chest, cancel the grab, change rooms and reload the landing place. They also cover the grip edges, lid taps and touch at room widths of 1024, 512 and 375 CSS pixels. [The drawing tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/draw-order.test.mjs) check its depth during a fall. [The baby tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/idle-goal.test.mjs) hold it through the fifth update when a baby looks at the hand.

[The installation comparison](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_chest.py) checks the click, update and physics slots in all three chest modules and the instructions that set the grip, cursor, floor rules and speed limit in the executable.
