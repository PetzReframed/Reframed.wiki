# Records and the player skipped pillows

Dropping a disc or the Record Player onto a [White or Blue Pillow](Babyz-Toys#the-white-and-blue-pillow) left the pillow still and silent. A cabinet underneath could take the disc.

Both music sprites call `AlpoSprite::RunClicks` (`0x63bed8`, `0x639d92`). On a gentle release `Sprite_Pill::GetDropTest` (`0x6a5974`) checks the lower half of the toy against the pillow below its top quarter. An overlap presses the pillow and stops the search for another container. The released toy still falls.

The [record controls](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/records.mjs) now ask the [pillow handler](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/intercom.mjs) after checking the turntable and chest. The house uses the front pillow before a cabinet, following the same priority as ordinary toys. The original visits sprites in reverse drawing order, so a different order can change which one answers.

The [record cases](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/records.test.mjs) cover two overlapping pillows, a loaded player, the order of sounds and releases that miss. The installed [media](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_media.py) and [pillow](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_pillows.py) checks compare the original hand calls and overlap test.
