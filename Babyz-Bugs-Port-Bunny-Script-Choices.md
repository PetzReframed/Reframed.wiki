# Bunny motions changed the yard's next random choice

[Babyz](Babyz) | [The bunny](Babyz-Toys#the-bunny)

When the Back Yard bunny watched a baby, choosing between its two watching motions
used random numbers intended for the room. This could change the timing of the
next bird call or which way the bunny ran.

Each [visit](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/bunny.mjs) now starts with the same kind of
[150-value script table](Babyz-Autonomous-Play#the-script-queue) as a baby.
The yard still chooses the entry side, target and repeat counts. The table picks
the script for each action, including the three variants of action 43 and the two
motions of action 5. Even a single choice advances the table.

The original chooses each motion before queuing its transitions. Each transition
asks for a fresh choice through slot +0xc4, so it advances the table before the
next repeat. The [visitor tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/bunny.test.mjs) follow
two visits through the same transition with different choices. The
[installed comparison](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_bunny.py) checks the
watching calls, the transition request and the scripts converted from the game.
These checks do not establish an identical sequence of events in a running game.
