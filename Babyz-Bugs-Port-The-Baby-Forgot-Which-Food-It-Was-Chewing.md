# The baby forgot which food it was chewing

Lift a baby just after a spoonful, put it back in the high chair and offer a different food. If the baby spat out the first bite, no food came out. If it tried to take that bite back in its hand, there was no serving to pick up.

[Entry playback](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/entry-playback.mjs) kept the food kind with the old chair state. A baby eating a snack from its own hand kept only the flavor and chew count. The [Kitchen](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/kitchen-fridge.mjs) needs the food kind to choose the serving's drawing and color.

The original keeps a chewing sprite until the [swallow](Babyz-Feeding#spoon-and-hand-feeding) or an interruption. The baby now carries the food kind with the bite. A new offer leaves that bite alone. A spoonful still has [flavor 13](Babyz-Bugs-Original-A-Spoonful-Loses-The-Flavor-Of-Its-Food).

The [spoon tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/kitchen-spoon.test.mjs) interrupt a banana spoonful with peas and check both [ways the food can leave the mouth](Babyz-Feeding#when-food-leaves-the-mouth). The [tray test](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/kitchen-feeding.test.mjs) checks that the baby remembers a cookie through its first bite.
