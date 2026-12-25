# The Red Toy Car needed a keyboard

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

On a phone, take the [Red Toy Car](Babyz-Toys#the-red-toy-car) out of the Toy Closet and put it on the floor. The car could drive itself, but the player needed physical arrow keys to steer it.

## Fix

The [house](https://github.com/PetzReframed/Reframed/blob/main/tools/babyz/house_browser.py) makes room for four arrows below the picture on touch screens, before the Nursery's picture chooser. A short landscape screen can shrink the picture independently of the buttons. Waiting for the first drop keeps the room from resizing under the hand. Putting the last car away hides the arrows.

Holding an arrow gives the [driver](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/toy-car.mjs) the same input as holding its key. The button captures the pointer so lifting a finger outside the button still releases it. Picking up the car or resizing the view ends a press. Changing rooms, leaving the page or losing focus clears the input. The car keeps its usual turn, braking and wait before it starts choosing moves again.

## Checks

The [house page check](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_house_travel.py) looks for one set of labelled arrows, initially hidden. The [car checks](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/toy-car.test.mjs) compare frames and positions for touch and keyboard steering, exercise interrupted touches and put the car away in the travelling chest before taking it out in another room.
