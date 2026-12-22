# Flowers could not travel in the Toy Chest

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

Dropping [Flowers](Babyz-Toys#the-flowers-and-the-butterflies) from the Attic closet into an open [Toy Chest](Babyz-Rooms#the-travelling-toy-chest) left the bowl in the room even with a free slot.

## Cause and fix

The [house preparer](https://github.com/PetzReframed/Reframed/blob/main/tools/babyz/chest.py) skipped the bowl when it built the storage pictures. The [hand](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/intercom.mjs) uses these pictures to identify toys that can travel. The original bowl inherits the chest flag from `Sprite_Bowl` and has its own `BOWL_F1_AWAY` filmstrip. The house now uses its first `AwayA` frame.

A [butterfly](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/butterflies.mjs) can keep a reference to a toy while the room is hidden. Returning to the room after unpacking the toy elsewhere could make the butterfly fly toward coordinates from a different room. It now checks that the toy still belongs to its room before aiming for it.

## Checks

The [generated Attic](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_room_toys.py) gives the bowl a storage picture distinct from its full-size frames. The [installation comparison](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_chest.py) checks the constructor, chest flag and picture dimensions. The [travel check](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/flowers.test.mjs) follows a closet copy to the Back Yard and reloads it there. The [butterfly check](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/butterflies.test.mjs) moves the target to another room between updates.
