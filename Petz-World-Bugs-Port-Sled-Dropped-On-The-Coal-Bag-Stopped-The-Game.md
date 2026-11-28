# A Sled dropped on the Coal Bag stopped the game

[Documentation](Home) | [World](Petz-World) | [Bugs](Petz-World#bugs)

A Sled, or any toy other than Coal, dropped on the Coal Bag stopped the game, because the port's toy dispatcher answered only one of the bytes that the Coal Bag's drop test asks of the dropped sprite. A soak found it; the bytes and the tests are in [The bytes a drop test asks of the dropped sprite](Petz-World-Toy-Interactions#the-bytes-a-drop-test-asks-of-the-dropped-sprite).

Found in a soak (main runtime, Snow
Scene): a Sled dropped on the Coal Bag stopped the game with "Native toy update
requires invokeUnknownNativeToyUpdateVirtual (slot0x15c,
Toyz/Sled.toy:rva0x5540)".

An earlier dispatcher answered only `+150`, and only for toys. A
Sled, or any toy other than Coal, dropped on the Coal Bag stopped the game.
