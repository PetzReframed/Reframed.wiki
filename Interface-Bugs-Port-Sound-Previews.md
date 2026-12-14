# Base Game sound previews could be silent

[File Manager](Interface-Local-Files#pet-sound-folders) | [Interface bugs](Interface#bugs)

In worker mode, the game could decode a Base Game recording and still play
nothing when the player pressed Play. The default JSON reply turned the WAV
byte array into an object with numbered properties. The page could no longer
hand the recording to the browser's audio decoder. The same problem affected
every breed folder. Imported recordings already reached the page as bytes.

The [worker](https://github.com/PetzReframed/Reframed/blob/main/web/petz/browser-native-application-worker.js) transfers
the buffer of the fresh WAV built by the
[preview reader](https://github.com/PetzReframed/Reframed/blob/main/web/petz/browser-pet-sounds.js). The game's source
recording stays available for later requests. Sound lists still travel as text.

The [worker test](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/browser-native-application-host-lifetime.test.mjs)
checks both reply types across Bunnyz, Pigz and Catz folders.
