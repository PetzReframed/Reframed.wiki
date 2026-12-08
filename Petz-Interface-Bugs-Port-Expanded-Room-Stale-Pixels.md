# Expanding a room exposed the previous room

Switching rooms in a small window and then enlarging it could show the previous
room around the sides and bottom of the current room.

The [frame publisher](https://github.com/PetzReframed/Reframed/blob/main/web/petz/native-world-frame-publication.js)
copies a full redraw only within the logical client. Pixels outside that client
remain in the display surface. Updating the client bounds alone did not dirty
those pixels, so a later expansion revealed old artwork until something else
requested a redraw.

The [room stage](https://github.com/PetzReframed/Reframed/blob/main/web/petz/browser-native-stage.js) now requests a
full redraw when applying bounds that expose more of the room. It keeps the
existing surfaces and actor coordinates. Repeated notifications with identical
bounds in the same room do not request additional redraws.

The [publication regression](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/native-world-frame-publication.test.mjs)
switches backgrounds while cropped and checks every displayed pixel after
expansion, in Classic and widescreen layouts without dirty actors. The
[hosted room check](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/check_browser_live_room_set.py)
travels to the Kitchen while cropped and compares exposed edge pixels after
expansion against a forced redraw, in worker and main-thread gameplay.
