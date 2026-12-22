# The Milk Bottle could not travel

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz-Feeding#bugs)

Dropping a Milk Bottle into a Toy Chest with space left it on the floor. This limited bottle feeding to rooms that already had bottles.

## Cause and fix

The [chest](https://github.com/PetzReframed/Reframed/blob/main/tools/babyz/chest.py) had no storage picture for the Milk Bottle. The [bottle controls](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/milk-bottle.mjs) handled feeding, shelves and the tray separately from other toys and never asked the chest to take a bottle.

The chest now accepts the bottle's drawn centre on a gentle drop. Taking it out moves the same layer to the new room. The [placement rules](Babyz-Feeding#taking-milk-to-another-room) keep a travelling bottle in one inventory. If two records claim the same chest slot, one bottle returns to the floor. The Kitchen finishes loading its other items before it saves the correction.

## Checks

The [installation comparison](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_chest.py) checks the original constructor, chest flag and storage picture. The [generated rooms](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/kitchen-spoon.test.mjs) cover cancellation, mouth alignment with the Kitchen hidden, cleanup, heat, full and conflicting slots, and a Nursery bottle joining the Kitchen shelf or tray. The [backup check](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/babyz-backup.test.mjs) restores both rooms' records. These are component checks. They do not compare live feeding with a running original.
