# Travelling feeding items were lost during room import

A bottle, Spoon or food jar taken to another room could disappear when
bringing that room into the house. The [room reader](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/room-restore.mjs)
looked for food in the Kitchen alone. The Nursery had one separate bottle.

[Restore](Babyz-Storage#bring-toys-from-an-original-room) now combines
the feeding items from all selected rooms and cabinets into a single
[Kitchen inventory](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/kitchen-fridge.mjs). Only an
item with a travelling picture can enter another room. The first Nursery
bottle still uses its own placement. Restoring just the Nursery leaves
utensils in the Kitchen where they were.

[Generated rooms](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/kitchen-spoon.test.mjs) check
the two file orders, repeated jars, two Nursery bottles, the positions
after reopening the house and the refusal to overwrite a later visit.
