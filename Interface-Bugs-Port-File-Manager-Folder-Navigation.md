# A second click could miss a folder

[File Manager](Interface-Local-Files) | [Interface bugs](Interface#bugs)

Selecting a folder rebuilt the file list, replacing the button between
clicks and sometimes moving it under the pointer. The window also ignored
the browser's double-click count when the interval exceeded half a second.

The [shared window](https://github.com/PetzReframed/Reframed/blob/main/web/shared/browser-local-files-window.js)
updates the ordinary pointer selection in place and checks the browser's
click count on the same row. Keyboard navigation and range selection clear
the pending click. The [folder test](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/browser-local-files-hex.test.mjs)
checks the original button stays connected, opens a sound folder and returns
to it with Enter.
