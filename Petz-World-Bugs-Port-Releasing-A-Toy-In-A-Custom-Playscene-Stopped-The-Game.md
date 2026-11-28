# Releasing a toy in a custom playscene stopped the game

[Documentation](Home) | [World](Petz-World) | [Bugs](Petz-World#bugs)

Releasing a toy held inside a custom playscene stopped the game, because the port did not route the custom room's slot that a toy's event sound asks. The playscene checks found it; the check that covers it is in [Toys and pets in a custom playscene](Petz-Testing-Playscene-Editor#toys-and-pets-in-a-custom-playscene).

- *Fixed.* Releasing a toy that is held inside a custom playscene stopped the game
  ("Native Alpo event sound requires invokeUnknownNativeAlpoEventSoundAreaVirtual"):
  [toys and pets in a custom playscene](Petz-Testing-Playscene-Editor#toys-and-pets-in-a-custom-playscene).
  This check still moves its Music Box there with `MoveAlpoToHost`.
