# The Vase offered Petz 5 rooms while playing in Petz 4 rooms

[Send the Vase to Another Room](Petz-Interface-Rehoming-And-Sharing#sending-a-vase-of-flowers-to-another-room)
read the full scene list. A room could still be loaded even when the selected
room set left it out of **Go To**. Sending flowers there left the Vase in a
room the player could not visit without changing room sets.

The [Vase destination list](https://github.com/PetzReframed/Reframed/blob/main/web/petz/native-vase-send.js)
now applies the same [room filter](https://github.com/PetzReframed/Reframed/blob/main/web/petz/native-restored-area-tables.js)
as **Go To** before translating built-in room names. It checks the list again
when the player presses **Send**. A destination that has become unavailable
leaves the Vase where it is.

The [room-switch test](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/native-vase-send.test.mjs)
checks both directions, a saved playscene and an outdated selection.
