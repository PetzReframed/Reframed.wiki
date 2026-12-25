# A moving compact Incubator could miss a click on its visible egg

[Documentation](Home) | [Oddballz](Oddballz) | [Bugs](Oddballz#bugs)

The original Shelf publishes egg slot rectangles as it draws them at `1150:4b86`. Pickup at `1150:2a7b` searches those rectangles. The compact playpen instead calculated slot coordinates from the latest Shelf position when the player pressed the mouse button. After a throw, the Shelf could coast more than an egg’s width between the last paint and the next input update.

The compact Shelf now keeps its drawn slot and crate rectangles for egg pickup, return and refusal feedback. Before the first draw, input uses the initial layout. The authored pointer replay throws the Shelf, draws it, advances physics beyond the displayed egg and presses the displayed slot. [Egg input](https://github.com/PetzReframed/Reframed/blob/main/web/oddballz/egg.js) · [Authored replay](https://github.com/PetzReframed/Reframed/blob/main/tests/oddballz/oddballz-authored-hatching.test.mjs)

The bounded replay passed. The hand took Alder from the displayed slot after the moving tray’s calculated cell had cleared that slot completely.
