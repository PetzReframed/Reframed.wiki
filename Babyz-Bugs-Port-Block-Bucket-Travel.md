# Block Bucket travel

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

The [Toy Chest](Babyz-Rooms#the-travelling-toy-chest) would leave the [Block Bucket](Babyz-Toys#the-block-bucket) and loose blocks in the Playroom even with a free slot.

## Cause and fix

The [house preparer](https://github.com/PetzReframed/Reframed/blob/main/tools/babyz/chest.py) skipped the bucket's storage picture. The [hand](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/intercom.mjs) used the presence of a storage picture to decide what could travel. A loose block can go into the chest even though its module supplies no separate picture. The chest now shows that block's own face.

Towers belong to individual rooms. The [block rules](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/blocks.mjs) register a block with its new room when it leaves the chest. Both the player and a baby can take a new block from a moved bucket. A gentle release over the bucket returns the block there.

## Checks

The [installation comparison](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_chest.py) reads the two chest flags, their getters and the original picture data. The [generated rooms](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/blocks.test.mjs) cover a baby's reach and a player's pickup in a Back Yard with no block models, returning a block before and after reload, moving an individual block to a new tower, cancelling a pickup and knocking the tower over from the destination room.
