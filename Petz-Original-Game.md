# Original game

[Documentation](Home) | [Petz 5](Petz)

Which quirks of the original Petz 5 does Reframed preserve? The notes cover those behaviours and PetzA features. The bug index below groups confirmed defects by the part of the game they affect.

| Page | Contents |
| --- | --- |
| [PetzA feature review](Petz-Original-Game-Petza-Features) | A review of PetzA's features from static evidence, overlaps with the port and candidates. |
| [Petz 5 quirks and hidden interactions](Petz-Original-Game-Quirks) | Surprising behaviour of the original found by reading its code: hidden breeds, adoption, family, everyday behaviour, petting, spraying, carrying and trick training. |
| [Petz 5 quirks: rooms, interface and mini-games](Petz-Original-Game-Quirks-World-And-Interface) | Surprising behaviour of the original across rooms, scene travel, the garden, General Options, Cleanup, the Help menu, the Salon, adopted files, photos, voice commands and mini-games. |

## Bugs of the original game

Each report links the evidence for a defect in the original game. For bugs corrected in Reframed, it also covers the following.

- The original bug, its trigger and supporting evidence.
- The changed behavior and why it corrects the bug.
- The affected code and regression tests.
- Any effect on gameplay or original `.pet`, `.dog` and `.cat` compatibility.

For defects identified in the original code, the report gives the evidence and any known decision about preserving or changing the behaviour.

The separate Oddballz implementation records its confirmed
[sound-start cache defect](Oddballz-Bugs-Original-Failed-Sound-Start-Writes-Past-The-Cache)
with its own source evidence and regression limits.

### Engine

