# Saved rooms lost their food stains

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

The original host stores a splash as a type 29 record with no toy module. Loading the room by toy name alone skipped it. The [room reader](https://github.com/PetzReframed/Reframed/blob/main/tools/babyz/nursery_browser.py) reads these records separately, using the centre of the saved rectangle, colour, wall or floor and settled variant. The Kitchen supplies the [pictures](Babyz-Kitchen#food-stains) for all seven rooms.

[Stain playback](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/kitchen-fridge.mjs) gives a newer browser record precedence. An empty list means the room has been cleaned. The original drawing flag can describe a door that was open when the game closed, so visibility follows the current doors and windows.

The [house test](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_house_travel.py) builds records for three rooms. The [interaction test](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/kitchen-fridge.test.mjs) wipes the marks one at a time and reloads. The [installed comparison](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_kitchen.py) checks the save and load instructions and the stain frames.
