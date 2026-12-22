# The petting hand was missing

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

A baby could giggle while the pointer stayed still and the stroke made no sound. In the house, press beside a baby and drag across it to see the hand turn and stroke the baby. Each stroke plays one of four sounds. Releasing the button gives the pointer back.

The [house builder](https://github.com/PetzReframed/Reframed/blob/main/tools/babyz/assets/build.py) kept only the four frames for helping a baby stand. It now carries the original [petting cursors](https://github.com/PetzReframed/Reframed/blob/main/tools/babyz/program.py) too. The [house page](https://github.com/PetzReframed/Reframed/blob/main/tools/babyz/house_browser.py) reads each hotspot and the sounds from the cursor list. [Tickling](Babyz-Autonomous-Play#tickling) waits for each stroke to finish before it can start another. Cleaning toys keep their own controls.

[Floor tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/tickling.test.mjs) check the four choices, a silent gesture, cancellation and toy use. [Couch tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/nursery-crib.test.mjs) check two consecutive strokes. The [installation comparison](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_tickling.py) reads the instructions, animation rows, cursor groups and recordings. It does not compare the timing of a running original game.
