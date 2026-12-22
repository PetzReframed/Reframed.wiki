# A raised toy escaped a baby's curiosity

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

[Entry playback](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/entry-playback.mjs) tested the floor boundary before offering the baby a chance to learn a toy's class. Raising a toy could cancel that first look even when the player was still holding it close.

[Investigation](Babyz-Autonomous-Play#investigating-an-unfamiliar-toy) now checks the room bounds separately. The original plan's first draw comes before its walk. The baby can move toward the floor below the toy and start watching when it turns within reach. A toy raised more than twice the watch plan's ordinary reach above the floor can still be recognized on sight. The baby gives up on the approach if it cannot reach that high.

The [activity checks](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/idle-goal.test.mjs) raise a toy before and during the approach. They also keep a toy at two heights across the room. One lets the baby turn and watch. The other keeps drawing the baby back until the house ends the attempt. The [goal checks](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/goal-manager.test.mjs) keep a high toy close enough to watch.
