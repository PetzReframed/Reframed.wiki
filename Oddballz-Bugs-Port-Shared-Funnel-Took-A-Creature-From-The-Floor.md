# A shared funnel could take a creature released on the floor

[Documentation](Home) | [Oddballz](Oddballz) | [Bugs](Oddballz#bugs)

When one egg was falling into the funnel, releasing another creature anywhere in the playpen could send that creature home. The original release handler at `10e0:5e5d` reads the open-funnel flag after two right-button-up updates. The original has one creature, while Reframed can keep the funnel open for another unit's return.

When several units are active, a floor release now checks the held creature's own published position against the same Shelf bounds that open the funnel. The stock regression hatches Walret, releases Honker's unopened egg into the funnel and puts Walret down across the room. It checks that Walret stays out and Honker's egg completes its return. [Release handler](https://github.com/PetzReframed/Reframed/blob/main/web/oddballz/states.js) · [Stock stage regression](https://github.com/PetzReframed/Reframed/blob/main/tests/oddballz/oddballz-units-shared-parts-stage.test.mjs)
