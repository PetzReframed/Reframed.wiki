# Changing playmates moved seated babies to the floor

Applying Play Together rebuilt the Kitchen with the toys still on the
tray and the seated baby back on the floor. Playing alone could also
hide the second chair when another baby still lived at home.

The large [Kitchen](Babyz-Kitchen#high-chairs) counts adopted babies
(Kitchen RVA `0x6b73–0x6b83`). [Play Together](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/house-playmates.mjs)
checks the adoptions at home. A baby at Grandma's does not occupy a
place in the house. An item saved on the second tray can still make
the chair visible when it returns.

The [one-use handoff](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/storage-page.mjs) keeps a
chair index for each continuing baby, including its own wait and
impatience when seated. It captures the seat or crib before the old
actor stops. [Playback](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/entry-playback.mjs)
checks the current Kitchen and the other occupants. It starts the
high-chair goal at priority 100 and aligns ball 70 to the current seat.
A drop finishes sitting down. A meal or reach returns to a seated pose
without replaying a bite or grabbing a tray item. Moving to another
room releases the chair as usual. Chair coordinates and actions stay
out of permanent saves.

[Kitchen tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/kitchen-feeding.test.mjs)
cover both seats, the reversed tray, a missing or occupied chair and
a lift. [Storage tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/babyz-storage.test.mjs)
reorder the guests and stop the old actors. The [house check](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/check_playmates.py)
seats a baby and checks the seat point while adding and removing a playmate.