| Bug | Summary |
| --- | --- |
| [Empty SurfaceMap construction leaks its temporary buffers](Petz-Engine-Bugs-Original-Empty-Surfacemap-Leaks-Its-Temporary-Buffers) | A SurfaceMap built without inputs loses its temporary buffers. |
| [Sprite compression reads beyond the last source pixel](Petz-Engine-Bugs-Original-Sprite-Compression-Reads-Past-The-Last-Pixel) | The sprite encoder reads one DWORD past an exactly sized bitmap. |
| [Bitmap fills use pixel width as bit depth](Petz-Engine-Bugs-Original-Bitmap-Fills-Use-Width-As-Bit-Depth) | The surface fill derives the bit depth from the rectangle's width. |
| [Circle drawing loses row padding on some surface widths](Petz-Engine-Bugs-Original-Circle-Drawing-Loses-Row-Padding) | Circle drawing drops row padding when converting a byte stride to whole pixels. |
| [Scaled bitmap rows disagree with their allocated stride](Petz-Engine-Bugs-Original-Scaled-Bitmap-Rows-Use-A-Wrong-Stride) | The scaler and the allocator disagree on the row stride of a scaled bitmap. |
| [XMemory line reading peeks past an unterminated final line](Petz-Engine-Bugs-Original-Xmemory-Line-Reading-Peeks-Past-The-End) | Reading an unterminated last line looks one byte past the allocation. |
| [Close confirmation can decrement the modal counter twice](Petz-Engine-Bugs-Original-Close-Confirmation-Decrements-The-Modal-Counter-Twice) | A confirmed close of another window can leave the modal counter at -1 and input blocked. |
| [Daily history evicts snapshots without freeing their storage](Petz-Engine-Bugs-Original-Daily-History-Leaks-Evicted-Snapshots) | The daily history drops its oldest snapshot without freeing it. |
| [The clock fails after 2038-01-19](Petz-Engine-Bugs-Original-The-Clock-Fails-After-2038) | 32-bit time makes every launch and clock repaint fault after 2038-01-19. |
| [Paint selection repeatedly tests the last paint region](Petz-Engine-Bugs-Original-Paint-Selection-Retests-The-Last-Region) | The paint-region search tests the last region again instead of the earlier ones. |
| [An endless pickup retry writes past a layered script buffer](Petz-Engine-Bugs-Original-Pickup-Retry-Overruns-A-Layered-Script-Buffer) | An endless pickup retry fills a layered script stack and writes past it. |
| [A saved age or fatness outside 0 to 100 shapes the pet without a limit](Petz-Engine-Bugs-Original-Age-Or-Fatness-Outside-0-To-100-Shapes-The-Pet) | An edited age or fatness outside 0 to 100 shapes the pet without a limit. |
| [A history sample in the future blocks that tag](Petz-Engine-Bugs-Original-Future-History-Sample-Blocks-Its-Tag) | A history sample moved past the clock blocks new samples of its tag. |
| [Missing adult cat sounds](Petz-Engine-Bugs-Original-Missing-Cat-Sounds) | Five breeds name missing or unreachable recordings. The port corrects the names, uses matching calls or looks up the named breed. |
| [Two dog breeds' sound lists name sounds that cannot be found](Petz-Engine-Bugs-Original-Sound-List-Rows-Name-Sounds-That-Cannot-Be-Found) | Seven rows of the Dachshund's and the Jack Russell's sound lists are silent in the original. Reframed corrects their names. |

### Interface

| Bug | Summary |
| --- | --- |
| [Closing Petz Photo leaks its camera icon bitmap](Petz-Interface-Bugs-Original-Petz-Photo-Leaks-Its-Camera-Icon) | Every Petz Photo dialog leaks its camera icon bitmap. |
| [Go To menus and More Scenes lists leak icon bitmaps](Petz-Interface-Bugs-Original-Go-To-Menus-Leak-Icon-Bitmaps) | The Go To menus and the More Scenes list lose their scene icon bitmaps in four paths. |
| [Paired pet portraits skip the first image column and leave stale pixels](Petz-Interface-Bugs-Original-Paired-Portraits-Skip-A-Column-And-Leave-Stale-Pixels) | Combining two portraits skips the first image column and leaves stale pixels. |
| [Every toy word made a pet fetch a shell (Petz 4 voice commands)](Petz-Interface-Bugs-Original-Every-Toy-Word-Fetches-A-Shell) | Petz 4 answers every toy word with a search for a shell. |
| [One loud sound made Petz 4 pets react to "a sound" forever](Petz-Interface-Bugs-Original-One-Loud-Sound-Is-Heard-Forever) | After one unrecognized sound, Petz 4 pets react to "a sound" on every update. |
| [Import From > Petz II crashes when a file cannot be opened](Petz-Interface-Bugs-Original-Import-From-Petz-Ii-Crashes-On-A-File-It-Cannot-Open) | The Petz II importer reads through a null file when a file cannot be opened. |
| [The next Postcards dialog uses a deleted picture](Petz-Interface-Bugs-Original-Postcards-Dialog-Uses-A-Deleted-Picture) | The next Postcards dialog converts the deleted picture of the last one. |
| [A wide photo is drawn outside the postcard](Petz-Interface-Bugs-Original-Wide-Photo-Drawn-Outside-The-Postcard) | A wide photo can be moved outside the postcard, and the original writes outside the bitmap. |
| [Weather Effects preference is restored at startup](Petz-Interface-Bugs-Original-Weather-Effects-Resets-At-Startup) | The saved Weather Effects option is never read back at start-up. |
| [Compressed Time resumes after switching late in the hour](Petz-Interface-Bugs-Original-Compressed-Time-Stops-When-Switched-Late-In-The-Hour) | A switch to Compressed Time late in the hour sets a deadline the minute never reaches. |
| [About Area leaks its icon bitmap on every paint](Petz-Interface-Bugs-Original-About-Area-Leaks-Its-Icon) | Every paint of About Area leaks its icon bitmap. |
| [A right-click menu leaves the right button "down"](Petz-Interface-Bugs-Original-Right-Click-Menu-Leaves-The-Button-Down) | The right button stays recorded as held after a right-click menu. |

### Pets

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

### World

| Bug | Summary |
| --- | --- |
| [Olives, popcorn and cotton candy can be taken only at the top of the box](Petz-World-Bugs-Original-Treats-Taken-Only-At-The-Top-Of-The-Box) | A press on the visible olives, popcorn or cotton candy lifts the box instead of taking a treat. |
| [Xmas Tree decorations lose recent changes during Cabinet retirement](Petz-World-Bugs-Original-Xmas-Tree-Decorations-Lost-On-Cabinet-Retirement) | A Tree retired by a Kitchen cabinet loses its recent decoration changes. |
| [Legacy Easter Basket shifts when restored](Petz-World-Bugs-Original-Easter-Basket-Shifts-When-Restored) | Every save and reload moves a resting Easter Basket one pixel right and ten down. |
| [Legacy Easter Basket descends when its Egg is taken](Petz-World-Bugs-Original-Easter-Basket-Descends-When-Its-Egg-Is-Taken) | Each refill after its Egg is taken moves the Easter Basket nine pixels down. |
| [Saved toy ID collisions lose keyed state and nested contents](Petz-World-Bugs-Original-Saved-Toy-Id-Collision-Loses-Keyed-State) | A restored toy whose ID is taken reads its saved options and nested contents under its new ID. |
| [Leaving the Kitchen can discard a stored toy's nested contents](Petz-World-Bugs-Original-Leaving-The-Kitchen-Discards-Nested-Contents) | A toy stored in a cabinet loses its nested contents, such as a Paint Can's Brush, when the Kitchen is left. |
| [Night Lights crash when a container owns them](Petz-World-Bugs-Original-Night-Lights-Crash-In-A-Container) | A Cat or Paw Night Light inside a Basket crashes the game through an unchecked cast. |
| [The Unicorn can enter a room without visible or clickable geometry](Petz-World-Bugs-Original-Unicorn-Enters-A-Room-Without-Geometry) | The Unicorn can enter the Fantasy Castle with a zero-size rectangle, invisible and unclickable. |
| [Deleting a Stool after moving it to Crib leaks its boundaries](Petz-World-Bugs-Original-Stool-Deleted-From-The-Crib-Leaks-Its-Boundaries) | A Stool deleted after a move to the Crib leaks its two boundaries. |
| [Outer Salon clothing thumbnails are visible but cannot be picked up](Petz-World-Bugs-Original-Outer-Closet-Thumbnails-Cannot-Be-Picked-Up) | The outer column's garments cannot be picked up at their visible centres. |
| [Returning an hourly Mansion gift to the Case leaves a freed pointer](Petz-World-Bugs-Original-Hourly-Mansion-Gift-Leaves-A-Freed-Pointer) | An hourly gift returned to the Case leaves a freed pointer in the room. |
| [A Yellow Flying Disk gift can be lost to a misspelled filename](Petz-World-Bugs-Original-Yellow-Flying-Disk-Lost-To-A-Misspelled-Name) | Prize and hourly lists name a "Yellow Flying Disc", so that toy is never made. |
| [An item in a Kitchen cabinet is drawn over the open door](Petz-World-Bugs-Original-Cabinet-Item-Drawn-Over-The-Open-Door) | An item stored beside a cabinet's open door is drawn over the door's edge. |
| [The Case takes a Hermit Crab it cannot show, and the game crashes](Petz-World-Bugs-Original-Case-Takes-A-Hermit-Crab-And-Crashes) | The Case accepts a Hermit Crab it cannot show, and pressing its row crashes the game. |
| [A Surprise lid left out of its present can never be put away](Petz-World-Bugs-Original-Surprise-Lid-Can-Never-Be-Put-Away) | A lid lifted out of its present is refused by the Case and stays in the room for good. |
| [A Bubble Maker taken out of its present can never be put away](Petz-World-Bugs-Original-Bubble-Maker-Can-Never-Be-Put-Away) | A Bubble Maker dragged out of its present stays in the room for good. |
| [The Music Box ignores the second press of a double-click](Petz-World-Bugs-Original-Music-Box-Ignores-A-Double-Click) | The second press of a double-click does not operate the Music Box's button. |
| [A loose Paint Brush is refused by the Toy Case](Petz-World-Bugs-Original-Loose-Paint-Brush-Refused-By-The-Case) | A loose Paint Brush is caseable but refused by the Case's last admission test. |
| [Saving a playscene leaks its serialized copy](Petz-World-Bugs-Original-Saving-A-Playscene-Leaks-Its-Copy) | Every save and every exit of the Editor loses a serialized buffer. |
| [The obstacle course leaks its ledges and its Gold Hoop](Petz-World-Bugs-Original-Obstacle-Course-Leaks-Ledges-And-Gold-Hoop) | The obstacle course removes its ledges and Gold Hoop without deleting them. |
| [Mr Bonez never shows the Yellow tile](Petz-World-Bugs-Original-Mr-Bonez-Never-Shows-The-Yellow-Tile) | Mr Bonez draws colours 0 to 4 only, so the Yellow tile never lights. |
| [Seed plants request animation groups missing from the original artwork](Petz-World-Bugs-Original-Seed-Plants-Request-Missing-Animation-Groups) | Seed plants ask for animation groups their artwork lacks, so those transitions are skipped. |
| [WatchSnowman rejects both coal and carrots](Petz-World-Bugs-Original-Watchsnowman-Rejects-Coal-And-Carrots) | The Snow Scene's WatchSnowman goal requires a target that is coal and carrot at once. |
| [WatchSnowman waits without a plan](Petz-World-Bugs-Original-Watchsnowman-Waits-Without-A-Plan) | After its approach the goal can be left with no plan and nothing that ends it. |
| [Kitchen windows leak their auxiliary handle filmstrips](Petz-World-Bugs-Original-Kitchen-Windows-Leak-Handle-Filmstrips) | Kitchen windows and tap handles leak two handle filmstrips at every visit. |
| [Area backdrop allocations survive scene reload and destruction](Petz-World-Bugs-Original-Area-Backdrops-Are-Never-Released) | A room's day, night and dusk backdrops are never released. |
| [Carrying Case destruction loses downloaded thumbnails](Petz-World-Bugs-Original-Case-Destruction-Loses-Its-Thumbnails) | The Case's destructor frees the thumbnail array but not the thumbnails. |
| [Removing an absent ledge corrupts the room list](Petz-World-Bugs-Original-Removing-An-Absent-Ledge-Corrupts-The-List) | Removing a ledge that is not in the room damages the ledge list. |
| [The cat dancer wire can write past the screen buffer](Petz-World-Bugs-Original-Cat-Dancer-Wire-Writes-Past-The-Buffer) | The Cat Dancer's wire can write up to 4 bytes past the stage bitmap. |
| [The Red Toy Car's saved horn is never read back](Petz-World-Bugs-Original-Red-Toy-Car-Horn-Never-Read-Back) | The Red Toy Car writes and reads its horn under different keys. |
| [Dogs do not dance to the Music Box](Petz-World-Bugs-Original-Dogs-Do-Not-Dance-To-The-Music-Box) | A dog's Music Box dance frames are in the Petz 3 format and fail to load. |
| [A Music Box keeps playing after its lid is shut or it is put away](Petz-World-Bugs-Original-Music-Box-Keeps-Playing-When-Shut) | A Music Box can replay another box's cached song and never stop it. |
| [An Enchanted Box keeps playing its jingle after it is shut or put away](Petz-World-Bugs-Original-Enchanted-Box-Keeps-Playing-When-Shut) | An Enchanted Box can replay another box's jingle and never stop it. |
| [The Editor's sound list leaks its selection buffer](Petz-World-Bugs-Original-Editor-Sound-List-Leaks-Its-Selection) | Every click in an Editor sound list leaks its selection buffer. |
| [The Editor's "Double-Click a sound to play!" plays nothing](Petz-World-Bugs-Original-Editor-Double-Click-Plays-Nothing) | A double-click on an Editor sound plays nothing. |
| [A press on the Case starts the mini-game behind it](Petz-World-Bugs-Original-Press-On-The-Case-Starts-The-Mini-Game) | A press on the Case starts the mini-game whose rectangle lies behind it. |
| [Three toys have incorrect red and blue descriptors](Petz-World-Bugs-Original-Three-Toys-Have-Red-And-Blue-Swapped) | Three toys carry the red colour value for blue art or the reverse. |
| [Silver Hoop is described as yellow](Petz-World-Bugs-Original-Silver-Hoop-Described-As-Yellow) | The Silver Hoop carries the Gold Hoop's yellow colour value. |
| [Green Carpet is described as blue](Petz-World-Bugs-Original-Green-Carpet-Described-As-Blue) | The Green Carpet carries the Blue Carpet's colour value. |
| [Scratching posts lack sharpening properties and approach geometry](Petz-World-Bugs-Original-Scratching-Posts-Lack-Sharpening-Properties) | The posts lack the sharpening property and an approach boundary. |
| [Wild West pump pushes passing pets down to its base](Petz-World-Bugs-Original-Wild-West-Pump-Pushes-Pets-Down) | The floor map under the pump pulls a passing pet down by up to 174 pixels. |
| [Desert Tortoise leaves stale pixels when changing direction](Petz-World-Bugs-Original-Desert-Tortoise-Leaves-Stale-Pixels) | A change of direction leaves pieces of the previous film on screen. |
| [Snow Scene selects an unrelated animation instead of sliding](Petz-World-Bugs-Original-Snow-Slide-Plays-An-Unrelated-Animation) | RunAndSlide passes a generic action as a species action, so the pet does not slide. |
| [Choosing a playscene in the Editor loses its flying sprites' pictures](Petz-World-Bugs-Original-Choosing-A-Playscene-Leaks-Flying-Sprite-Pictures) | Choosing a playscene in the Editor leaks its flying sprites' pictures. |
| [Saving over a playscene empties the place of the game window](Petz-World-Bugs-Original-Saving-Over-A-Playscene-Empties-The-Window-Place) | Saving over a playscene leaves the game window's saved place empty. |
| [The clothes closet scrolls into empty shelves](Petz-World-Bugs-Original-Clothes-Closet-Scrolls-Into-Empty-Shelves) | The closet scrolls past its garments into bare shelves. |
| [The South Seas ship jumps back while it waits](Petz-World-Bugs-Original-South-Seas-Ship-Jumps-Back-While-It-Waits) | The waiting ship restarts its turn from the first frame and jumps back. |
| [Arabia's host almost never brings a gem or a Scarab](Petz-World-Bugs-Original-Arabia-Host-Almost-Never-Brings-A-Gift) | Two 1-in-100 gates make the Arabia host's gem or Scarab practically never seen. |
| [A doubloon a host or a pet holds is drawn lying flat below it](Petz-World-Bugs-Original-Held-Doubloon-Drawn-Lying-Flat) | A held doubloon plays its dropped animation and lies flat below its holder. |
| [Entry doubloons and host-gifted jewels are invisible](Petz-World-Bugs-Original-Entry-Doubloons-And-Gifted-Jewels-Are-Invisible) | Entry doubloons have no resting group and gifted jewels never step their film. |
| [The Beach Ball only rolls one way](Petz-World-Bugs-Original-Beach-Ball-Only-Rolls-One-Way) | The direction clamp uses max, so the Beach Ball shows one rolling direction. |
| [The Parrot Plush never calms down](Petz-World-Bugs-Original-Parrot-Plush-Never-Calms-Down) | The Parrot Plush never resets its match count and keeps squawking. |
| [A pet that lets go of a spray bottle sprays it](Petz-World-Bugs-Original-A-Pet-That-Lets-Go-Of-A-Spray-Bottle-Sprays-It) | A bottle that a pet lets go of sprays, and the covered pets are punished. |
| [A pet in front of the suitcase stops the slider drag](Petz-World-Bugs-Original-Pet-In-Front-Of-The-Case-Stops-The-Slider-Drag) | A pet in front of the Case claims the click and ends a slider drag. |
| [The Haunted Box counts ghosts that never finish](Petz-World-Bugs-Original-Haunted-Box-Counts-Ghosts-That-Never-Finish) | Ghosts deleted with their scene stay counted, so the boxes stop sending ghosts. |
| [South Seas never buries its treasure](Petz-World-Bugs-Original-South-Seas-Never-Buries-Its-Treasure) | The dig test asks for region 0, which the South Seas never defines. |
| [Message bottles are placed by a height](Petz-World-Bugs-Original-Message-Bottles-Are-Placed-By-A-Height) | A message bottle's y coordinate is a height, so it lands at the left edge. |
| [A press on the Wild West pump handle also presses the Case behind it](Petz-World-Bugs-Original-Pump-Handle-Press-Also-Presses-The-Case) | The pump handle does not claim the pointer, so a press also reaches the Case. |
| [Butterflies teach pets about themselves](Petz-World-Bugs-Original-Butterflies-Teach-Pets-About-Themselves) | The butterfly's learning loop targets each pet itself. |
| [Toys held by the Case are destroyed](Petz-World-Bugs-Original-Cleanup-Destroys-Toys-Held-By-The-Case) | Cleanup deletes the toys resting on the Case without giving them a row. |
| [A hat off the pet always wears its dog version](Petz-World-Bugs-Original-Hat-Off-The-Pet-Shows-Its-Dog-Version) | A loose More garment always shows its dog version. |
| [The shower sound can start three times at once](Petz-World-Bugs-Original-Shower-Sound-Can-Start-Three-Times) | The Salon shower can start its sound three times in one update. |
| [Catch smokes outlive their scarab](Petz-World-Bugs-Original-Catch-Smokes-Outlive-Their-Scarab) | The last catch smokes stay in Arabia after Scarab Crunch ends. |
| [A late press changes your Mr Knight choice](Petz-World-Bugs-Original-Late-Press-Changes-The-Mr-Knight-Choice) | A press during the knight's reveal replaces the player's choice. |
