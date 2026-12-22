# Imported babies arrived without their saved outfit

Opening a saved baby in the stock house showed the default clothes. The room had the clothing models, but only pages built for a specific save included the catalog that matches a clothing record to a model. The browser could neither dress the baby from those records nor put wardrobe changes into a downloaded copy.

The [page builder](https://github.com/PetzReframed/Reframed/blob/main/tools/babyz/pose_preview.py) now includes the catalog in the stock house. The [wardrobe reader](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/care-fields.mjs) checks the garment kind, module and description before enabling changes. Downloads preserve unavailable garments and can carry [independent changes](Babyz-Clothing#taking-an-outfit-with-a-saved-baby).

The [house appearance test](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_house_appearance.py) builds a room with a hat and checks its catalog entry. The [container check](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/check_built_house.py) generates a baby wearing socks and checks the saved outfit on import, restore and download.
