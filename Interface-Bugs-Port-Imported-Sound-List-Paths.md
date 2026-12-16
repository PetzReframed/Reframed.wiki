# File Manager rejected Resource sound lists

[File Manager](Interface-Local-Files#pet-sound-folders) | [Interface bugs](Interface#bugs)

Some custom pets refer to a voice under `Resource\Dogz` or `Resource\Catz`.
The importer required a `ptzfiles` header and backslashes throughout. A bad
header, an invalid path and a size limit all gave the same message.

The [sound reader](https://github.com/PetzReframed/Reframed/blob/main/web/petz/browser-pet-sounds.js) matches the
two layouts by species, folder and list name. It normalizes separators in
the playback copy. Blank lines between actions and paths that leave the
folder are rejected with a line number. Skipping a row would change every
action after it.

[Import and playback tests](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/browser-pet-sounds.test.mjs)
cover nested recordings, both species, mixed separators and reloading a list.
A [File Manager check](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/browser-local-files-hex.test.mjs)
checks the name and line number shown for a bad path.
