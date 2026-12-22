# Pictures and clocks fell off clear walls

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz-Rooms#bugs)

A frame or Cuckoo Clock carried in the Toy Chest fell to the floor in the Playroom, Back Yard and Clothes Closet. Even the Family Room and Nursery could lose their hanging spots if no clock or frame started there.

## Cause and fix

The [room preparer](https://github.com/PetzReframed/Reframed/blob/main/tools/babyz/room_browser.py) supplied [hanging regions](Babyz-Rooms#ledges-and-adjacency-regions) only for a Family Room that already had a clock. The [Nursery preparer](https://github.com/PetzReframed/Reframed/blob/main/tools/babyz/nursery_browser.py) required a movable picture frame. The house now supplies every room's original row 3 in both layouts. The Attic and Kitchen still have no hanging spots.

[The hand](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/intercom.mjs) reads the destination's rectangles and obstructions when a toy moves rooms. The same check keeps the area clear of babies and other toys. A picture frame also needs seven pixels clear underneath.

## Checks

The [installation comparison](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_cuckoo_clock.py) reads the rectangle coordinates and row offsets in the original room modules. The [generated house](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_house_travel.py) checks all seven rooms in both layouts. The [picture frame test](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/picture-frames.test.mjs) covers a Blue Picture Frame taken from a saved chest slot. Its 122 × 90 grab frame just fits a 97-pixel-high spot in the Back Yard. Moving it one pixel lower or blocking the last row prevents it hanging. A mounted frame keeps its position on reload. The [clock test](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/cuckoo-clock.test.mjs) covers hanging in another room and reloading with working sounds. These are component checks, without a live comparison to the running original.
