# World

[Documentation](Home) | [Petz 5](Petz)

Each playscene has its own props, hosts and activities. These pages describe how rooms, mini-games, the Mouse and other sprites interact with pets, toys and the playscene Editor.

| Page | Contents |
| --- | --- |
| [Extended rooms](Petz-World-Extended-Rooms) | Artwork, coordinates and collision rules for widescreen rooms. |
| [Arabia](Petz-World-Arabia) | The Arabia room: its objects, host and the rules the port reproduces. |
| [The Back Yard and AsianTemple](Petz-World-Back-Yard-And-Asian-Temple) | The Back Yard and AsianTemple rooms: their objects, day and night, weather and the behaviours the port reproduces. |
| [The Beach and South Seas](Petz-World-Beach-And-South-Seas) | The Beach and South Seas rooms: waves and what they deliver, the ship, temporary theme items and the hosts' gifts. |
| [The Case and the Door](Petz-World-Case-And-Door) | How the carrying Case and the pet Door select, accept and ignore presses, and the pet actions aimed at them. |
| [Fantasy Castle and the Haunted Mansion](Petz-World-Fantasy-Castle-And-Haunted-Mansion) | The Fantasy Castle and Haunted Mansion rooms: their objects, hosts, hourly gifts and species variants. |
| [Scene host characters](Petz-World-Hosts) | The host character of each room: construction, gifts, the About Host dialog and the casts the original code makes on a host. |
| [The Kitchen and the Family Room](Petz-World-Kitchen) | The Kitchen's cabinets and saved contents, containers and their child slots, and Family Room details. |
| [Mini-games](Petz-World-Mini-Games) | The rooms' mini-games (Scarab Crunch, Mr Knight, the Haunted Box, Mr Bonez and the obstacle course), their prizes and what happens with several pets out. |
| [The Mouse](Petz-World-Mouse) | The Mouse that lives in the mousehole: its update, states, targets, contact with pets and what the original code asks of it when a pet holds or throws it. |
| [The Playpen](Petz-World-Playpen) | Petz 4's empty room, brought back: its Go To row, its wallpapers, the Playpen Wallpaper group of General Options, the classic scroll bar and a stage the size of the page. |
| [The playscene Editor and custom playscenes](Petz-World-Playscene-Editor) | The original Editor as the port runs it: describing and saving a playscene, opening and leaving it, its objects, bitmaps and sounds, and playing in a custom playscene. |
| [Room contents and spawn inventory](Petz-World-Room-Contents) | What the original room code constructs in each room and what the port has checked. |
| [Restored rooms](Petz-World-Restored-Rooms) | The earlier game's rooms against Petz 5's, routine by routine: what is identical, what changed, the room data and prop art, and the profile each room needs, along with the earlier closets, Go To menu and transition scenes. |
| [Rooms in general](Petz-World-Rooms) | What every room answers to the engine, footprints, and small room-wide matters that do not belong to one room. |
| [The Salon and the clothes closet](Petz-World-Salon-And-Clothes-Closet) | The Salon room, its tools and shower, and the clothes closet: its list, wheel, search and how garments are put on a pet. |
| [Scene travel (Go To)](Petz-World-Scene-Travel) | How the game leaves one room and enters another: the Go To command, the teardown and construction order and the port's handling of room modules. |
| [Sprite bases: clocks, pillows and throwables](Petz-World-Sprite-Bases-Clocks-Pillows-And-Throwables) | Traced engine bases `Sprite_Cloc`, `Sprite_Pill`, `Sprite_Stic`, `Sprite_Hoop`, `Sprite_Dirt`, `Sprite_Toss` and `Sprite_WCan`, with the routine addresses for each behaviour. |
| [Sprite bases: grooming, bottles, seeds, mugs and creatures](Petz-World-Sprite-Bases-Grooming-Garden-And-Creatures) | Traced engine bases `Sprite_Brus`, `Sprite_Chew`, `Sprite_Spra`, `Sprite_Mist`, the seed base, `Sprite_HotC`, `Sprite_Crab` and `Sprite_Fthr`, with the routine addresses for each behaviour. |
| [Sprite bases: stools, balls, baskets, presents and food](Petz-World-Sprite-Bases-Holders-And-Food) | Traced engine bases `Sprite_Stol`, `Sprite_Ball`, `Sprite_Bask`, `Sprite_Pres`, `Sprite_Bowl`, `Sprite_Food`, `Sprite_Crum`, `Sprite_Milk` and `Sprite_Bone`, with the routine addresses for each behaviour. |
| [Sprite base: tug toys](Petz-World-Sprite-Tugs) | The traced engine base `Sprite_Tugs`: hold projection, the shared tugging update, two-point alignment, rotation toward the pet, the player's tug, and how a pet gathers, selects and acquires a toy to tug. |
| [Native sprite inventory](Petz-World-Sprites) | An inventory of the sprite classes of the original Petz 5 installation, made by reading its files as bytes: what the generated tables contain, how to reproduce them and what the evidence does and does not show. The traced engine bases are on the pages listed in the folder index. |
| [Toy families](Petz-World-Toy-Families) | Toys that share one class, family by family, and the earlier-game toys the port restores, with what each family needs from the port. |
| [Pets and toys](Petz-World-Toy-Interactions) | What happens between a pet and a toy outside the toy's own class: holes, scratching posts, chew toys, carrying, nosing a toy away, swatting, the sled and toy modules that register behaviours. |
| [Toy classes in the port](Petz-World-Toys-In-The-Port) | The port's implementation of individual toy classes: bowls, treat boxes, food, mugs, spray bottles, feeding toys, the Auto-Rolling Ball, the Music Box, the garden toys and the plush toys. |
| [Toy modules](Petz-World-Toys) | A native analysis of the original `.toy` modules: how a module is built, how toys are spawned at run time, garments, the reconstruction order, Cleanup slots, the toy soak and the limits of what was verified. |
| [Weather Effects](Petz-World-Weather) | Room choices, rare thunderstorms and fog, Wild West sandstorms and how rain and snow particles sleep between showers. |

