# Reframed documentation

These guides cover playing, hosting, and developing Reframed. The game notes cover how the original games work, which behaviors the ports reproduce, and where they differ. For downloads and the official game site, see the [project README](https://github.com/PetzReframed/Reframed/blob/main/README.md).

## Start here

- To run the games on your computer, start with [local setup](Setup-Assets-And-Running). For a public server, use the [Docker guide](Setup-Docker).
- For questions about an animal, baby, toy, or room, browse the [Petz Reframed](Petz), [Oddballz](Oddballz), or [Babyz](Babyz) notes.
- For saves, pictures, and other features the games share, see the [interface guides](Interface).
- If you're investigating an original Petz behavior, check the [known quirks](Petz-Original-Game-Quirks), [rooms and interface quirks](Petz-Original-Game-Quirks-World-And-Interface), and [original-game bugs](Petz-Original-Game#bugs-of-the-original-game).
- Contributors can start with the [architecture overview](Project-Architecture), [testing guide](Testing), and [roadmap](https://github.com/orgs/PetzReframed/projects/1).

Commands in these guides run from the root of the repository.

## All pages

### Petz Reframed

#### [Engine](Petz-Engine)

- [Primary action execution](Petz-Engine-Action-Execution)
- [Eyelids, eyes and irises](Petz-Engine-Eyelids)
- [Host services](Petz-Engine-Host-Services)
- [Layered and secondary actions](Petz-Engine-Layered-Actions)
- [Look targets, Fudgers and frame feedback](Petz-Engine-Look-Targets)
- [Native script playback](Petz-Engine-Native-Script-Playback)
- [Pet construction and start-up](Petz-Engine-Pet-Construction)
- [Random number streams](Petz-Engine-Randomness)
- [Raw frames and pose composition](Petz-Engine-Raw-Frames-And-Pose-Composition)
- [Rendering: balls, lines and colour](Petz-Engine-Rendering-Balls-Lines-And-Colour)
- [Rendering: size, rotation and anatomy](Petz-Engine-Rendering-Size-And-Anatomy)
- [Rendering and anatomy](Petz-Engine-Rendering)
- [Saving pets and the saved roster](Petz-Engine-Saving)
- [SCP execution and animation](Petz-Engine-Script-Runtime)
- [Native shell and actor updates](Petz-Engine-Shell-And-Actor-Updates)
- [Shutdown and teardown](Petz-Engine-Shutdown-And-Teardown)
- [Game stops found by soak runs](Petz-Engine-Soak-Findings)
- [Native start-up sequence](Petz-Engine-Startup)
- [Drawing surfaces and the main backing port](Petz-Engine-Surfaces)
- [Worker runtime and the pose drawing worker](Petz-Engine-Worker-Runtime)
- [Bugs](Petz-Engine#bugs)

#### [Pets](Petz-Pets)

- [Stock breed appearance](Petz-Pets-Breed-Appearance)
- [Adoption](Petz-Pets-Adoption)
- [Affinity Goals](Petz-Pets-Affinity)
- [Native behavior-trait values](Petz-Pets-Behavior-Traits)
- [Breeding, birth and litters](Petz-Pets-Breeding-And-Litters)
- [Carrying, calling and hand-feeding](Petz-Pets-Carrying-Calling-Feeding)
- [Cats eat fish from bowls](Petz-Pets-Cats-Eat-Fish)
- [Cats eat mice](Petz-Pets-Cats-Eat-Mice)
- [Cursor goals and reactions](Petz-Pets-Cursor-Goals)
- [Goals and goal selection](Petz-Pets-Goals)
- [Learning, preferences and willingness](Petz-Pets-Learning-And-Preferences)
- [Luring a mouse](Petz-Pets-Lure-Mouse)
- [More pets out](Petz-Pets-More-Pets-Out)
- [Neglect, running away and growing up](Petz-Pets-Neglect-And-Growing-Up)
- [Pets with each other](Petz-Pets-Peers)
- [Pet states](Petz-Pets-Pet-States)
- [Petting and the cursor](Petz-Pets-Petting-And-Cursor)
- [Pigs and bunnies](Petz-Pets-Pigs-And-Bunnies)
- [Plans](Petz-Pets-Plans)
- [Trick training](Petz-Pets-Trick-Training)
- [Tug, pickup and swat plans](Petz-Pets-Tug-Plans)
- [Bugs](Petz-Pets#bugs)

#### [World](Petz-World)

- [Arabia](Petz-World-Arabia)
- [The Back Yard and AsianTemple](Petz-World-Back-Yard-And-Asian-Temple)
- [The Beach and South Seas](Petz-World-Beach-And-South-Seas)
- [The Case and the Door](Petz-World-Case-And-Door)
- [Extended rooms](Petz-World-Extended-Rooms)
- [Fantasy Castle and the Haunted Mansion](Petz-World-Fantasy-Castle-And-Haunted-Mansion)
- [Scene host characters](Petz-World-Hosts)
- [The Kitchen and the Family Room](Petz-World-Kitchen)
- [Mini-games](Petz-World-Mini-Games)
- [The Mouse](Petz-World-Mouse)
- [The Playpen](Petz-World-Playpen)
- [The playscene Editor and custom playscenes](Petz-World-Playscene-Editor)
- [Room contents and spawn inventory](Petz-World-Room-Contents)
- [Restored rooms](Petz-World-Restored-Rooms)
- [Rooms in general](Petz-World-Rooms)
- [The Salon and the clothes closet](Petz-World-Salon-And-Clothes-Closet)
- [Scene travel (Go To)](Petz-World-Scene-Travel)
- [Sprite bases: clocks, pillows and throwables](Petz-World-Sprite-Bases-Clocks-Pillows-And-Throwables)
- [Sprite bases: grooming, bottles, seeds, mugs and creatures](Petz-World-Sprite-Bases-Grooming-Garden-And-Creatures)
- [Sprite bases: stools, balls, baskets, presents and food](Petz-World-Sprite-Bases-Holders-And-Food)
- [Sprite base: tug toys](Petz-World-Sprite-Tugs)
- [Native sprite inventory](Petz-World-Sprites)
- [Toy families](Petz-World-Toy-Families)
- [Pets and toys](Petz-World-Toy-Interactions)
- [Toy classes in the port](Petz-World-Toys-In-The-Port)
- [Toy modules](Petz-World-Toys)
- [Weather Effects](Petz-World-Weather)
- [Bugs](Petz-World#bugs)

#### [Formats](Petz-Formats)

- [Pet and breed files](Petz-Formats-Save-Formats)

#### [Interface](Petz-Interface)

- [AI Asset Editor](Petz-Interface-Asset-Editor)
- [Browser storage design](Petz-Interface-Browser-Storage-Design)
- [Browser pet storage](Petz-Interface-File-Storage)
- [The Help menu and Petz Profile](Petz-Interface-Help-And-Profile)
- [Menus and the pointer](Petz-Interface-Menus)
- [Mods catalog and resource packs](Petz-Interface-Mods)
- [Options windows](Petz-Interface-Options-Windows)
- [The pet editor (Tools > Basic Petz Editor)](Petz-Interface-Pet-Editor)
- [Petz Image Maker](Petz-Interface-Petz-Image)
- [Petz Photo, postcards and pictures](Petz-Interface-Petz-Photo)
- [Petz Player for websites](Petz-Interface-Petz-Player)
- [The pet picture renderer](Petz-Interface-Pet-Picture-Renderer)
- [Rehoming and sharing between players](Petz-Interface-Rehoming-And-Sharing)
- [The Scene menu](Petz-Interface-Scene-Menu)
- [The Tools menu and the Breed window](Petz-Interface-Tools-Menu)
- [Touch input and phone layout](Petz-Interface-Touch-And-Phone)
- [File > Import From](Petz-Interface-Import-From)
- [Intro pages](Petz-Interface-Intro-Pages)
- [Bugs](Petz-Interface#bugs)

#### [Performance](Petz-Performance)

- [Ballz drawing cost](Petz-Performance-Ballz-Drawing)
- [Crowded-room update-cost experiments](Petz-Performance-Crowded-Room-Experiments)
- [Helper-thread pet drawing](Petz-Performance-Helper-Thread-Drawing)
- [Memory](Petz-Performance-Memory)
- [Native record access](Petz-Performance-Native-Records)
- [Simulation rate and smooth presentation](Petz-Performance-Presentation)
- [Profiling and rejected optimisations](Petz-Performance-Profiling)
- [Release build](Petz-Performance-Release-Build)
- [Start-up time](Petz-Performance-Startup)
- [Update cost: the Case and refresh checkpoints](Petz-Performance-Update-Cost-Case)
- [Update cost: record reads, the memory layer, pose geometry and the tick](Petz-Performance-Update-Cost-Records-And-Memory)
- [Update cost: collection pauses, goal requests, the heap layer and worker sound](Petz-Performance-Update-Cost-Longest-Updates)
- [Update cost: poses, physics, scripts and sound](Petz-Performance-Update-Cost-Pets-And-Dispatch)
- [Update cost: scenes and weather](Petz-Performance-Update-Cost-Scenes-And-Weather)
- [WebAssembly pixel kernels](Petz-Performance-Wasm-Kernels)
- [Bugs](Petz-Performance#bugs)

#### [Original game](Petz-Original-Game)

- [PetzA feature review](Petz-Original-Game-Petza-Features)
- [Petz 5 quirks and hidden interactions](Petz-Original-Game-Quirks)
- [Petz 5 quirks: rooms, interface and mini-games](Petz-Original-Game-Quirks-World-And-Interface)

#### [Testing](Petz-Testing)

- [Adoption and pet file checks](Petz-Testing-Adoption-And-Pet-Files)
- [Breeding and family checks](Petz-Testing-Breeding-And-Family)
- [Cheat Options checks](Petz-Testing-Cheats)
- [Earlier-game toy checks](Petz-Testing-Earlier-Game-Toys)
- [Goal, plan and state checks](Petz-Testing-Goals-Plans-And-States)
- [Interface control checks](Petz-Testing-Interface-Controls)
- [Mini-game and host checks](Petz-Testing-Mini-Games-And-Hosts)
- [Mobile layout checks](Petz-Testing-Mobile-Layout)
- [Music Box and Mods checks](Petz-Testing-Music-Box-And-Mods)
- [Native component tests](Petz-Testing-Native-Components)
- [Options and window checks](Petz-Testing-Options-And-Windows)
- [Drawing performance checks](Petz-Testing-Performance-Drawing)
- [Checks of the update-cost passes](Petz-Testing-Performance-Update-Passes)
- [Performance checks](Petz-Testing-Performance)
- [Player and pet interaction checks](Petz-Testing-Pet-Interaction)
- [Checks of pets together](Petz-Testing-Pets-Together)
- [Petz Photo and picture checks](Petz-Testing-Petz-Photo)
- [Pig and bunny checks](Petz-Testing-Pigs-And-Bunnies)
- [Playscene Editor checks](Petz-Testing-Playscene-Editor)
- [Presentation and pose worker checks](Petz-Testing-Presentation)
- [Resource lifetime checks](Petz-Testing-Resource-Lifetime)
- [Back Yard and AsianTemple checks](Petz-Testing-Rooms-Back-Yard-And-Asian-Temple)
- [Beach, South Seas and Arabia checks](Petz-Testing-Rooms-Beach-South-Seas-And-Arabia)
- [Fantasy Castle and Haunted Mansion checks](Petz-Testing-Rooms-Castle-And-Haunted-Mansion)
- [Circus and Wild West checks](Petz-Testing-Rooms-Circus-And-Wild-West)
- [Room checks in general](Petz-Testing-Rooms-General)
- [Kitchen and Family Room checks](Petz-Testing-Rooms-Kitchen-And-Family-Room)
- [Playpen checks](Petz-Testing-Rooms-Playpen)
- [Snow Scene checks](Petz-Testing-Rooms-Snow-Scene)
- [Salon and clothing checks](Petz-Testing-Salon-And-Clothing)
- [Soaks and long sessions](Petz-Testing-Soaks-And-Long-Sessions)
- [Start-up and loading checks](Petz-Testing-Startup-And-Loading)
- [Touch input checks](Petz-Testing-Touch-Input)
- [Toy family checks](Petz-Testing-Toy-Families)
- [Toy checks](Petz-Testing-Toys)

### Oddballz

#### [Oddballz](Oddballz)

- [Oddballz: scope and assets](Oddballz-Scope-And-Assets)
- [Oddballz: formats and the bundle](Oddballz-Formats-And-Bundle)
- [Oddballz: the page and dialogs](Oddballz-Page-And-Dialogs)
- [Oddballz: storage, backups and File Manager](Oddballz-Storage)
- [Oddballz: the playpen and the creature](Oddballz-Playpen-And-Creature-Drawing)
- [Oddballz: hatching, hands and behaviour](Oddballz-Creature-Behaviour)
- [Oddballz: the camera and the Pop Box](Oddballz-Camera-And-Pop-Box)
- [Oddballz: sound](Oddballz-Sound)
- [Oddballz: several creatures out](Oddballz-Several-Creatures-Out)
- [Oddballz: state of the work and verification limits](Oddballz-Milestones-And-Limits)
- [Oddballz playpen cost](Oddballz-Playpen-Cost)
- [Bugs](Oddballz#bugs)

#### [Testing](Oddballz-Testing)

- [Oddballz: component checks](Oddballz-Testing-Components)
- [Oddballz: chooser and page checks](Oddballz-Testing-Page-And-Chooser)
- [Oddballz: several creatures checks](Oddballz-Testing-Several-Creatures)
- [Oddballz: tests](Oddballz-Testing-Tests)

### Babyz

#### [Babyz Reframed](Babyz)

- [Build the Babyz house](Babyz-Assets)
- [Action scheduling and autonomous play](Babyz-Autonomous-Play)
- [Clothing](Babyz-Clothing)
- [The dolls' models](Babyz-Doll-Models)
- [Feeding: high chairs, bottles, spoons and care fields](Babyz-Feeding)
- [Illness and the chicken pox](Babyz-Illness)
- [Kitchen furniture, food storage and high chairs](Babyz-Kitchen)
- [The baby drawn live](Babyz-Live-Drawing)
- [Locomotion, sitting, climbing and door travel](Babyz-Locomotion)
- [Nursery furnishings and interactions](Babyz-Nursery)
- [Photos and the Baby Book](Babyz-Photos-And-Baby-Book)
- [Poses and saves](Babyz-Poses-And-Saves)
- [Prepared Babyz pages and bundled media](Babyz-Prepared-Pages)
- [Room contents, closets and interaction points](Babyz-Rooms)
- [Save layout and `.baby` file fields](Babyz-Save-Layout)
- [Sleep and the Nursery's crib](Babyz-Sleep)
- [Songs and the Record Player](Babyz-Songs)
- [Browser storage, Back Up and Restore](Babyz-Storage)
- [Toys: the hand, the offer and the baby's play](Babyz-Toys)
- [Travel between the rooms](Babyz-Travel)
- [Voice recognition and the ViaVoice controls](Babyz-Voice-Recognition)
- [Bugs](Babyz#bugs)

#### [Testing](Babyz-Testing)

- [Authored browser checks](Babyz-Testing-Authored-Browser-Checks)

### Shared across games

#### [Interface](Interface)

- [Backup and restore](Interface-Backup-And-Restore)
- [File > File Manager](Interface-Local-Files)
- [The Music Box Jukebox](Interface-Music-Box-Jukebox)
- [The page around the game and its windows](Interface-Page-And-Windows)
- [File > Picture Gallery](Interface-Picture-Gallery)
- [Bugs](Interface#bugs)

#### [Formats](Formats)

- [Game assets as named files (`resources/petz/`)](Formats-Asset-Layout)
- [Converted formats: sprites, sounds and body animations](Formats-Converted-Formats)
- [JPEG XL pictures](Formats-Jpeg-Xl-Pictures)
- [Browser interface localization](Formats-Localization)
- [Bugs](Formats#bugs)

#### [Testing](Testing)

- [Test environment](Testing-Environment)
- [Backup and restore checks](Testing-Backup-And-Restore)
- [Crash and bug report checks](Testing-Crash-And-Bug-Reports)
- [Fixture migration](Testing-Fixture-Migration)
- [Game chooser checks](Testing-Game-Chooser)
- [Local Files checks](Testing-Local-Files)
- [Localization checks](Testing-Localization)
- [Picture and converted format checks](Testing-Pictures-And-Converted-Formats)

### Project-wide

#### [Project](Project)

- [Reframed](Project-Project-Overview)
- [Architecture and deployment](Project-Architecture)
- [Development roadmap](https://github.com/orgs/PetzReframed/projects/1)
- [Bugs and feature requests](https://github.com/PetzReframed/Reframed/issues)

#### [Set-up and deployment](Setup)

- [Running the game and managing assets](Setup-Assets-And-Running)
- [Environment names for local set-up](Setup-Environment)
- [Deployment settings](Setup-Deployment-Settings)
- [Deployment menus and routes](Setup-Deployment-Menus-And-Routes)
- [Docker deployment](Setup-Docker)
- [Game builds and Mods validation](Setup-Ci)
- [Browser dependencies](Setup-Browser-Dependencies)
- [The GitHub wiki](Setup-Wiki)
- [Bugs](Setup#bugs)

#### [Research](Research)

- [Reconstruction notes and references](Research-Reconstruction-Notes)
- [Source catalog](Research-References)
- [Research notes from anatomy and behavior workbooks](Research-Spreadsheets)
- [Anatomy, palette and interview research notes](Research-Visual-Notes)
