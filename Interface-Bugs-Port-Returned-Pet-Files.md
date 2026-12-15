# Returned Petz was missing from File Manager

[File Manager](Interface-Local-Files) | [Interface bugs](Interface#bugs)

Return moves a pet from Adopted Petz to Returned Petz. The
[backup writer](https://github.com/PetzReframed/Reframed/blob/main/web/petz/browser-player-backup.js) includes both
directories, but [File Manager](https://github.com/PetzReframed/Reframed/blob/main/web/petz/browser-local-files-pets.js)
only looked in Adopted Petz. Its Delete action required a live roster entry.

File Manager now lists returned copies by filename in a separate folder.
**Move to Petz** uses the [existing restoration path](https://github.com/PetzReframed/Reframed/blob/main/web/petz/browser-cheat-neglect.js)
to move the save, update the Case and reset neglect. File Manager checks
disabled saves too, since those pets are absent from the roster.

After confirmation **Delete** removes only the selected file through
[pet persistence](https://github.com/PetzReframed/Reframed/blob/main/web/petz/browser-native-pet-persistence.js).
It never looks up an active pet by name or identifier for this action.
The [storage test](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/browser-local-pet-files.test.mjs)
exports a backup before and after deleting one of two identical files.
