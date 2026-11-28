# A dog swapping its toy for a stick or a bone stopped the game

[Documentation](Home) | [Pets](Petz-Pets) | [Bugs](Petz-Pets#bugs)

When a dog swapped its toy for a stick or a bone (Plan 97), the port had no route for the old toy's deletion, so the call fell through to another plan's router and stopped the game, for every toy. This page gives the failure, its cause and the check that reproduces it.

The router had no route
for it: the call fell through every plan router behind it to the
ssBringProp plan's and stopped the game, for every toy. This is the
stop most likely behind a reported game stop (Family Room, worker
runtime): a browser run with the old router stops with the same frames,
but the excerpt of the report shows only the top six
([testing](Petz-Testing-Goals-Plans-And-States#a-dog-switching-a-toy-for-a-stick-or-a-bone)).
