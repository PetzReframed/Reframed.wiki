# Changing playmates woke a baby on the floor

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

A baby asleep on the floor or on a pillow could start the entrance walk when [Play Together](Babyz-Storage#play-together) added another baby. The original checks which babies are already playing (`CheckForAdoptedBabyz`, `0x60e6ad` and `0x60f476`). The browser rebuilt the room and kept the baby's care clock but lost the nap.

The [household](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/storage-page.mjs) now keeps each settled sleeper's room, location, turn and sleep action in the continuing visit. [Playback](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/entry-playback.mjs) restarts the action on the baby's back or tummy. It skips the entrance and the first yawn without awarding energy for an unfinished sleep cycle. The baby can wake up or be picked up as usual. Unlike [a baby in the crib](Babyz-Bugs-Port-Keeping-The-Crib-On-Group-Changes), a baby on the floor follows the group to another room.

The [group tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/babyz-storage.test.mjs) follow the sleeping baby through a change of playmates. The [nap tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/nursery-crib.test.mjs) check both sleep positions, energy and rejection of a different room or invalid pose.
