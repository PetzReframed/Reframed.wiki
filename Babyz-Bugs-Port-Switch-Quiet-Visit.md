# Switching babies counted play as time away

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

Return after three hours away and play for a minute without feeding the baby. Switching to another baby and back could reset energy to 100 and change the course of an illness. The house counted 181 minutes since the last care change, even though the baby had just left play.

The [house](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/storage-page.mjs) stops the normal exit saves when it switches babies. It now dates the active visit before switching. This includes [playmates](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/house-playmates.mjs) and keeps the time of each baby's last meal. A File Manager upload that leaves everyone playing does not end a visit.

The [storage checks](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/babyz-storage.test.mjs) switch away from a generated import and a visiting adoption at this boundary, check an inactive adoption and resume play with both babies.
