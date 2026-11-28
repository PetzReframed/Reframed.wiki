# Idle's scan stopped the game when sprite type 33 answered nothing

[Documentation](Home) | [Oddballz](Oddballz) | [Bugs](Oddballz#bugs)

Idle's scan over every sprite type (`1180:17f2`) reads the holder of what a lookup answers, and in the port it stopped the game when type 33 answered nothing. This page records the failure; the check that keeps it fixed is in [Noticing each other](Oddballz-Testing-Several-Creatures#noticing-each-other).

The scan stopped the game when type 33 answered nothing.
