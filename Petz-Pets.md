# Pets

[Documentation](Home) | [Petz 5](Petz)

These pages describe how pets choose what to do, respond to the player and each other, learn tricks and raise a litter. They also cover adoption and behaviour introduced by the port.

| Page | Contents |
| --- | --- |
| [Stock breed appearance](Petz-Pets-Breed-Appearance) | Corrected coat textures, markings and inheritance for the five additional cat breeds. |
| [Adoption](Petz-Pets-Adoption) | The Adoption Center and the adoption workflow: preview pets, slot messages, clothed breeds, the breed list, name suggestions, the starter toy and the Happy Pet Certificate. |
| [Affinity Goals](Petz-Pets-Affinity) | A port addition in Behavior Options: a goal for two buddies of each kind (dogs play chase, cats groom, pigs root, bunnies nap), and the rules for same-sex pairs, pairs of two kinds, courtship in a family, relationships that change and courtship that lasts. The page also describes the original relationship system they change. |
| [Native behavior-trait values](Petz-Pets-Behavior-Traits) | Trait tables, needs-related reads, modifiers, associations, relationships and saved behaviour data. |
| [Breeding, birth and litters](Petz-Pets-Breeding-And-Litters) | Mating, pregnancy, birth and the family: sleep and nesting, the child copy, how offspring appearance and traits are mixed, the Hart, the birth announcement and the Nursery. |
| [Carrying, calling and hand-feeding](Petz-Pets-Carrying-Calling-Feeding) | What the original program does when the player picks a pet up, calls it or feeds it from the hand, and how the port routes those inputs. |
| [Cats eat fish from bowls](Petz-Pets-Cats-Eat-Fish) | An optional rule for hungry, very lively cats, the contained fish's return and the stored setting. |
| [Cats eat mice](Petz-Pets-Cats-Eat-Mice) | An optional port addition, off by default, in which a cat that catches the Mouse eats it. The page states the rule, the original routines it attaches to and its limits. |
| [Cursor goals and reactions](Petz-Pets-Cursor-Goals) | Goals and plans that involve the player's cursor: cursor events, loneliness and affection, following, and the eye-contact plans. |
| [Goals and goal selection](Petz-Pets-Goals) | How a pet chooses what to do: the goal-selection tables and filters, the veto of Behavior Options, the CatMoment state, and individual goals whose selection or execution needed separate work. |
| [Learning, preferences and willingness](Petz-Pets-Learning-And-Preferences) | What a pet learns from play and how that feeds later choices: reinforcement and association strength, learned sprite preference, the tug candidate filter, willingness gates, relationship memory and food acceptance. |
| [Luring a mouse](Petz-Pets-Lure-Mouse) | How a cat comes to choose the lureMouse goal by itself: the searches that can offer it, its filter, the goals that compete with it, what the room needs and how long a typical wait is. |
| [More pets out](Petz-Pets-More-Pets-Out) | A port addition that lets more than two pets be out at once (`PETZ_MAX_PETS`): what the original two slots assume, what the port changes and how the interface shows it. |
| [Neglect, running away and growing up](Petz-Pets-Neglect-And-Growing-Up) | The original neglect rules, the Petz Care Alert and running away, with the port's optional protection, the neglect cheats and growing up while the game is closed. |
| [Pets with each other](Petz-Pets-Peers) | Social approach, peer reactions and associations, grooming, gifts, cat fights, flirting and the periodic relationship update between two pets. |
| [Pet states](Petz-Pets-Pet-States) | Coverage of the original pet state machine: which states are dispatched, and the behaviour of individual states such as eating, tossing, nipping, being thrown or held, fetching and swatting. |
| [Petting and the cursor](Petz-Pets-Petting-And-Cursor) | The original petting system: the contact input boundary, cursor commands and their cleanup, the pulled pointer, petting through the shared world and spraying with the bottles. |
| [Pigs and bunnies](Petz-Pets-Pigs-And-Bunnies) | Port additions that make pigs and bunnies adoptable: where their resources come from, their appearance variants and the bunny coats. |
| [Plans](Petz-Pets-Plans) | The original plans that carry out a goal, described plan by plan with the routine addresses, the states they push and the port's coverage. |
| [Trick training](Petz-Pets-Trick-Training) | How tricks are taught and performed: the trick bodies, the perform plans, how a training session starts and which routine inserts the training goal. |
| [Tug, pickup and swat plans](Petz-Pets-Tug-Plans) | How a tug script targets a sprite and steers the pet, what counts as completion of a step and of the plan, and the native tug, pickup and swat acquisition plans. |

