# A press over the game was dropped during a save

[Documentation](Home) | [Interface](Petz-Interface) | [Bugs](Petz-Interface#bugs)

While the game wrote durably (a pet going back into the Case, File > Save Petz, the periodic autosave), a press over the game was dropped. This page gives the failure; the input the save boundary keeps, and its tests, are described in [Adoption workflow](Petz-Pets-Adoption#adoption-workflow).

Port bug, fixed: a press over the game
was dropped during every such write (a pet going back into the Case, File →
Save Petz, the periodic autosave; about 27 ms in one worker measurement). See
[input during a save](Petz-Testing-Mobile-Layout#input-during-a-save).
