# A pet with a WAV-only folder could be silent

[File Manager](Interface-Local-Files#pet-sound-folders) | [Interface bugs](Interface#bugs)

File Manager previews read individual WAVs. In the room, a pet first loads
the list named by its definition. When an older import kept only the WAVs,
[voice initialization](https://github.com/PetzReframed/Reframed/blob/main/web/petz/native-sound-startup.js) could
disable playback before any clip was requested.

The [folder reader](https://github.com/PetzReframed/Reframed/blob/main/web/petz/browser-pet-sounds.js) can supply
the matching Base Game action list for a WAV-only folder. The two-letter
folder code, species path and list name must match. The imported recordings
still take priority over the game's recordings. The stored folder is unchanged.

The [regression test](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/browser-pet-sounds.test.mjs)
loads that list through the native reader, checks the selected samples and
keeps unrelated folders and species separate.
