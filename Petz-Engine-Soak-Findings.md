# Game stops found by soak runs

[Documentation](Home) | [Engine](Petz-Engine)

Failures that long unattended runs of the real page exposed, each with its cause in the port and the correction. The soak checks themselves are described in the testing pages.

## Game stops found by the scene soak

A static sweep and the scene soak found and fixed stops that have pages of
their own, listed under [Bugs](#bugs).

The soak ran cats in both runtimes, dogs (main) and a cat with a dog (worker)
in the Family Room, Kitchen, Back Yard, Arabia, AsianTemple, Fantasy Castle,
Beach and Salon. The Haunted Box carried in the Haunted Mansion and carrying
the Enchanted Box are fixed; see
[A sprite a pet holds](Petz-World-Toy-Interactions#a-sprite-a-pet-holds-drawing-carrying-and-tugging). The
stops of a dog digging on the Beach and of the Nursery pointer are fixed; see
[Sprite_Hole and MakeHoleHere](Petz-World-Toy-Interactions#sprite_hole-and-makeholehere) and
[the Nursery ledges](Petz-World-Room-Contents#nursery-initial-stock-and-per-visit-fixtures).

## Game stops found by the long-play soak

A long-play soak on the production page (both runtimes) found and
fixed stops that have pages of their own, listed under [Bugs](#bugs).

In all 32 shipped breed files, Pet `+410` is the import of EXE ordinal 5499,
`CharacterSprite::MapTraitToRange` `4b8b40`; no breed overrides it.

Tests added:

- `tests/petz/browser-runtime-filesystem.test.mjs`: "one private copy per mounted file
  serves both the CRT and the namespace" (see
  [Startup memory](Petz-Performance-Memory#startup-memory)).

The stops found but not yet fixed are listed in
[reported bugs](https://github.com/PetzReframed/Reframed/issues).

**Reported stops, fixed** (port bugs, not original ones) have pages of their
own too, listed under [Bugs](#bugs).

See [the checks](Petz-Testing-Soaks-And-Long-Sessions#reported-game-stops).

## Bugs

- [A dog's wantAttention plan stopped the game](Petz-Pets-Bugs-Port-Want-Attention-Plan-Stopped-The-Game) (port): Plan 107 wantAttention was not routed.
- [A dog's custom locomotion stopped the game](Petz-Pets-Bugs-Port-Dog-Custom-Locomotion-Stopped-The-Game) (port): Dogs' custom locomotion and its three slots were missing.
- [Long stroking stopped the game](Petz-Pets-Bugs-Port-Long-Stroking-Stopped-The-Game) (port): CanGoToSleepAfterPetting was missing.
- [Two pet slots of watchObject and StalkAttackSprite stopped the game](Petz-Pets-Bugs-Port-Watch-Object-And-Stalk-Attack-Slots-Stopped-The-Game) (port): Pet +364 and +710 had no routes.
- [A picture frame's basket check stopped the game](Petz-World-Bugs-Port-Picture-Frame-Basket-Check-Stopped-The-Game) (port): The picture frames' +240 had no route.
- [Pet calls on the Enchanted Box, Haunted Box and cursor stopped the game](Petz-World-Bugs-Port-Pet-Calls-On-The-Boxes-And-The-Cursor-Stopped-The-Game) (port): The boxes and the cursor lacked the shared Alpo bodies pets read.
- [The exit door's sound stopped the game now and then](Petz-World-Bugs-Port-Exit-Door-Sound-Stopped-The-Game) (port): A 16-byte record was reused for a 20-byte sound handle.
- [A fault inside GoalToken destroyed its argument references twice](Petz-Pets-Bugs-Port-Goal-Token-Arguments-Were-Destroyed-Twice) (port): Callers destroyed GoalToken's argument references again after a fault.
- [The distant dog's bark stopped the game in the Back Yard](Petz-Pets-Bugs-Port-Distant-Dog-Bark-Stopped-The-Game) (port): The bark filter's MapTraitToRange went down unrouted chains.
- [A pet's footsteps in the Editor stopped the game](Petz-World-Bugs-Port-Pet-Footsteps-In-The-Editor-Stopped-The-Game) (port): The Editor's footprint letters were missing.
- [A cold pet stopped the game](Petz-Pets-Bugs-Port-A-Cold-Pet-Stopped-The-Game) (port): ActCold's MapTraitToRange went down unrouted chains.
- [A toy dropped while the obstacle course runs stopped the game](Petz-World-Bugs-Port-Toy-Dropped-During-The-Obstacle-Course-Stopped-The-Game) (port): The obstacle course did not answer the drop tests.
- [The Adoption Center's butterfly could stop the game](Petz-World-Bugs-Port-Adoption-Center-Butterfly-Could-Stop-The-Game) (port): The butterfly's cast asked for a missing host service.
- [The Back Yard's arriving butterfly could stop the game](Petz-World-Bugs-Port-Back-Yard-Butterfly-Arrival-Could-Stop-The-Game) (port): The butterfly's cast asked for a missing host service.
- [A stronger goal over an Enchanted Box goal stopped the game](Petz-Pets-Bugs-Port-Stronger-Goal-Over-An-Enchanted-Box-Goal-Stopped-The-Game) (port): The box's goal descriptors hid the bytes AddGoal reads.
- [PopScript on an unused slot stopped the game](Petz-Engine-Bugs-Port-Popscript-On-An-Unused-Slot-Stopped-The-Game) (port): PopScript did not ignore slot -1 and inactive slots.
- [A dog burying a toy on the Beach or in the Back Yard stopped the game](Petz-World-Bugs-Port-Dog-Burying-A-Toy-Outside-The-Family-Room-Stopped-The-Game) (port): The drop-target Host dispatch did not know the hole.
