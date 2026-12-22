# The baby rode in front of the slide rail

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

During a ride in the [Back Yard](Babyz-Rooms#the-dinosaur-slide), a baby's arm could stick out across the near rail. The room drew the dinosaur under every baby.

State 44 sets a relative draw order against the Dino at Back Yard offset `0xa50` on the way down (`0x56507a–0x5650c3`). [Playback](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/entry-playback.mjs) identifies the rider for those updates. The [draw order](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/draw-order.mjs) puts the rider immediately behind the dinosaur's transparent layer. Other babies and toys keep their order. A lift or a landing ends that adjustment.

[Generated rides](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/nursery-crib.test.mjs) cover the timing. A [two-baby scene](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/draw-order.test.mjs) checks the view the camera takes while the rider descends and after a lift.
