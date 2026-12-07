# Ants disappeared when their entry target was picked up

[Documentation](Home) | [World](Petz-World) | [Back Yard](Petz-World-Back-Yard-And-Asian-Temple#ants-port-addition)

Picking up the food that attracted an entering ant group made the visible
ants disappear immediately. Removing the target had the same effect. The
entry update treated the missing candidate or invalid food reservation as
a failed path, which reset the entire group.

The [group controller](https://github.com/PetzReframed/Reframed/blob/main/web/petz/backyard-ant-group.js) now
releases its reservations and turns the visitors back toward their original
entry edge when the target is lost. It keeps the same four ant objects and
their positions, advances their exit on native updates, and removes the group
only after all four are beyond the edge. The retreat does not move the food
or select another target, even if new food appears.

The [group regression](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/backyard-ant-group.test.mjs)
covers both entry edges, small food, large food and cooperative loads, with
held and removed targets. It checks stable ant
identities, released reservations, bounded outward movement, no food
movement or retargeting, and removal only after the entire group exits.
See [the component results and their limits](Petz-Testing-Rooms-Back-Yard-And-Asian-Temple#back-yard-ants).
Browser gameplay acceptance remains pending.
