# Tickles went unnoticed from the crib or couch

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

A baby on the floor could make a playmate look at the hand and call. In the crib or on the couch, the same playmate could not even learn who was being tickled.

[Tickling](Babyz-Autonomous-Play#tickling) looks for babies in the room (`0x5cd757–0x5cd79d`). The [house](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/entry-playback.mjs) used the more restrictive check for a walk across the floor. An awake baby in the crib or on the couch can now form a first impression on a glance or tickle. A familiar baby can answer the tickle at priority 100 (`0x531f12`) with a head tilt and a sound. The [visitor on the floor](Babyz-Bugs-Port-Visiting-A-Crib) can approach while the seated baby stays put.

[Playmate checks](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/idle-goal.test.mjs) place generated babies on both ledges. The [instruction comparison](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_tickling.py) checks the room search and the priority choice.