## Bugs

For defects across all Petz 5 systems, see the [original-game bug index](Petz-Original-Game#bugs-of-the-original-game).

### Original

| Bug | Summary |
| --- | --- |
| [Stock cat coats use inconsistent texture and inheritance definitions](Petz-Pets-Bugs-Original-Stock-Cat-Coat-Definitions) | Some original cat breeds have coat definitions that disagree with their visible markings or inheritance roles. |
| [Releasing a pet shifts its body before choosing the landing](Petz-Pets-Bugs-Original-Release-Shifts-The-Body-Before-The-Landing) | State9's release branch skips the scruff alignment, so a released pet can take a longer landing. |
| [Grounded releases can select an airborne landing sequence](Petz-Pets-Bugs-Original-Grounded-Release-Selects-An-Airborne-Landing) | State10 measures nearness to the ground from the screen bottom, not from the floor. |
| [Manually edited odd eyes lose their pair during inheritance](Petz-Pets-Bugs-Original-Odd-Eyes-Lose-Their-Pair-In-Inheritance) | Inheritance copies one iris colour to both eyes, so edited odd eyes are not inherited as a pair. |
| [A litter that becomes due in the room goes to an empty Nursery](Petz-Pets-Bugs-Original-Litter-Due-In-A-Room-Goes-To-An-Empty-Nursery) | A litter that falls due while the mother is out leads to an empty Nursery. |
| [A grown litter called in another room goes to an empty Nursery](Petz-Pets-Bugs-Original-Grown-Litter-Called-In-Another-Room-Goes-To-An-Empty-Nursery) | Calling a parent out in another room when its young have grown up still switches to an empty Nursery. |
| [Automatic nesting and put-to-bed searches use an empty candidate list](Petz-Pets-Bugs-Original-Nesting-And-Put-To-Bed-Search-An-Empty-List) | The nesting and put-to-bed filters pass an empty candidate list, so automatic searches fail. |
| [Forgetting a sprite corrupts association indexes](Petz-Pets-Bugs-Original-Forgetting-A-Sprite-Corrupts-Association-Indexes) | Moving a departed peer's associations to the anonymous key corrupts the index list. |
| [Child creation discards an allocated ancestry copy](Petz-Pets-Bugs-Original-Child-Creation-Leaks-An-Ancestry-Copy) | Every new child leaks a discarded 52-byte ancestry copy. |
| [Pregnant PetzInfo teardown leaks unborn appearance owners](Petz-Pets-Bugs-Original-Pregnant-Pet-Teardown-Leaks-Unborn-Appearances) | Destroying a pregnant pet's record leaks the unborn offspring appearances. |
| [Birth abandons the copied pregnancy owners](Petz-Pets-Bugs-Original-Birth-Abandons-The-Pregnancy-Owners) | After a birth the pregnancy's genome, ancestry and appearances stay allocated. |
| [Plan 24 sorts the pet behind the bowl before it docks](Petz-Pets-Bugs-Original-Plan-24-Sorts-The-Pet-Behind-The-Bowl) | Plan 24 draws the pet behind the bowl before it docks, so the bowl's physics shoves the bowl. |
| [Healthy Treats cannot start trick training](Petz-Pets-Bugs-Original-Healthy-Treats-Cannot-Start-Trick-Training) | No Healthy treat passes the training predicate, although the tips promise tricks for them. |
| [A sex byte other than 0 or 1 pairs with both sexes](Petz-Pets-Bugs-Original-Sex-Byte-Other-Than-0-Or-1-Pairs-With-Both-Sexes) | A sex byte other than 0 or 1 courts and mates with both sexes. |
| [Sunbathing ignores which rectangle it picked](Petz-Pets-Bugs-Original-Sunbathing-Ignores-The-Rectangle-It-Picked) | Plan 95 overwrites the random rectangle index it drew. |
| [Throwing a pet reads garbage first](Petz-Pets-Bugs-Original-Throwing-A-Pet-Reads-Garbage-First) | State 65 reads an uninitialized floor point before its first script. |
| [The announcement button disappears for good](Petz-Pets-Bugs-Original-Announcement-Button-Disappears-For-Good) | The Hart's announcement button stays hidden after the first announcement. |
| [A newborn's two sex flags can differ until reload](Petz-Pets-Bugs-Original-Newborn-Sex-Flags-Differ-Until-Reload) | A second sex draw changes PetzInfo but not the ancestry. |
| [The pet name is filtered only while typing](Petz-Pets-Bugs-Original-Pet-Name-Filtered-Only-While-Typing) | A pasted pet name bypasses the filter of file-name characters. |
| [Pick A Pet pauses the breed folders](Petz-Pets-Bugs-Original-Pick-A-Pet-Leaves-The-Breed-Folders-Paused) | Closing Pick A Pet without a choice leaves the breed folder watchers paused (inferred). |
| [The distant dog script is missing](Petz-Pets-Bugs-Original-Distant-Dog-Script-Is-Missing) | The distant-barking goal loads a script no shipped file contains. |
| [A catch beside the Case can miss the toy](Petz-Pets-Bugs-Original-A-Catch-Beside-The-Case-Can-Miss-The-Toy) | Beside the Case, the attach routine's Case rule refuses many catches of the toss game. |

### Port

| Bug | Summary |
| --- | --- |
| [A fighting pet disappeared](Petz-Pets-Bugs-Port-A-Fighting-Pet-Disappeared) | Combat moved one pet into its partner without setting its drawing attachment. |
| [Social goals ignored the partner relationship requirement](Petz-Pets-Bugs-Port-Social-Goals-Ignored-The-Partner-Relationship) | The minimum relationship type was read from the wrong word, so nearly any pair could flirt. The port now reads the correct word. |
| [Earning the Happy Pet Certificate stopped the game](Petz-Pets-Bugs-Port-Earning-The-Certificate-Stopped-The-Game) | Before the dialog was ported, earning the certificate stopped the game. |
| [Releasing a pet into a basket stopped the game](Petz-Pets-Bugs-Port-Releasing-A-Pet-Into-A-Basket-Stopped-The-Game) | The dropped states did not route SetDrawPoint, which basket types 2 and 3 call. |
| [Opening the Family Room window with a pet out stopped the game](Petz-Pets-Bugs-Port-Opening-The-Family-Room-Window-Stopped-The-Game) | The pet event dispatch answered GetLove only for a few classes. |
| [A catch attachment stopped the game at an unimplemented hook](Petz-Pets-Bugs-Port-Pickup-Attachment-Stopped-At-An-Unimplemented-Hook) | The attachment test asked an unimplemented hook for a pet target's state. |
| [A thrown pet with the Case in its room stopped the game](Petz-Pets-Bugs-Port-Thrown-Pet-Near-The-Case-Stopped-The-Game) | The Case z-sort did not route +21c for a pet in state 65. |
| [Two dogs playing catch stopped the game](Petz-Pets-Bugs-Port-Two-Dogs-Playing-Catch-Stopped-The-Game) | The toss, nip and catch-attachment states read a pet's state machine through a slot that holds its table, and the catch had no +274 route for balls and starter toys. The port corrects both errors. |
| [Petting a pet in the Adoption Center stopped the game](Petz-Pets-Bugs-Port-Petting-In-The-Adoption-Center-Stopped-The-Game) | The petting cast had no answer for the Adoption Center's Area. |
| [Petting a pet in a basket stopped the game](Petz-Pets-Bugs-Port-Petting-A-Pet-In-A-Basket-Stopped-The-Game) | The petting cast had no route for a pet whose Host is a toy's. |
| [A dog swapping its toy for a stick or a bone stopped the game](Petz-Pets-Bugs-Port-Dog-Swapping-A-Toy-Stopped-The-Game) | Plan 97's router had no route for the old toy's deletion. |
| [The first world update after a conception stopped the game](Petz-Pets-Bugs-Port-First-Update-After-A-Conception-Stopped-The-Game) | The Hart Host had no world-update route, so a conception stopped the game. |
| [Dropping a pet stopped the game at bounce docking](Petz-Pets-Bugs-Port-Dropping-A-Pet-Stopped-At-Bounce-Docking) | StateDropped's +954 had no route, so dropping a pet stopped the game. |
| [Calling a pet never fired](Petz-Pets-Bugs-Port-Calling-A-Pet-Never-Fired) | The Shell projection lacked the double-click byte, so a call never fired. |
| [Releasing a cat over a ledge or a basket stopped the game](Petz-Pets-Bugs-Port-Release-Over-A-Ledge-Or-Basket-Stopped-The-Game) | States 49 and 17 were not ported, so such a release stopped the game. |
| [Baskets built from their modules were never found](Petz-Pets-Bugs-Port-Baskets-Built-From-Modules-Were-Never-Found) | Module-built baskets answered the basket query false. |
| [Every breed used the base eye-target body](Petz-Pets-Bugs-Port-Every-Breed-Used-The-Base-Eye-Target-Body) | The base EyesNormal body was used for breeds that override it. |
| [The first fearful spray stopped the game](Petz-Pets-Bugs-Port-First-Fearful-Spray-Stopped-The-Game) | The fear and shame emotions and Pet +370 had no port. |
| [Petting a newborn stopped the game](Petz-Pets-Bugs-Port-Petting-A-Newborn-Stopped-The-Game) | The port treated ILoveYouMom at Pet +988 as a sound. |
| [A pig's emotion update stopped the game](Petz-Pets-Bugs-Port-Pig-Emotion-Update-Stopped-The-Game) | The pig's emotion update had a frame of 0xf4 bytes instead of 0xf8. |
| [A due litter with the Hart still in the room stopped the game](Petz-Pets-Bugs-Port-Hart-At-The-Area-Exit-Stopped-The-Game) | The Area exit did not treat the Hart like the other plain actors. |
| [The basket goal's filter stopped the game on a mouse](Petz-Pets-Bugs-Port-Basket-Goal-Filter-Stopped-On-A-Mouse) | The goal target-class queries had no answer for a MouseSprite. |
| [A sleepy pet stopped the game in locomotion state 4](Petz-Pets-Bugs-Port-Sleepy-Pet-Stopped-The-Locomotion-State) | Locomotion state 4 lacked its asleep branch. |
| [A pig or bunny mother with a saved litter stopped the game after a restart](Petz-Pets-Bugs-Port-Saved-Pig-Or-Bunny-Litter-Stopped-The-Game) | A saved kit's descriptor path named a breed file that had moved. |
| [Locomotion state 4 stopped at an unported branch](Petz-Pets-Bugs-Port-Locomotion-State-4-Stopped-At-An-Unported-Branch) | State 4's action-20 branch for a timid pet was not ported. |
| [A dog looking for something to bury stopped the game](Petz-Pets-Bugs-Port-Dog-Looking-For-Something-To-Bury-Stopped-The-Game) | FindBuryToy was not ported. |
| [A dog given an event with a target stopped the game in the bury filter](Petz-Pets-Bugs-Port-Watered-Dog-Stopped-The-Game-In-The-Bury-Filter) | The bury filter sent two slots to a router that does not answer them. |
| [A cat's lureMouse goal outside the Family Room stopped the game](Petz-Pets-Bugs-Port-Lure-Mouse-Goal-Outside-The-Family-Room-Stopped-The-Game) | The lure-mouse helpers knew only a few rooms. |
| [A mother changing area with her newborn stopped the game](Petz-Pets-Bugs-Port-Mother-Changing-Area-With-Her-Newborn-Stopped-The-Game) | CarryBaby's attachment slots and the carry goal were not routed. |
| [A dog's wantAttention plan stopped the game](Petz-Pets-Bugs-Port-Want-Attention-Plan-Stopped-The-Game) | Plan 107 wantAttention was not routed. |
| [A dog's custom locomotion stopped the game](Petz-Pets-Bugs-Port-Dog-Custom-Locomotion-Stopped-The-Game) | Dogs' custom locomotion and its three slots were missing. |
| [Long stroking stopped the game](Petz-Pets-Bugs-Port-Long-Stroking-Stopped-The-Game) | CanGoToSleepAfterPetting was missing. |
| [Two pet slots of watchObject and StalkAttackSprite stopped the game](Petz-Pets-Bugs-Port-Watch-Object-And-Stalk-Attack-Slots-Stopped-The-Game) | Pet +364 and +710 had no routes. |
| [A fault inside GoalToken destroyed its argument references twice](Petz-Pets-Bugs-Port-Goal-Token-Arguments-Were-Destroyed-Twice) | Callers destroyed GoalToken's argument references again after a fault. |
| [The distant dog's bark stopped the game in the Back Yard](Petz-Pets-Bugs-Port-Distant-Dog-Bark-Stopped-The-Game) | The bark filter's MapTraitToRange went down unrouted chains. |
| [A cold pet stopped the game](Petz-Pets-Bugs-Port-A-Cold-Pet-Stopped-The-Game) | ActCold's MapTraitToRange went down unrouted chains. |
| [A stronger goal over an Enchanted Box goal stopped the game](Petz-Pets-Bugs-Port-Stronger-Goal-Over-An-Enchanted-Box-Goal-Stopped-The-Game) | The box's goal descriptors hid the bytes AddGoal reads. |
| [A pet picking up at the Enchanted Box or Haunted Box stopped the game](Petz-Pets-Bugs-Port-Picking-Up-At-The-Enchanted-Or-Haunted-Box-Stopped-The-Game) | The pickup states had no route for the two box classes. |
| [Catching a fetched toy stopped the game](Petz-Pets-Bugs-Port-Catching-A-Fetched-Toy-Stopped-The-Game) | State 20 had no route for a ball's or Flying Disk's +274. |
| [A cat catching the Mouse while pouncing stopped the game](Petz-Pets-Bugs-Port-Cat-Catching-The-Mouse-While-Pouncing-Stopped-The-Game) | The bounce-dock router lacked the Mouse table. |
| [Drawing a caught Mouse stopped the game](Petz-Pets-Bugs-Port-Drawing-A-Caught-Mouse-Stopped-The-Game) | The +70 drawing router lacked the Mouse table. |
| [A biorhythm event in the Adoption Center stopped the game](Petz-Pets-Bugs-Port-Biorhythm-Event-In-The-Adoption-Center-Stopped-The-Game) | The biorhythm router lacked +790. |
| [State 10 skipped the final cat landing roll](Petz-Pets-Bugs-Port-State-10-Skipped-The-Final-Cat-Landing-Roll) | An else-if skipped the original fallthrough. |
| [A pig nosing the Enchanted Box stopped the game](Petz-Pets-Bugs-Port-A-Pig-Nosing-The-Enchanted-Box-Stopped-The-Game) | The action-state dispatcher lacked the boxes' speed and angle. |
| [A failed dance frame load raised an error instead of failing quietly](Petz-Pets-Bugs-Port-Failed-Dance-Frame-Load-Raised-An-Error) | The half-built frame node's library went to the XMemory destructor. |
| [Deleting a newborn its mother carried stopped the game](Petz-Pets-Bugs-Port-Deleting-A-Carried-Newborn-Stopped-The-Game) | A pet in its destructor was sent to its breed module. The port now calls the shared routines from the original executable. |
| [A family file with an empty child slot stopped the start](Petz-Pets-Bugs-Port-A-Family-File-With-An-Empty-Child-Slot-Stopped-The-Start) | A litter restored in part left fewer saved children than its count, and the reader took the tail for a child. |
| [Pet icons crossed the button edge](Petz-Pets-Bugs-Port-Adoption-Button-Icons) | Adoption Center pet icons carried a built-in inset that pushed them past the button edge. |
| [Imported bunnies and pigs could fail to come out of the Case](Petz-Pets-Bugs-Port-Imported-Breed-Path) | Imported bunnies and pigs could appear in the Case and then report a missing breed file on selection. |
| [An interaction between pets could stop the game](Petz-Pets-Bugs-Port-Peer-Action-Reset) | State 1 stopped at animation event 18 during a peer interaction. |
| [Phone certificates and the heart announcement could be cut off](Petz-Pets-Bugs-Port-Phone-Certificates) | The enlarged Adoption Pledge and heart announcement could clip inside the phone scrolling panel. |
| [Approaching the Tug Toy stopped the game](Petz-Pets-Bugs-Port-Tug-Toy-Mouth-Distance) | Measuring mouth distance to the Tug Toy hit an unrouted native path. |
