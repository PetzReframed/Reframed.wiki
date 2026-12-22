# A downloaded baby could forget a playmate

[Documentation](Home) · [Babyz](Babyz)

Two babies could recognize each other after a room change or a ZIP restore, then act like strangers after their individual `.baby` files moved to a new house. The house kept meetings by browser identifier. The downloaded files still had the original lists, which could be empty.

[Native downloads and exports](Babyz-Storage#play-together) now match each known playmate to its unique file identifier. The [writer](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/care-fields.mjs) updates the last interaction, adds new meetings and records hits. When two imports share an identifier or a partner has no export identity, **Back Up** keeps the browser records.

[Generated cases](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/babyz-storage.test.mjs) take the pair to another house and check that an unchanged inactive file keeps every byte. They also check that restoring a changed list leaves the other baby's memories alone and that an older, unchanged list preserves newer meetings.

The [stock transfer comparison](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/check_original_transfer.py) runs the original loader and writer on all sixteen forms with both lists empty and again with a greeting and a hit. It checks the saved bytes, including the garment names after the two lists. It does not run the Windows game.
