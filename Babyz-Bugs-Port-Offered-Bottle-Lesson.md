# A baby could drink from a bottle but could not learn its name

Turn on the microphone, hold a Milk Bottle near a baby playing on the floor and say “milk” or “bottle”. The baby could repeat the word, but the [lesson](Babyz-Voice-Recognition#teaching-with-a-toy) never began. The house checked for ordinary toys, treats and the Spoon. The Milk Bottle has its own drawing and slipped past all three checks.

The [bottle's concept](Babyz-Feeding#the-bottle-and-the-cry) is 108 for both words. The original checks the object in the hand every seventh update and compares its centre with the baby's rectangle extended by 50 pixels on each side (`0x556516–0x556642`). [A matching offer takes precedence](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_goal_manager.py) over the room search (`0x59a46a–0x59a4bc`).

[Entry playback](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/entry-playback.mjs) remembers that offer for the lesson. Keep the same bottle in hand, away from the mouth. [Drinking](Babyz-Feeding#the-milk-bottle-on-the-floor) can still take priority. The [generated cases](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/idle-goal.test.mjs) cover learning after **Yes**, [showing a bottle from farther away](Babyz-Bugs-Port-Teaching-With-Food-In-Hand) and withdrawing the offer.
