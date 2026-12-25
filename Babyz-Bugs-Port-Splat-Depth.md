# A food splat could hide behind a baby

A serving that hit a baby could keep the same place in the drawing order as a toy on the floor. The baby could cover the spreading food.

[Kitchen food](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/kitchen-fridge.mjs) now tells the [drawing order](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/draw-order.mjs) when a serving starts spreading. On a direct hit the original sets depth 20,000 and asks for an immediate sort at VAs `0x626b60` and `0x626b70`. On the floor the sound comes first. Each countdown update sets both fields again at `0x6265f6` and `0x626603`, even when the drawings overlap.

The [Kitchen tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/kitchen-fridge.test.mjs) distinguish a direct hit from a floor drop. The [drawing tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/draw-order.test.mjs) move the serving across a baby and the hand. The [original comparison](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_feeding.py) checks both writes.
