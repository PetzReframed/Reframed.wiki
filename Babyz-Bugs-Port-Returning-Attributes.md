# Temporary changes to an imported baby's traits came back after reload

A baby can arrive with a temporary change to a preference. During play it wears off. For example, one extra point can put a trait of 29 over the threshold for [feeling full](Babyz-Feeding). Loading the same baby again brought back the extra point.

The original writes both descriptors at VAs `0x601934` and `0x601952`. Each entry updates before it writes the remaining adjustment and rate (`0x5ba0dc–0x5ba0f5`, `0x5e2346–0x5e2388`). The deadline stays in memory. The [house](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/storage-page.mjs) now saves the remaining amounts with that baby's development. [Entry playback](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/entry-playback.mjs) supplies the live values. The second calculation on a temporary copy for a meal does not carry over.

Changing the group in Play Together rebuilds the page. A baby who stayed in play could lose a second point on loading the new page, even before the next adjustment was due. The one-use handoff now keeps that baby's clock origin and each live deadline for the rest of the visit. A fresh visit starts new deadlines from the saved adjustments.

The [file reader](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/save-layout.mjs) needs a complete layout. It skips unknown values, masks, zero adjustments and unweighted toy preferences. The [writer](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/care-fields.mjs) updates only the signed adjustment of the first baby. Restore checks the sign and size against the original import, so an earlier copy can recover an earlier adjustment. The other bytes of the entry still have to match.

[Generated tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/babyz-storage.test.mjs) check downloads, repeated group changes, a damaged handoff, ZIP backups, the other baby in a pair, an interrupted write and invalid changes. The [installation check](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_feeding.py) follows the original calls and field offsets.
