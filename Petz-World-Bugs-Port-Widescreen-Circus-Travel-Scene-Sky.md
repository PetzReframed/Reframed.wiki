# The widescreen Gypsy Circus travel scene's sky was streaked and stepped at the old edges

In the widescreen Gypsy Circus travel scene the night sky on both sides of the original
room rectangle showed light vertical streaks, and its brightness changed in a step at
the rectangle's left and right edges. This page gives the cause, the fix and its checks.

The earlier artwork built both side skies from one strip, the first 64 sky columns of
the original picture, repeated every 64 pixels. The strip's stars and brightness
changes came back with every copy and showed as streaks. At each old edge the copied
sky had the brightness of that strip and not of the sky it joined, a step of about one
level between the eight columns on each side of the edge.

The [widescreen artwork](https://github.com/PetzReframed/Reframed/blob/main/resources/shared/widescreen/wide-p4-circustrn.jxl)
uses one complete painting with a continuous night sky behind the gate, fences and
tent. The compositor does not restore a differently textured native rectangle over
that painting or reconstruct the side skies from copied strips. Classic keeps the
original bitmap. The
[widescreen artwork notes](Petz-World-Extended-Rooms#artwork-and-lighting) describe the
scene's composition.

The [frame-outline page](Petz-World-Bugs-Port-Widescreen-Circus-Travel-Scene-Frame-Outline) describes
the complete-image composition and its artwork and component checks. Those checks
do not establish browser gameplay acceptance.
