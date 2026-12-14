# Room sounds could stop the game with a custom sound folder active

[File Manager](Interface-Local-Files#pet-sound-folders) | [Interface bugs](Interface#bugs)

A sound from a room object could stop the game while a pet sound folder was
active. Room objects and pets share the playback code. The custom sound lookup
read a flag at offset +0x3e14 before checking the object type. Shorter objects
have no storage there.

The [sound lookup](https://github.com/PetzReframed/Reframed/blob/main/web/petz/browser-pet-sounds.js) now checks
the [pet type](https://github.com/PetzReframed/Reframed/blob/main/web/petz/browser-hex-pets.js) first. Other objects
keep the ordinary sound path. The [regression test](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/browser-pet-sounds.test.mjs)
loads a named list and checks sprite, room object and door storage alongside
the pet that uses the list.
