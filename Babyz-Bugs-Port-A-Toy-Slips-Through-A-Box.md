# A toy slips through a box

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

Put a seed box in front of a Cracker Box with their openings overlapping. A cracker released gently over both would disappear into the Cracker Box. A toy over an open Cookie Jar could also go straight back into the closet behind it.

## Cause and fix

The [hand](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/intercom.mjs) used to ask only boxes that could take the toy. The original [drop test](Babyz-Toys#the-treat-boxes-on-the-pages) can also stop the search and leave the toy in play. The hand now asks the boxes in the current room and uses the frontmost answer. The opening must contain the center of the released toy. The Cookie Jar needs its lid open.

[Blocks](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/blocks.mjs) use rectangle overlap. A loose block or the host of a tower can stop a toy in front of a box. A Block Bucket only takes blocks. When a block could join a tower, the tower must be in front of the box or bucket to take it.

## Checks

The [box](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_closet_toys.py), [block](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_blocks.py) and [bucket](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_block_bucket.py) comparisons read the original drop tests. The generated [Kitchen](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/room-toys.test.mjs), [Back Yard](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/garden.test.mjs) and [Playroom](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/blocks.test.mjs) cover the lid, a closet behind a box, travel, swapped draw order, the opening's edges, the speed cutoff and drops over towers.
