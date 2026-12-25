# Changing playmates could change a baby's favorite food

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

Adding a playmate or changing which baby you controlled could make a baby already in the room ask for something on arrival again. If at least a day had passed since the baby chose a favorite toy, it could also pick or forget a favorite food. This mattered at the next [meal](Babyz-Feeding#hunger-and-fatness-over-time) and could change the favorite in a [download](Babyz-Storage#download-the-current-baby).

In the original house, `CheckForAdoptedBabyz` counts the babies in the room and adds those sleeping or playing in the crib when outside the Nursery (`0x60efbc–0x60f012`). Its loop starts at that count and calls `InitBabySprite` for the remaining arrivals (`0x60f44b–0x60f6be`). That routine owns the 20 percent chance of an [initial request](Babyz-Autonomous-Play#what-the-baby-wants) and the 30 percent chance to reconsider a favorite food after a day (`0x585450–0x58547f`, `0x585c86–0x585cfb`).

[House storage](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/storage-page.mjs) identifies babies [continuing a visit](Babyz-Bugs-Port-Extra-Visit-On-Switch). [Entry playback](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/entry-playback.mjs) skips both draws for them. A new visit, including a return from Grandma's, still gives the baby both chances when eligible. The house keeps favorites across page changes. A request in progress stays on the old page.

[Generated house tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/babyz-storage.test.mjs) follow a resident and a guest through a switch and a fresh visit. The [play tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/idle-goal.test.mjs) check that a continuing baby keeps its favorites and can make another request during play. The [original comparison](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_event_search.py) covers the arrival loop and both draws.
