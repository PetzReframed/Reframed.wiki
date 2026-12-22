# Food stains outside the Kitchen

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

A [Spoon and Sponge](Babyz-Kitchen#food-stains) could travel in the toy chest, but food flung from that Spoon skipped the destination room's wall and floor checks. The Sponge also looked for the Kitchen's drawing layer before starting to scrub.

The [original collision routine](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_kitchen.py) asks the current Area for rows 10 and 11 (`0x626ea7`, `0x627138`). The [food controls](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/kitchen-fridge.mjs) use those [room rectangles](Babyz-Rooms#ledges-and-adjacency-regions) and keep separate marks and timers for each room. Opening a window hides the stains on its pane. The [Sponge](Babyz-Toys#the-sponge) can reach them again after the window closes.

The [food tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/kitchen-fridge.test.mjs) fill the Kitchen to its limit, fling food in the six other rooms, reload and wipe a mark in just one of them. They also check that the Attic wall, the Back Yard ground and an open Nursery pane stay clean. The [room toy tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/room-toys.test.mjs) check the held Sponge against visible and hidden marks.
