# Resizing the Case with the Petz Photo dialog open stopped the game

[Documentation](Home) | [Interface](Petz-Interface) | [Bugs](Petz-Interface#bugs)

Pressing the Case's inventory arrow, or folding or unfolding the Case, with the Petz Photo dialog open stopped the game, because the port posted the dialog's message under a name that no host provides. This page gives the failure and its cause.

The post has to be `postMessageA`: named
`postMessage`, which no host provides, such a press with the dialog open
stopped the game with "Native Case size requires postMessage".
