# Animation choices changed the next decision

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

An action with several animations drew from the same source as the next behavior
decision. Repeating a gesture could change which goal a baby chose next.

[Playback](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/entry-playback.mjs) fills a separate 150-word table when
the baby loads. A fresh choice advances it once, even for a single option. Replaying a
stored script keeps that script. The table travels with the baby to another room.
A new load fills a new table. See [the script queue](Babyz-Autonomous-Play#the-script-queue).

The [entry tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/nursery-entry-playback.test.mjs) check the starting
position, wrap, recall and independent sequences. The
[goal tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/idle-goal.test.mjs) keep the same decision words
through all four sitting scripts. The
[installed comparison](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_goal_manager.py) checks
the original fill, starting index and advance instructions. The random values and
unimplemented actions can still differ between games.
