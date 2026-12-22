# Saved picture books disappeared outside the Nursery

Preparing a house from [room records](Babyz-Rooms#saved-room-records) could lose a book left open in another room. The Nursery recognized all five titles. The other room readers skipped them, so the shelf offered a fresh copy on page 1.

The original makes each book caseable (`0x6a4335`). Its host saves and loads the spread through the book's handlers at `0x6a44b5` and `0x6a4439`, using offset `0x2c0` in the same 736-byte record as the placement. The [original comparison](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_picture_books.py) checks these handlers for all five titles.

The [Kitchen](https://github.com/PetzReframed/Reframed/blob/main/tools/babyz/kitchen_browser.py) and [other rooms](https://github.com/PetzReframed/Reframed/blob/main/tools/babyz/room_browser.py) now use the [Nursery's book reader and sounds](https://github.com/PetzReframed/Reframed/blob/main/tools/babyz/nursery_browser.py). The book belongs to the room where it was saved. A turn there plays that title's own recording. Only the Nursery supplies new books.

The [generated examples](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_picture_books.py) put the Color Book on spread 4 in the Playroom and Kitchen and check its placement, room identity and sound bindings. The [shelf checks](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/closets.test.mjs) cover a copy in the Toy Chest and in another room. The prepared house checks all its rooms at once. How the original counts books in unloaded rooms remains unverified.
