# Bubbles left in another room stopped new bubbles

After the player left a room full of bubbles, another Bubble Machine could pump without blowing a single bubble. The bath and the bubble suit could run out of bubbles too. All three draw on the same limit of 40, and bubbles in a hidden room stopped aging while still counting toward that limit.

[Room travel](Babyz-Travel#leaving-a-room) now keeps up to four bubbles behind. The [bubble update](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/bubbles.mjs) removes the others without playing a pop. Their places become available even if the player leaves a baby in the Nursery crib. The four remaining bubbles resume when the player returns.

The [browser module tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/bubbles.test.mjs) check which separated bubbles remain, the pause and return, and the 36 places available after leaving a full room. The [installed comparison](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_bubble_machine.py) checks the room's filter, deletion request and the game's shared counter.
