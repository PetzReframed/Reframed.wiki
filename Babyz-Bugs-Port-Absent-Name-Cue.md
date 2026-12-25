# The microphone could still recognize an absent baby's name

Leave the only baby in the Nursery crib and visit another room. The microphone could still report hearing that name there. With playmates, the listening list already left out anyone who stayed behind.

[Voice Rec](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/voice.mjs) now checks the empty room marker that [travel](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/house-travel.mjs) sets when the baby stays in the Nursery. The name returns with the baby. A late name result from the previous room is ignored. The on-screen **Call** buttons use the same list.

The [voice checks](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/babyz-voice.test.mjs) cover the missing button and vocabulary entry, the return trip, a rename and calling a playmate while the first baby stays behind.
