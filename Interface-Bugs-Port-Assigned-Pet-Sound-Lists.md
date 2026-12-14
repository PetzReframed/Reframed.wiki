# An assigned folder could miss pet sounds

[File Manager](Interface-Local-Files#pet-sound-folders) | [Interface bugs](Interface#bugs)

A WAV could play in File Manager while the pet still used its usual voice.
Assigning an imported folder to a pet or breed used the original breed's
filename even when the folder had its own action list. Different breeds
can use completely different filenames for the same action.

The [sound lookup](https://github.com/PetzReframed/Reframed/blob/main/web/petz/browser-pet-sounds.js) now resolves
each list row to the corresponding WAV when it loads the folder. Playback
uses the requested action number. Missing recordings fall through to the
next source. Folders without a list still match by filename.

The [playback test](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/browser-pet-sounds.test.mjs)
checks the samples sent to the mixer for pet and breed assignments and a
missing action.