## Bugs

For defects across all Petz 5 systems, see the [original-game bug index](Petz-Original-Game#bugs-of-the-original-game).

### Original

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

### Port

| Bug | Summary |
| --- | --- |
| [Pet missing after Case admission and Temple travel](Petz-World-Bugs-Port-Pet-Missing-After-Case-Admission-And-Temple-Travel) | Travel sent the pet back into the Case because the admission check counted a pet still waiting at the closed door. |
| [A press on the name tag of a pet that was out stopped the game](Petz-World-Bugs-Port-Case-Name-Tag-Press-Stopped-The-Game) | The Case input called two world services that were never written. |
| [Go To out of the Nursery after a birth stopped the game](Petz-World-Bugs-Port-Go-To-Out-Of-The-Nursery-Stopped-The-Game) | The previous-scene global was not ported, so MovePetz stopped the game. |
| [A crab's first walk stopped the game](Petz-World-Bugs-Port-Crabs-First-Walk-Stopped-The-Game) | The crab compared its Match table by object identity instead of by address. |
| [The Beach props were missing from the drop-target routing](Petz-World-Bugs-Port-Beach-Props-Missing-From-The-Drop-Target-Routing) | The Beach clouds, plane and wave had no drop-target route. |
| [Dropping the Treasure Chest stopped the game](Petz-World-Bugs-Port-Dropping-The-Treasure-Chest-Stopped-The-Game) | The ship's +1bc was not routed for the drop-target search. |
| [The widescreen ship jittered while leaving South Seas](Petz-World-Bugs-Port-Widescreen-Ship-Departure-Jitter) | Widescreen placement interpolated motion already contained in the changing native frames. |
| [Exiting a widescreen room tried to resize a destroyed window](Petz-World-Bugs-Port-Widescreen-Close-Retired-Window) | Widescreen disposal rebuilt the display after confirmed Exit had retired its window. |
| [A narrow window stopped the game every hour in the Haunted Mansion](Petz-World-Bugs-Port-Narrow-Window-Stopped-The-Haunted-Mansion-Every-Hour) | The mansion props' +34 was not routed for AlpoSprite physics. |
| [A press on the Haunted Mansion's clock stopped the game](Petz-World-Bugs-Port-Press-On-The-Mansion-Clock-Stopped-The-Game) | The mansion props' grab slots were not routed. |
| [Kitchen cabinet and window sounds used wrong output records](Petz-World-Bugs-Port-Kitchen-Sound-Calls-Used-Wrong-Records) | Two Kitchen sound calls got output records of the wrong place or size. |
| [A toy entering a container inside another container stopped the game](Petz-World-Bugs-Port-Toy-In-A-Nested-Container-Stopped-The-Game) | The parent FixRects call was routed only for a few classes. |
| [Leaving the room while the Bird Feeder hangs stopped the game](Petz-World-Bugs-Port-Leaving-The-Room-While-The-Feeder-Hangs-Stopped-The-Game) | Area exit did not answer the slots it asks of the feeder's birds. |
| [Pets in the Editor stopped the game](Petz-World-Bugs-Port-Pets-In-The-Editor-Stopped-The-Game) | The Editor Area's slots for pets were not routed. |
| [A second placement attempt of a new Editor object failed](Petz-World-Bugs-Port-A-Second-Placement-Attempt-Failed) | Each placement attempt took a fresh view of the Case link. |
| [Leaving a scene with a held toy stopped the game](Petz-World-Bugs-Port-Leaving-A-Scene-With-A-Held-Toy-Stopped-The-Game) | Pet Area exit did not run DetachSprites. |
| [Close stopped on the first live Snow Globe flake](Petz-World-Bugs-Port-Close-Stopped-On-A-Snow-Globe-Flake) | The flake's self-removal was treated as a bare return. |
| [Carrying the Cuckoo Clock stopped the game](Petz-World-Bugs-Port-Carrying-The-Cuckoo-Clock-Stopped-The-Game) | The Cuckoo Clock's hold point and drop had no routes. |
| [The browser checkpoint could read a freed Desert Tortoise](Petz-World-Bugs-Port-Checkpoint-Could-Read-A-Freed-Tortoise) | The Wild West's slot kept naming a destroyed Tortoise. |
| [The Surprise's lid and Bubble Maker kept stale rectangles](Petz-World-Bugs-Port-Surprise-Contents-Kept-Stale-Rectangles) | The present's SetRects got the caller's 0 after a move. |
| [The first butterfly in the Back Yard stopped the game](Petz-World-Bugs-Port-First-Butterfly-Stopped-The-Game) | The butterfly and flower checks went to a router without the Back Yard leaves. |
| [A butterfly at the end of its life was deleted at once](Petz-World-Bugs-Port-Butterfly-Deleted-At-Once) | The butterfly read the Shell's screen rectangle as a number. |
| [A walking crab past the left screen edge stopped the game](Petz-World-Bugs-Port-Crab-Past-The-Left-Edge-Stopped-The-Game) | A reused frame slot kept its pointer type when the crab stored a negative point. |
| [Snow decorations lost their metadata on a refresh](Petz-World-Bugs-Port-Snow-Decorations-Lost-Their-Metadata) | Decoration metadata was not kept across a refresh. |
| [Putting an item into a Kitchen cabinet stopped the game](Petz-World-Bugs-Port-Putting-An-Item-Into-A-Kitchen-Cabinet-Stopped-The-Game) | The cabinet had no route for the GetMoreRoom of a present or a Paint Can. |
| [A toy put into the fridge by hand stopped the game](Petz-World-Bugs-Port-Fridge-Drop-Sound-Stopped-The-Game) | The fridge's drop sound got a stand-in for its sound handle. |
| [A Paint Brush released over a Paint Can stopped the game](Petz-World-Bugs-Port-Paint-Brush-Over-A-Paint-Can-Stopped-The-Game) | The shared toy route lacked the +150 slot. |
| [A Coal Bag taken back out of a cabinet stopped the game](Petz-World-Bugs-Port-Coal-Bag-Out-Of-A-Cabinet-Stopped-The-Game) | The shared toy route lacked the cabinet's FixRects. |
| [Drawing recolored coal stopped the game](Petz-World-Bugs-Port-Colored-Coal-Drawing-Stopped-The-Game) | Private recolored filmstrips did not expose the sprite pointer array required by drawing. |
| [Restoring colored coal stopped initialization](Petz-World-Bugs-Port-Colored-Coal-Save-Initialization) | The initialization dispatcher omitted the inherited dirty callback used after restoring a color. |
| [A thrown Mouse stopped the game](Petz-World-Bugs-Port-A-Thrown-Mouse-Stopped-The-Game) | A falling Mouse's physics slot had no route. |
| [A pet taking a Mouse from the hand stopped the game](Petz-World-Bugs-Port-A-Pet-Taking-A-Mouse-From-The-Hand-Stopped-The-Game) | Scene membership did not run the Mouse's Removed and Added bodies. |
| [A Mouse asked whether it is a cat stopped the game](Petz-World-Bugs-Port-A-Mouse-Asked-Whether-It-Is-A-Cat-Stopped-The-Game) | The goal filters had no IsCat or IsDog answer for a MouseSprite. |
| [A Flowers toy outside the Family Room stopped the game](Petz-World-Bugs-Port-Flowers-Toy-Outside-The-Family-Room-Stopped-The-Game) | The flower's room query and butterfly cast were answered for a few rooms only. |
| [The Vacuum failed on a mouse holding a floor toy](Petz-World-Bugs-Port-Vacuum-Failed-On-A-Mouse-Holding-A-Toy) | Two routes for a mouse's Host and FixRects were missing. |
| [The Vacuum stopped the game when it reached a seed](Petz-World-Bugs-Port-Vacuum-Stopped-On-A-Seed) | The toy update router had no route for the seeds' +6c. |
| [Dropping a Catnip Plant outdoors stopped the game](Petz-World-Bugs-Port-Dropping-A-Catnip-Plant-Outdoors-Stopped-The-Game) | The toy dispatcher had no route for the plant's speed. |
| [A picture frame's basket check stopped the game](Petz-World-Bugs-Port-Picture-Frame-Basket-Check-Stopped-The-Game) | The picture frames' +240 had no route. |
| [Pet calls on the Enchanted Box, Haunted Box and cursor stopped the game](Petz-World-Bugs-Port-Pet-Calls-On-The-Boxes-And-The-Cursor-Stopped-The-Game) | The boxes and the cursor lacked the shared Alpo bodies pets read. |
| [The exit door's sound stopped the game now and then](Petz-World-Bugs-Port-Exit-Door-Sound-Stopped-The-Game) | A 16-byte record was reused for a 20-byte sound handle. |
| [A pet's footsteps in the Editor stopped the game](Petz-World-Bugs-Port-Pet-Footsteps-In-The-Editor-Stopped-The-Game) | The Editor's footprint letters were missing. |
| [A toy dropped while the obstacle course runs stopped the game](Petz-World-Bugs-Port-Toy-Dropped-During-The-Obstacle-Course-Stopped-The-Game) | The obstacle course did not answer the drop tests. |
| [The Adoption Center's butterfly could stop the game](Petz-World-Bugs-Port-Adoption-Center-Butterfly-Could-Stop-The-Game) | The butterfly's cast asked for a missing host service. |
| [Restored Adopt Now lettering was white](Petz-World-Bugs-Port-Restored-Adoption-Button-Caption-Color) | The translated caption did not retain the original yellow lettering. |
| [The Back Yard's arriving butterfly could stop the game](Petz-World-Bugs-Port-Back-Yard-Butterfly-Arrival-Could-Stop-The-Game) | The butterfly's cast asked for a missing host service. |
| [Cleanup with a Mouse holding a toy stopped the game](Petz-World-Bugs-Port-Cleanup-With-A-Mouse-Holding-A-Toy-Stopped-The-Game) | The removed sprite's +1c and +20 were answered only for live tables. |
| [A Paint Brush dropped on an empty cabinet cell stopped the game](Petz-World-Bugs-Port-Paint-Brush-On-An-Empty-Cabinet-Cell-Stopped-The-Game) | The toy update dispatcher lacked the Hosts' +68. |
| [A pet carrying the Haunted Box stopped the game](Petz-World-Bugs-Port-Carrying-The-Haunted-Box-Stopped-The-Game) | Held-sprite drawing and tugging accepted only listed kinds. |
| [Bumping a Christmas toy stopped the game](Petz-World-Bugs-Port-Bumping-A-Christmas-Toy-Stopped-The-Game) | The Christmas toys' +274 had no handler. |
| [Dropping a Christmas decoration stopped the game](Petz-World-Bugs-Port-Christmas-Decoration-Drop-Crash) | Tree ejection reached an unhandled inherited physics slot. |
| [A pet walking toward the Family Room scenery stopped the game](Petz-World-Bugs-Port-Pet-Walking-Toward-Family-Room-Scenery-Stopped-The-Game) | The locomotion dispatcher lacked the scenery's speed query. |
| [A Paint Brush put into a Wicker Basket stopped the game](Petz-World-Bugs-Port-Paint-Brush-Into-A-Wicker-Basket-Stopped-The-Game) | The Basket's inherited +68 had no dispatch. |
| [Releasing a toy in a custom playscene stopped the game](Petz-World-Bugs-Port-Releasing-A-Toy-In-A-Custom-Playscene-Stopped-The-Game) | The custom room's event-sound slot was not routed. |
| [The Editor opening a playscene with missing pictures stopped the game](Petz-World-Bugs-Port-Editor-Opening-A-Playscene-With-Missing-Pictures-Stopped-The-Game) | A synchronous task reached an asynchronous platform intent. |
| [A dog burying a toy on the Beach or in the Back Yard stopped the game](Petz-World-Bugs-Port-Dog-Burying-A-Toy-Outside-The-Family-Room-Stopped-The-Game) | The drop-target Host dispatch did not know the hole. |
| [A cat swatting the Bird Feeder stopped the game](Petz-World-Bugs-Port-Swatting-The-Bird-Feeder-Stopped-The-Game) | The toy update dispatcher lacked +274 for four classes. |
| [A painted cat picking up the Paint Brush stopped the game](Petz-World-Bugs-Port-Painted-Cat-Picking-Up-The-Paint-Brush-Stopped-The-Game) | The toy update dispatcher lacked +68 and +18c for breed tables. |
| [A butterfly choosing the cursor, a hole or the Enchanted Box stopped the game](Petz-World-Bugs-Port-Butterfly-Choosing-The-Cursor-A-Hole-Or-The-Enchanted-Box-Stopped-The-Game) | Butterfly targets lacked routes, and the hold point was misread. |
| [A toy asked whether it is a cat stopped the game](Petz-World-Bugs-Port-A-Toy-Asked-Whether-It-Is-A-Cat-Stopped-The-Game) | The fight filter's IsCat question had no answer for toys. |
| [A Sled dropped on the Coal Bag stopped the game](Petz-World-Bugs-Port-Sled-Dropped-On-The-Coal-Bag-Stopped-The-Game) | The toy dispatcher answered only +150 of the drop-test bytes. |
| [A riding Sled jumped to the opposite screen edge on every move](Petz-World-Bugs-Port-Riding-Sled-Jumped-To-The-Opposite-Edge) | The Sled read the Shell's screen rectangle by offsets. |
| [Circus machine background patches](Petz-World-Bugs-Port-Circus-Machine-Background-Patches) | Pump and dial frames carried old tent and floor pixels over the wider room painting. |
| [Saved Desktop scene stopped startup](Petz-World-Bugs-Port-Saved-Desktop-Scene-Stopped-Startup) | Restoring Desktop as the last scene could stop initialization before the first frame. |
| [A pet playing with a plush toy stops the game](Petz-World-Bugs-Port-Plush-Pet-Action-Routing) | Missing cat and dog action routes in plush behavior stopped the runtime. |
| [Wild West weather selector rejected sandstorms](Petz-World-Bugs-Port-Wild-West-Weather-Selector) | The Wild West weather selector rejected port sandstorms even though the room supports them. |
| [Hidden lair anchors fell inside widescreen rooms](Petz-World-Bugs-Port-Widescreen-Hidden-Lairs) | Invisible lair anchors placed beyond the Classic playfield fell inside wider rooms. |
| [Activity regions stayed inside the original room](Petz-World-Bugs-Port-Extended-Room-Activity-Regions-Stayed-Small) | Activities using native room regions stayed confined to the original room in widescreen. |
| [Pets walked out of view in cropped widescreen rooms](Petz-World-Bugs-Port-Widescreen-Pets-Walked-Out-Of-View) | In restored outdoor widescreen rooms, pets walked out of view and stayed offscreen. |
| [Items fell from widescreen ledges after room travel](Petz-World-Bugs-Port-Widescreen-Ledge-Items-Fell-After-Travel) | Items placed on added or extended Petz 4 ledges fell when revisiting the room. |
| [Visible joins in the wide Nursery](Petz-World-Bugs-Port-Wide-Nursery-Visible-Joins) | The widescreen Nursery mixed the original background with mismatched wallpaper grain and floor planks. |
| [The widescreen Nursery kept the Classic running area](Petz-World-Bugs-Port-Wide-Nursery-Running-Zone) | The Nursery showed a wider floor, but pets stayed within the original Classic centre. |
| [The widescreen Beach's left floor began at the umbrella's foot](Petz-World-Bugs-Port-Widescreen-Beach-Left-Floor) | The left extension of the restored Beach did not open its walkable sand past the umbrella foot. |
| [The floor ran up the walls in the widescreen Arabia room's added sides](Petz-World-Bugs-Port-Widescreen-Arabia-Wall-Floor) | Walkable floor geometry climbed up the added side walls in the widescreen restored Arabia room. |
| [The dishwasher's top was not a ledge in the widescreen restored Kitchen](Petz-World-Bugs-Port-Widescreen-Kitchen-Dishwasher-Top-No-Ledge) | The dishwasher top across the old left edge lacked ledge support in the widescreen restored Kitchen. |
| [Ants disappeared when their entry target was picked up](Petz-World-Bugs-Port-Back-Yard-Ants-Disappear-During-Entry) | Picking up the food attracting entering Back Yard ants made visible ants disappear immediately. |
| [Loading the Back Yard ant model stopped the game](Petz-World-Bugs-Port-Back-Yard-Ant-Loading-Task) | Entering the Back Yard before its ant model loaded could stop the game with an unknown save intent. |
| [Long toy animations could stop playback](Petz-World-Bugs-Port-Imported-Toy-Animation-Queue) | Imported toys with animation sequences longer than 256 frames could stop playback. |
| [Taking a toy from the Toy Closet stopped the game](Petz-World-Bugs-Port-Toy-Closet-Pickup-Stops-Runtime) | Taking a starter or ball-family toy from the restored Toy Closet hit an unhandled toy virtual. |
| [Mixed lighting during widescreen room changes](Petz-World-Bugs-Port-Widescreen-Room-Transitions) | Changing time or weather could leave a dark rectangle in the middle of a sunlit widescreen room. |
| [Widescreen rooms stayed in Classic size after a server update](Petz-World-Bugs-Port-Widescreen-Rooms-After-Server-Update) | Entering a widescreen room or changing its lighting during a server restart could leave the room in Classic size until toggled off and back on. |
| [Texture bands around widescreen room frames](Petz-World-Bugs-Port-Widescreen-Texture-Bands) | Restored widescreen rooms could show rectangular texture boundaries around the original frame. |
| [Darker carpet edges outlined the old frame in the widescreen Toy Closet](Petz-World-Bugs-Port-Widescreen-Toy-Closet-Frame-Outline) | A thin darker line in the carpet outlined the original frame in the widescreen Toy Closet. |
| [A brighter last row and first lawn column outlined the old frame in the widescreen Back Yard](Petz-World-Bugs-Port-Widescreen-Back-Yard-Frame-Outline) | A thin lighter line in the lawn outlined the original frame in the widescreen Back Yard. |
| [The widescreen Back Yard's fence dropped at the old right edge](Petz-World-Bugs-Port-Widescreen-Back-Yard-Fence-Step) | The fence right of the original rectangle stood lower than the fence at the old right edge. |
| [The widescreen Back Yard's posts and gap lines ran in steps](Petz-World-Bugs-Port-Widescreen-Back-Yard-Stepped-Fence-Lines) | Fence posts and dark picket gap lines stepped downward in both widescreen Back Yard wings. |
| [The far tree and the cut leaves ended in pasted shapes at the widescreen Back Yard's old right edge](Petz-World-Bugs-Port-Widescreen-Back-Yard-Right-Edge-Ends) | The far tree behind the fence ended in a sharp pasted shape just right of the original edge. |
| [Sky showed between trees and picket tops in the widescreen Back Yard](Petz-World-Bugs-Port-Widescreen-Back-Yard-Sky-Behind-Picket-Tops) | Thin strips of sky showed between the trees and picket tops on the far left. |
| [The first picket stepped at the widescreen Back Yard's old left edge](Petz-World-Bugs-Port-Widescreen-Back-Yard-First-Picket-Step) | The picket split by the original left edge stood four rows higher on the left side. |
| [The big tree's crown changed tone at the widescreen Back Yard's old left edge](Petz-World-Bugs-Port-Widescreen-Back-Yard-Crown-Tone) | The lower tree crown shifted tone vertically along the original left edge. |
| [The widescreen Back Yard's right wing repeated one picket top](Petz-World-Bugs-Port-Widescreen-Back-Yard-Repeated-Picket-Top) | All nine picket tops in the right wing repeated the same shape. |
| [The picket tops' outline had gaps in the widescreen Back Yard's wings](Petz-World-Bugs-Port-Widescreen-Back-Yard-Picket-Top-Outlines) | The dark outline along picket tops against the sky had gaps in both wings. |
| [A greyer last column outlined the old frame in the widescreen restored Kitchen](Petz-World-Bugs-Port-Widescreen-Kitchen-Frame-Outline) | A thin grey line ran down the floor and stove along the original right edge. |
| [The open fridge door ended at the old left edge in the widescreen restored Kitchen](Petz-World-Bugs-Port-Widescreen-Kitchen-Fridge-Door-Cut) | The open fridge door cut off vertically along the original left edge. |
| [The open fridge kept its daytime colours at night in the widescreen restored Kitchen](Petz-World-Bugs-Port-Widescreen-Kitchen-Fridge-Daylight-At-Night) | At night the open fridge appeared as a lighter daytime rectangle in the dark Kitchen. |
| [The open fridge door rose above the cabinet in the widescreen restored Kitchen](Petz-World-Bugs-Port-Widescreen-Kitchen-Fridge-Top-Profile) | The open fridge door had a tall rounded cap rising above the fixed cabinet rim. |
| [Small corner joins in the widescreen restored Kitchen fridge](Petz-World-Bugs-Port-Widescreen-Kitchen-Fridge-Corner-Joins) | The open fridge showed rough cap edges and a jagged notch along its upper rim. |
| [Daytime patches around the nighttime Kitchen taps](Petz-World-Bugs-Port-Widescreen-Kitchen-Moving-Fixture-Lighting) | Moving tap handles, water and open windows kept daytime sprite colors in the nighttime Kitchen. |
| [Detached pixels beside the restored Kitchen's open tap handles](Petz-World-Bugs-Port-Restored-Kitchen-Tap-Handle-Specks) | Open tap handles showed a detached gold pixel when the Kitchen window was also open. |
| [A darker strip of the last column marked the old right edge in the widescreen Beach](Petz-World-Bugs-Port-Widescreen-Beach-Frame-Outline) | A thin darker line marked the original right edge in the sunlit far dune. |
| [A darker first column outlined the old frame in the widescreen restored Gypsy Circus](Petz-World-Bugs-Port-Widescreen-Circus-Frame-Outline) | A thin darker line marked the original left edge down the tent and lit ground. |
| [Seams and repeated buildings in the widescreen Circus interior](Petz-World-Bugs-Port-Widescreen-Circus-Interior-Artwork) | Tent stripes, ground and buildings showed seams and repeats around the original Circus frame. |
| [The widescreen Gypsy Circus travel scene's sky was streaked and stepped at the old edges](Petz-World-Bugs-Port-Widescreen-Circus-Travel-Scene-Sky) | The night sky showed vertical streaks and brightness steps at the original left and right edges. |
| [A band below the old frame in the widescreen Gypsy Circus travel scene](Petz-World-Bugs-Port-Widescreen-Circus-Travel-Scene-Bottom-Band) | A visible band ran along the bottom edge of the original Circus travel rectangle. |
| [Visible frame edges in the widescreen Gypsy Circus travel scene](Petz-World-Bugs-Port-Widescreen-Circus-Travel-Scene-Frame-Outline) | The original 1024 by 768 rectangle edges remained visible inside the wider Gypsy Circus travel view. |
| [A darker first column and last row outlined the old frame in the widescreen South Seas Island](Petz-World-Bugs-Port-Widescreen-South-Seas-Frame-Outline) | Thin darker lines marked the original left and bottom edges across the sea and sand. |
| [Clipped stones and a palm seam in the widescreen South Seas Island](Petz-World-Bugs-Port-Widescreen-South-Seas-Clipped-Rocks-And-Palms) | Stones were clipped at the original side edges and palm foliage showed a straight break on the right. |
| [Water footprints appeared on dry sand in the wide South Seas room](Petz-World-Bugs-Port-Wide-South-Seas-Water-Steps) | Pets left water splashes on dry sand in the widescreen South Seas Island room. |
| [South Seas fell back to Classic when loading its wave](Petz-World-Bugs-Port-Widescreen-South-Seas-Wave-Resource-Fallback) | Restored Petz 4 South Seas could stay at Classic size when widescreen was enabled. |
| [The original frame remained visible in the widescreen South Seas Island travel scene](Petz-World-Bugs-Port-Widescreen-South-Seas-Travel-Scene-Frame-Outline) | The original 1024 by 768 rectangle edges remained visible inside the wider South Seas ocean. |
| [A darker line in the sky marked the old right edge of the widescreen Snow Scene](Petz-World-Bugs-Port-Widescreen-Snow-Scene-Sky-Line) | A short darker line appeared in the open sky along the original right edge. |
| [Seams and repeated terrain in the widescreen Snow room and intro](Petz-World-Bugs-Port-Widescreen-Snow-Artwork) | The restored Petz 4 Snow room and travel intro showed seams and repeated terrain around the original frame. |
| [A darker last row and first column outlined the old frame in the widescreen Arabia room](Petz-World-Bugs-Port-Widescreen-Arabia-Frame-Outline) | Thin dark lines marked the original bottom and left edges in the restored Arabia floor. |
| [A darker last row and first column outlined the old frame in the widescreen Arabia travel scene](Petz-World-Bugs-Port-Widescreen-Arabia-Travel-Scene-Frame-Outline) | Thin dark lines marked the original bottom and left edges in the Arabia travel scene. |
| [Blue speck beside the widescreen Family Room curtain](Petz-World-Bugs-Port-Widescreen-Family-Room-Curtain-Speck) | An isolated blue speck appeared on the wall beside the lower right corner of the curtain. |
| [Bright block beside the nighttime Family Room window latch](Petz-World-Bugs-Port-Widescreen-Family-Room-Night-Window-Glare) | The closed Family Room window showed a bright blue block beside its latch at night. |
| [Beach ambience starts at the old frame](Petz-World-Bugs-Port-Beach-Ambience-Starts-At-Old-Frame) | Beach clouds and planes spawned at the original picture edge inside the expanded widescreen sky. |
| [Restored Beach ambience kept daytime colours at night](Petz-World-Bugs-Port-Restored-Beach-Daytime-Fixtures-At-Night) | Moving clouds, planes and waves kept daytime colours against the nighttime restored Beach backdrop. |
| [Restored Wild West props kept daytime colours at night](Petz-World-Bugs-Port-Restored-Wild-West-Daytime-Props-At-Night) | The Wild West pump, trough, saloon doors and wanted poster kept daytime palettes at night. |
| [Plan 24 had no docking route for the Wild West trough](Petz-World-Bugs-Port-Wild-West-Trough-Drinking-Dock) | Plan 24 lacked the mouth offset calculation for pets approaching the Wild West trough. |
| [Case buttons overlap the skin frame](Petz-World-Bugs-Port-Case-Buttons-Overlap-Custom-Skin-Frame) | The upright Carrying Case placed a 108-pixel toolbar over a narrower custom skin opening. |
| [Pet paging arrows stay blue on a custom Case background](Petz-World-Bugs-Port-Case-Paging-Arrow-Colors) | Changing only the Case background left the pet paging arrows light blue. |
| [Custom Case colors obscure pet icons](Petz-World-Bugs-Port-Custom-Case-Colors-Obscure-Pet-Icons) | Choosing black text turned the pet icons beside names into black silhouettes. |
| [Repeated rain and snow in the Petz 4 Family Room window](Petz-World-Bugs-Port-Family-Window-Weather) | The Petz 5 weather strip spacing did not match the Petz 4 Family Room window rail. |
| [A weather change could leave the room dark on return](Petz-World-Bugs-Port-Interrupted-Weather-Fade) | Interrupting a Weather Effects fade could leave the room backdrop dark on return. |
| [Unlit Menorah candles flickered](Petz-World-Bugs-Port-Menorah-Flicker) | Hiding the two brightest Menorah flame colors left stray yellow flickering dots. |
| [Turning on a Petz 4 Kitchen tap drew a second handle](Petz-World-Bugs-Port-Restored-Kitchen-Tap-Placement) | The open Petz 4 Kitchen tap drew alongside the closed handle already painted on the backdrop. |
| [Pets could appear between parts of the Wild West pump](Petz-World-Bugs-Port-Restored-Wild-West-Pump-Draw-Order) | Walking pets could sort between the upper and lower parts of the Wild West pump. |
| [Wall decorations moved when changing room sizes](Petz-World-Bugs-Port-Wall-Items-On-Room-Switch) | Mounted wall items shifted onto curtains or wrong walls when switching between widescreen and Classic rooms. |
| [Leaving the widescreen Circus could stop the game](Petz-World-Bugs-Port-Widescreen-Circus-Fixture-Travel) | Leaving the widescreen Circus could stop the game while tearing down room fixtures. |
| [The Yarn Ball string was compressed or missing](Petz-World-Bugs-Port-Yarn-String) | The Yarn Ball strand used byte offsets for horizontal motion on a 3-byte-per-pixel surface. |
