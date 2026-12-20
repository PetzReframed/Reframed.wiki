# Delete was unavailable for multiple selected Petz

[File Manager](Interface-Local-Files) | [Interface bugs](Interface#bugs)

Selecting a second pet cleared the single choice used by the Delete
button and context menu. The keyboard handler also consumed Delete
without opening a confirmation.

The [shared window](https://github.com/PetzReframed/Reframed/blob/main/web/shared/browser-local-files-window.js)
now passes selected files to the [Petz panel](https://github.com/PetzReframed/Reframed/blob/main/web/petz/browser-local-files-panel.js)
in Petz and Returned. It excludes folder rows so Select All cannot reach
into a subfolder. The panel checks the whole selection before asking once.

Each file is archived before removal. The [game](https://github.com/PetzReframed/Reframed/blob/main/web/petz/browser-local-files-pets.js)
checks the adopted pet's roster ID and saved identity again in case the
filename has changed hands. Returned files use their own directory.
A refusal leaves the file in place and removes its provisional archive.
Only successful deletions clear folder assignments.

The [window tests](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/browser-recycle-bin.test.mjs)
cover cancellation, partial failure, protected pets and closing the window.
The [pet file tests](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/browser-local-pet-files.test.mjs)
check that a replacement pet keeps its file.
