# Babies stayed rigid while drinking

A baby could drink milk or take medicine but kept the same upper-body pose
when the player moved the hand to one side. Both the floor and the high chair
played the feeding frames without the original torso controls.

The [live drawing](Babyz-Live-Drawing#turning-toward-the-hand) now uses the
grip of the held bottle or dropper as the target during state 46. The baby
turns at the belly and comes back to rest when the hand lets go. The mouth
and the bottle follow the turned pose.

The [original instruction checks](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_sickness.py)
cover the tracking calls, speeds and arm areas. The [floor](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/idle-goal.test.mjs)
and [chair](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/kitchen-feeding.test.mjs) checks move each
grip up to the release threshold. [Motion](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/look.test.mjs)
and [drawing](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/live-models.test.mjs) checks cover the
return to rest, a frame shown repeatedly, and the order of the turns.
