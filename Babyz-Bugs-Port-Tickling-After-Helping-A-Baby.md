# Tickling after helping a baby

A baby that grabbed a toy, took a bite from the hand or got [help standing](Babyz-Autonomous-Play#standing-practice) stopped reacting to [tickling](Babyz-Autonomous-Play#tickling) for the rest of the session. Even a baby that fumbled its first toy could lose the ability to giggle at a stroke.

The reach's grab (`0x55ec98`), `PossiblyChompDownOnFood` (`0x5a04c7`) and `HandleBeingHelpedToStand` (`0x59df37`) set byte `+0x51e5`. `HandleTickling` reads it at `0x55b723`. A search for that displacement found only the initial clear at `0x583df3` and missed a second way to address the same byte.

`BabySprite::RunUpdate` receives the `AlpoSprite` at `+0x3b50`. It subtracts that offset to call `HandleTickling` (`0x588116–0x58812e`). Earlier in the same update it tests and clears byte `+0x1695` from the incoming pointer, which is `+0x51e5` from the baby (`0x58775e–0x58778d`). The clear requires the primary button to be up. `DoWM_LBUTTONDOWN` and `DoWM_LBUTTONUP` change byte `+0x20` of `PetzApp` (`0x50daea`, `0x50db93`). `PrepareDrawFrame` copies that sample to `g_ShlGlobals +0x5f6` (`0x50af40`).

[Entry playback](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/entry-playback.mjs) tracks the primary press independently of what the player is holding. Giving the baby a toy or a treat can empty the hand while the button is still down. The first update with the button up clears the lock. Releasing and pressing again between two updates keeps it set.

The [tickling tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/tickling.test.mjs) put a Rag on the baby's head after a fumble and check a release with the other mouse button still down. The [floor tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/idle-goal.test.mjs) cover the lock while chewing and during standing practice, including cancellation and loss of pointer capture. The [installed comparison](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_tickling.py) checks the stores, button sample and both ways of addressing the byte in the executable. The gesture in the running original remains unverified.
