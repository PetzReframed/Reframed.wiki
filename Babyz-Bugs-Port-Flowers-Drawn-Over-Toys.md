# Flowers drawn over toys

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

A rooted tulip, daisy or rose could cover a toy that should have been in front of it in the Back Yard.

## Cause and fix

The [drawing order](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/draw-order.mjs) gave the same depth to a seed, a live plant and a picked flower. In `Sprite_Seed::RunAlways` (VA `0x6a8e87–0x6a8ecb`), an unheld plant has offset −10,000 while it is alive and zero otherwise. The page applies this offset to the growth, planted and bloom frames. The [ordinary overlap rule](Babyz-Rooms#the-draw-order-on-the-pages) still applies when a seed sprouts under another drawing.

## Checks

The [garden comparison](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_garden.py) reads the original plant update and the [pillow comparison](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_pillows.py) covers the sort. The [drawing tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/draw-order.test.mjs) cover room entry, sprouting, separation, pickup and release.
