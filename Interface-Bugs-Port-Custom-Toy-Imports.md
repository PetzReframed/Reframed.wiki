# Custom Petz 4 toys failed to load

[Documentation](Home) | [Interface](Interface) | [Bugs](Interface#bugs)

[File Manager](Interface-Local-Files) could reject a valid toy before it appeared
in the Case. Three checks assumed every download looked like a single stock
item with its original animation timing.

- The file can store IDs from 32768 to 65534. The catalog reads the same bits
  as a signed 16-bit value. File Manager keeps the unsigned number for display
  and collision checks. The [Case](https://github.com/PetzReframed/Reframed/blob/main/web/petz/browser-cheat-inventory.js)
  uses the signed value for availability and locks. Zero and 65535 stay reserved.
- [Filmstrip conversion](https://github.com/PetzReframed/Reframed/blob/main/web/petz/browser-item-sprites.js) now accepts
  shorter and longer animations and transparent timing frames. It checks the
  sequence names and order, pixel ranges and size limits. Five indexed Case
  frames can replace a six-frame true-color preview. Direct SPR edits still
  have to preserve the original frame directory.
- The Coal Bag, single-treat boxes, Olive Treat Dish and supported spray
  bottles each have a second descriptor for the object they produce.
  A custom Petz 4 or Petz 5 copy can rename both sets
  of pictures. The [catalog](https://github.com/PetzReframed/Reframed/blob/main/web/petz/native-breed-load-info.js)
  looks up the child by its parent's file path and selector 1. The child keeps
  the built-in type ID and stays off the shelf.

The [reader](https://github.com/PetzReframed/Reframed/blob/main/web/petz/browser-item-file.js) recognizes additional
program fingerprints only with matching toy descriptors and filmstrips.
A Windows program in a download never runs. Recognized rays use the
[imported ray effects](Petz-World-Toys-In-The-Port#rays-imported-through-file-manager).
Other edits use their stock template. A Babyz edition in the same archive
as a Petz toy cannot claim the Petz entry.

[Filmstrip tests](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/browser-item-file.test.mjs) cover
frame timing and invalid data. [Catalog tests](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/native-custom-items.test.mjs)
load each dispenser alongside two custom copies and check the child graphics.
[Case tests](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/browser-cheat-inventory.test.mjs) check
that locks survive a reload.
