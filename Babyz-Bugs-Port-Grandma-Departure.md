# Babies disappeared on the way to Grandma's House

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

Sending a baby to Grandma's House reloaded the room immediately, even when the
baby was in front of the player. The original game calls
`FlyOffToGrandmasHouse` at `0x598b42` for a baby in the current room.

The [house](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/storage-page.mjs) saves the visit and closes
the Babyz menu when the selected baby or [playmate](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/house-playmates.mjs)
starts the ride. The [hands](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/entry-playback.mjs) lift
the baby by universal ball 17 toward a point 1,000 pixels left of the room
and 200 above the centre of the drawing. At the end of the pickup the baby
requests the word for Grandma once and repeats the still hold. The room reloads
when the drawing clears the left edge or the flight runs out of updates.
An interrupted ride finishes the switch once. A baby away from the room,
a pose without pickup frames or reduced motion skips the ride.

The [instruction comparison](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_goal_manager.py)
checks state 21, its destination, deadline, actions and speech. The
[playback tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/idle-goal.test.mjs) check the moving
anchor, speech and interruption. The [storage tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/babyz-storage.test.mjs)
check when the visit becomes durable. The [hosted house check](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/check_playmates.py)
looks for both hands and follows the anchor before checking the new roster.
