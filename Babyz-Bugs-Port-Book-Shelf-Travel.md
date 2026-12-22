# A picture book in another room kept its shelf slot empty

Unpacking the Alphabet Book in the Kitchen used to leave a gap on the Nursery shelf. The [closet controls](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/closet.mjs) counted every copy in the house.

All five [picture books](Babyz-Toys#the-picture-books) carry the unique flag. The shelf calls `SpriteCloset::toy_can_be_instantiated` for both drawing and pickup. Its [search of the current area](Babyz-Songs#the-records-and-the-cabinet) includes the travelling chest. A book left on the Kitchen floor or in a cabinet is outside that search.

The [shelf tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/closets.test.mjs) exercise both decisions on returning to the Nursery. The [hand checks](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/picture-books.test.mjs) unpack a book in the Kitchen, take a second copy in the Nursery and reopen the house with both spreads intact.
