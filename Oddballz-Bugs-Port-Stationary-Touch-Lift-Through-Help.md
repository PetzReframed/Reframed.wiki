# A stationary touch could lift a creature through Help

[Documentation](Home) | [Oddballz](Oddballz) | [Bugs](Oddballz#bugs)

A player could start a stationary touch on a creature and open modeless Help before the hold timer expired. If the article covered the finger, the timer could still lift the creature underneath. Original pickup at `10e0:5b93` needs a fresh right press. Reframed generates that press for a stationary hold or a second finger. The timer now checks the live control under the finger before generating its press, using the same hit test as the second-finger gesture.

The install-free regression starts a left touch on a posed creature, opens Help over the touch and checks that the existing left claim releases normally when the finger lifts. It then holds on exposed coat beside the article and checks that pickup still enters the original dangling state. [Touch binding](https://github.com/PetzReframed/Reframed/blob/main/web/oddballz/app.js) · [Regression](https://github.com/PetzReframed/Reframed/blob/main/tests/oddballz/oddballz-touch-hold-lift.test.mjs)
