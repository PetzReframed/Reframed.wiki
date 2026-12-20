# Restore Original Colors left painted fur looking different

After painting a Bunny or another pet with textured fur, **Restore Original Colors**
could leave the coat looking flat or the wrong shade. The [Petz Profile](Petz-Interface-Help-And-Profile)
picture could still show the paint. Taking the pet out of the Case again restored
the coat.

[Painting](https://github.com/PetzReframed/Reframed/blob/main/web/petz/native-ballz-color.js) can remove a texture or
replace it with one that accepts a new color. Restoring the palette values alone
left the replacement in the live drawing data.

[Color restoration](https://github.com/PetzReframed/Reframed/blob/main/web/petz/native-pet-color-restore.js) now uses
the same [texture loader](https://github.com/PetzReframed/Reframed/blob/main/web/petz/native-ballz-textures.js) as
the Case for each painted part before clearing the paint flags. Unpainted parts
keep their textures. The [profile dialog](https://github.com/PetzReframed/Reframed/blob/main/web/petz/native-petz-profile.js)
repaints after the new portrait is captured.

The [coat tests](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/native-ballz-color.test.mjs) cover
removed and replaced textures, including repeated painting and restoration.
The [profile test](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/native-pet-color-restore.test.mjs)
checks that the portrait is ready before the dialog repaints.
