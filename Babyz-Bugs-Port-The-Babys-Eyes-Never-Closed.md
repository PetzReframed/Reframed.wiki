# The baby's eyes never closed

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

The pages drew the baby's eyes without lids. This page gives the failure, its cause, the fix and the check that verifies it.

In every room the baby looked out of two round open eyes. It never blinked. It slept in its crib, on the floor and in the hand with its eyes open, and a yawn, a cry, a bite and a tickle left them as they were.

**Cause.** Both drawings ended an eye with its iris. In the original `XBallz::DrawEyeball` (VA `0x48e3ba`) goes on with a lower lid, an upper lid and a lid at the side of an eye that turns away, by a closure and a slant that the sprite keeps for each eye. The baby's states set these through the eye routines of `ScriptSprite`, and `CharacterSprite::HandleBlinkingHiccupingBurping` (VA `0x5d87ae`) shuts the lids for a blink. The lids move while a frame stays, so no prepared frame can hold them, and the playback made the draws for the eyes without showing anything. [The eyelids](Babyz-Live-Drawing#the-eyelids) gives the rules with their addresses.

**Fix.** The pages draw the lids over the frame they show and move them in every update.

- [`eyes.mjs`](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/eyes.mjs) holds the expressions, the blink and the lids and the iris of an eye. The rules that Babyz shares with Petz 5 moved from the Petz 5 modules to [`eyelids.js`](https://github.com/PetzReframed/Reframed/blob/main/web/shared/eyelids.js) and [`fudger-aim.js`](https://github.com/PetzReframed/Reframed/blob/main/web/shared/fudger-aim.js), and both games use them there.
- [`live-models.mjs`](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/live-models.mjs) steps the lids of the baby that the player sees and draws them in the group of each iris, on live and on prepared frames. The [pose view](https://github.com/PetzReframed/Reframed/blob/main/tools/babyz/pose_preview.py) writes the colours of the lids and, on each frame, how its eyes are turned.
- [`entry-playback.mjs`](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/entry-playback.mjs) asks for an expression where the original's states do: in a cry, in the hand, in the crib and asleep on the floor, at the bottle, the spoon and the treats, in a tickle and at the commands of the scripts.

**Check.** The authored checks build their own eyes, frames and elements. The installed check reads an installation and writes nothing to it.

- [`eyes.test.mjs`](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/eyes.test.mjs) checks the expressions, the blink and seven eyes against what the original's routine drew for them in an emulator, and [`eyelids.test.mjs`](https://github.com/PetzReframed/Reframed/blob/main/tests/shared/eyelids.test.mjs) the rules that the two games share.
- [`live-models.test.mjs`](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/live-models.test.mjs) checks the lids drawn on a page, and the playback's own tests check each expression where it is asked for ([checks](Babyz-Live-Drawing#checks)).
- [`test_live_models.py`](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_live_models.py) checks what the pose view writes and that the module gives each live frame the same basis of its eyes as the preparer.
- The [authored browser check](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/check_browser_authored_nursery.py) reads the pixels of both eyes in Chromium: the lids of a rested baby, shut lids and a blink that comes by itself.
- With `BABYZ_GAME_DIR` set, [`test_installed_eyelids.py`](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_eyelids.py) compares the rules with the instructions of `Babyz.exe` and checks that shut lids cover both eyes of every frame that the house page shows.

Run them with `node --test tests/babyz/eyes.test.mjs tests/shared/eyelids.test.mjs tests/babyz/live-models.test.mjs`, `python -m unittest tests.babyz.test_live_models tests.babyz.test_installed_eyelids` and `python -m tests.babyz.check_browser_authored_nursery --live-baby-only`.

**Limits.** The rules rest on the code, on single routines of the original run in an emulator and on one saved portrait that shows a lowered lid. No picture of a blink or of a sleeping baby in the running original was compared. The pages draw no eyelashes, and they leave out the yawn, the burp and the hiccups that come with a blink. [The lids on the pages](Babyz-Live-Drawing#the-lids-on-the-pages) lists what else they leave out.
