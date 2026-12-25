# Restore skipped growing plants

A seed box and a flower come from the same module. [The room reader](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/room-restore.mjs) used to accept only class 0, the box. A plant saved in the original Back Yard is class 1 with toy type 52. Only a live plant has the save flag. A loose seed and a picked flower have it clear.

The reader matches each class to its own model. A plant uses the yard's tulip or the [Attic models](Babyz-Toys#the-seed-boxes-and-their-seeds) for roses and daisies. The flower [starts one stage from bloom](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/intercom.mjs) and remembers the remaining wait on the next visit.

[Generated host records](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/garden.test.mjs) exercise all three kinds, duplicate session numbers, repeated Restore and a reload during growth. [Installation checks](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_garden.py) cover the three modules and the shared load routine. The stock yard file has a box and no sprouted flower. The placement checks use generated flowers.
