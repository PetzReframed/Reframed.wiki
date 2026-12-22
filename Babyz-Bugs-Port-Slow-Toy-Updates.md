# Some toys moved more slowly than the baby

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

Drop a magnet from an open refrigerator door or give a baby a doll. The letter used to fall more slowly than other toys, and the doll changed speed when the baby let go. Turning a book page and brushing a plush also took longer.

The [room timer](Babyz-Autonomous-Play#update-timing) requests an update every 30 ms. The [toy controller](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/intercom.mjs) had used the conversion of 14 completed updates to a game second to schedule some callbacks. Motion, hand samples and filmstrips now use the same interval. A plush keeps its quiet count through a room change even when no brush is nearby. It stops requesting updates when neither a recording nor a brush needs them.

The [room toy checks](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/room-toys.test.mjs) cover the brush contact threshold, quiet periods and hidden rooms. The [stock toy comparisons](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_closet_toys.py) check the plush counters and instructions separately from the Playroom models. These checks cover scheduled intervals. Missed timer messages on a busy computer can still change the pace.
