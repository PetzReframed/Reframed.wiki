# Restored Adopt Now lettering was white

[Documentation](Home) | [World](Petz-World) | [Restored rooms](Petz-World-Restored-Rooms)

The restored Petz 4 Adoption Center drew the Adopt Now caption in white instead
of the original yellow. Both the normal and pressed button frames were affected.

The port replaces the artwork's English lettering with a translated caption,
using a blank button face and retaining the original medal. The shared caption
call used palette entry 245 for every button, losing Adopt Now's original color.
[The drawing routine](https://github.com/PetzReframed/Reframed/blob/main/web/petz/native-adoption-sprite-drawing.js)
now selects yellow entry 251 for that restored button. The other buttons and
the stock Adoption Center retain their existing colors.

The focused [button drawing tests](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/native-adoption-sprite-drawing.test.mjs)
and [surface text tests](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/native-surface-text.test.mjs)
passed. The button regression covers normal and pressed states, translation
exactly once per caption, the retained medal, and the split Go To control.
These are component checks, not full browser acceptance.
