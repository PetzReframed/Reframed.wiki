# Bringing a baby home played the ordinary room entrance

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

Choosing **Bring Home** used the normal entry script. A visitor could call for the player, but only once that script had finished.

[Entry playback](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/entry-playback.mjs) now follows the pickup with the held pose and glides the baby into the room over 30 updates. Action 20 starts the landing. The greeting and the chance to ask for a pickup start there. Reduced motion goes straight to the floor. A pickup or departure cancels the remaining animation.

The [original state](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_goal_manager.py) measures the horizon at x 250, starts body point 17 at 250 pixels left of the room and 50 above that horizon, and ends it 300 pixels inside and 50 below. The stock house brings one visitor back for solo play. The [two hands](Babyz-Bugs-Port-Pickup-Hands) follow the returning baby. At the start, the baby shows the same temporary happiness about the player as an awake baby picked up by hand (`0x567951–0x567a42`). The expression can already be gone by the time the baby lands.

If a high chair or another baby covers the floor point at x 250, the path starts from the lower of the horizon and the line 200 pixels above the bottom (`0x567480–0x56781a`). The stock Kitchen horizon there is y 408. Even with the second chair out, its top at y 413 leaves this point clear. The blocked cases use a room model with the chair or a second baby moved over the point.

[Generated arrivals](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/idle-goal.test.mjs) check the timing, body point, obstructions, emotion, one greeting and interruptions. The [house check](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/check_built_house.py) watches the carry and landing after a visit through File Manager.
