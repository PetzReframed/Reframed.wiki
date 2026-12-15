# Sound folder errors hid the failing file

[File Manager](Interface-Local-Files) | [Interface bugs](Interface#bugs)

The [sound importer](https://github.com/PetzReframed/Reframed/blob/main/web/petz/browser-pet-sounds.js) used the
same error for an invalid list and an unreadable recording. The window
displayed only the folder name.

The importer identifies the member that failed, reports list problems
separately and accepts common text export differences while keeping the
order of actions. The [folder tests](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/browser-pet-sounds.test.mjs)
cover path validation, larger clips and lists with a byte order mark.
A [window test](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/browser-local-files-hex.test.mjs)
checks the filename in the displayed error.
