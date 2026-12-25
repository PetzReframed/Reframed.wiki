# A sob played without the nod

A baby could switch to a sob without tilting its head. The [cry plan](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/entry-playback.mjs) remembered that it had aimed, but sent no target to the [head controller](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/look.mjs).

The original calls `SetAimTarget` on controller 4, the head's pitch. The argument 20 is the target. During step 5, sounds 105 and 107 repeat the request. A different sound in the same step sets a target of zero once. The controller advances at its existing rate.

The [installed comparison](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_goal_manager.py) checks both calls. The [plan test](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/goal-manager.test.mjs) changes the voice during a sob, and the [live pose fixture](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/idle-goal.test.mjs) checks that the request reaches the look listener.
