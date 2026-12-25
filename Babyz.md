# Babyz Reframed

[Documentation](Home)

PF.Magic released Babyz in 1999. Reframed brings all seven rooms of the house to the browser and to Windows, macOS and Linux desktop apps, with single, twin and imported `.baby` adoptions, group play for up to three babies, voice controls, records and Baby Books.

Open **Babyz Reframed** from the [game chooser](https://reframed.petzonline.party/games/), download a [desktop installer](https://github.com/PetzReframed/Reframed/releases), or [build the stock house locally](Babyz-Assets). The hosted house opens on the same start screen as Petz Reframed and Oddballz Reframed: press the Babyz icon button in the middle of the frame to load the rooms and start playing, or use the **File**, **Web** and **Help** menus beforehand to back up, restore or open the Picture Gallery.

To adopt a baby, open **Babyz > Manage Babyz...**, enter a name, choose a look and press **Save**. Choose [Go To](Babyz-Travel#go-to) or press the house on the [corner bar](Babyz-Travel#the-button-bar) to change rooms. Hold a toy out to the baby or drag the baby to a new spot. **Help > Babyz Help...** suggests things to try in the current room and shows each baby's card with current wants, likes and skills to practice next.

## Menus and controls

| Menu | What you can do |
| --- | --- |
| File | Open **File Manager...**, **Picture Gallery...** or **Baby Book...**. Back up the whole family, rooms and books, or [restore one adoption](Babyz-Storage#restore) or the whole house from a ZIP. [Bring in toys and food](Babyz-Storage#bring-toys-from-an-original-room) from the original game’s room and cabinet files. [Download one adoption](Babyz-Storage#download-an-adoption) as a Reframed `.babyz.json` file or save a copy of an imported `.baby` with its current care. In the desktop app, choose **Exit** to save and close. |
| Options | Open **General Options...** to set tips, sound, bubbles, photo saving and the toy chest, switch **Original Room Size**, or run **Clean Up Toyz...** to return loose toys in this room. In the desktop app, choose **Online Options…** or **Check for Updates** to manage updates. |
| Go To | Pick any of the seven rooms by name. Put down a baby or toy before leaving. |
| Babyz | Open **Manage Babyz...**, **Adoption Center...**, **Play Together...**, **Grandma's House...**, [Adopt with a Code...](Babyz-Storage#enter-a-code-in-the-stock-house) or [Import Baby...](Babyz-Storage#import-a-baby-into-the-house). Reopening the house or restoring a ZIP brings the group back together. |
| Voice Rec | Open **Speak to Baby...** to name a picture, teach with a toy, practice pronunciation or choose who to talk to without a microphone, or open **Voice Commands...** when the voice engine is available. |
| Web | Open Reframed, GitHub, Discord or **Choose Another Game**. |
| Help | Open **Babyz Help...** for room tips and baby progress, or read the **Babyz Guide**. |

Close a menu with Escape or click in the room. Open the [Baby Book](Babyz-Photos-And-Baby-Book) from the menu or with Ctrl+Z to view photos, edit captions, or import a bitmap or portrait from a `.baby` file.

## Desktop app

Babyz Reframed desktop builds are available for Windows x64, universal macOS and Debian/Ubuntu Linux (`Babyz-Reframed` installers on [GitHub Releases](https://github.com/PetzReframed/Reframed/releases), packaged by the [desktop workflow](Setup-Ci#desktop-installers)).

- The desktop app serves the verified stock house on loopback (`127.0.0.1`) inside its own WebView profile and keeps saves, settings, Baby Books and photos in that profile.
- Use **File → Back Up** and **File → Restore** to move a household between a web browser and the desktop app ([storage and backups](Babyz-Storage)).
- The app adds **File → Exit** (which saves before closing), **Options → Online Options…**, **Options → Check for Updates**, and a **Restart** button on the bar when a downloaded update is ready.
- In **Babyz on the Web**, external links open in your default browser and the **Choose another game** link is hidden.

## Around the house

- **Playroom**: Throw the Rubber Star Ball, shake the Rattle, drive the Red Toy Car with the arrow keys (or touch arrows), play the Floor Piano and Drum, stack blocks from the Block Bucket, pop bubbles from the Bubble Machine, and explore 19 stock toys in the toy closet.
- **Nursery**: Put a tired baby into the crib to sleep, spin the mobile, hang and customize the Red Picture Frame (right-click to choose an uncompressed 8-bit BMP), and take any of the five picture books off the bookshelf to read together.
- **Kitchen**: Open the refrigerator, freezer, microwave and cabinets, run the sink faucets, arrange the letter magnets, seat babies in the high chairs, feed them with a Milk Bottle or Spoon, and warm snacks in the microwave.
- **Clothes Closet**: Dress babies from the clothes, socks, bottom and Misc closets, wash them in the bathtub, change dirty diapers at the changing table and diaper pail, and take the Thermometer, Medicine Bottle, Brush, Rag, Towel or Rubber Ducky from the medicine cabinet.
- **Family Room**: Play the fifteen built-in records (or [your own MIDI songs](Babyz-Songs#adding-your-own-records)) on the Record Player, seat babies on the couch, light the fireplace and hang the Cuckoo Clock.
- **Back Yard**: Ride the dinosaur slide, pour from the Watering Can, plant Tulip, Daisy and Rose seeds to grow flowers, and watch for visiting butterflies and the bunny.
- **Attic**: Sit or nap on the White and Blue Pillows, find extra frames, seeds and the bowl of flowers in the storage closet, and pack toys into the [travelling toy chest](Babyz-Rooms#the-travelling-toy-chest) (Frog, Hippo or red Chest) to carry them between rooms.
- **Care and illness**: Babies grow hungry and tired during play, need clean diapers, can catch colds or chicken pox, and take doses from the Medicine Dropper when sick ([illness and medicine](Babyz-Illness)).

## Pages

| Page | Contents |
| --- | --- |
| [Build the Babyz house](Babyz-Assets) | Converting, verifying and rebuilding the tracked Babyz assets, serving the stock house in the chooser and running rebuilt-house checks. |
| [Prepared room and house pages](Babyz-Prepared-Pages) | Command-line tools for standalone room and house HTML files, private saved-baby builds, HTTP compression, page size and FLAC/WAV sound banks. |
| [Nursery resources, furnishings and toys](Babyz-Nursery) | Nursery inventory, filmstrips, crib toy host, first-entry placement, sound lists, prop behavior and ball/line/paint rasterization. |
| [Babyz rooms: contents, closets and interaction points](Babyz-Rooms) | Attic, Back Yard, Clothes Closet, Family Room and Playroom inventories, closets, travelling toy chests and saved room records. |
| [Kitchen furniture, food storage and high chairs](Babyz-Kitchen) | Kitchen doors, cabinets, food closet, microwave, sink, magnets, high chairs and food stains. |
| [Travel between the Babyz rooms](Babyz-Travel) | The corner button bar, House Navigation map, Go To, General Options, small-screen view, leaving and arriving, and Play Together across rooms. |
| [Baby poses, actions and saves](Babyz-Poses-And-Saves) | Pickup, landing, saved appearance sections, toy preferences, goal attitudes and adoption codes. |
| [Inside a Babyz save](Babyz-Save-Layout) | Binary layout of `.baby` files from header and care fields to appearance caches, word memory, development, illness and portraits. |
| [Baby action scheduling and autonomous play](Babyz-Autonomous-Play) | Update timing, script queue, goal selection, vocalizations, poop, crying, tickling, bubbles, music and playmate interactions. |
| [Locomotion](Babyz-Locomotion) | Development stages, standing practice, crawling, obstacle dodging, turning, wants, play weights and walking toward toys. |
| [Feeding: high chairs, bottles, spoons and care fields](Babyz-Feeding) | High chairs, bottles, spoons, snacks, food fights, fullness/energy drift and care-field serialization. |
| [Sleep and the Nursery's crib](Babyz-Sleep) | Putting babies to bed, falling asleep and waking, sleeping in the hand or on the floor, leaving a baby in the crib and the Intercom. |
| [Illness and the chicken pox](Babyz-Illness) | Fever, sickness, chicken pox spots, long-absence recovery and medicine doses. |
| [Toys: the hand, the offer and the baby's play](Babyz-Toys) | Carrying toys, offers and reaches, toy catalog behavior across every closet and room, and Clean Up Toyz. |
| [Clothing](Babyz-Clothing) | Dressing and undressing, changing table, diaper pail, bathtub, bubble suit and saved outfits. |
| [The dolls' models](Babyz-Doll-Models) | The six 3D doll models, version-14 skeleton and frame formats, comparison with Petz 5 and live browser drawing. |
| [The baby drawn live](Babyz-Live-Drawing) | Live browser rendering of the baby, faces, irises, eyelids, lashes, expression layers, saved appearances and tears. |
| [Babyz browser storage, Back Up and Restore](Babyz-Storage) | Browser and desktop WebView storage keys, household rosters, code adoptions, ZIP backups, Restore checks and module loading. |
| [Voice recognition and the ViaVoice controls](Babyz-Voice-Recognition) | Original ViaVoice integration, vocabulary lists, microphone button, Voice Rec menu, toy lessons, Say controls and Play Together addressing. |
| [Photos and the Baby Book](Babyz-Photos-And-Baby-Book) | Camera button, photo dialog, Picture Gallery, Baby Book window and File Manager imports and exports. |
| [Songs and the Record Player](Babyz-Songs) | Built-in CC0 MIDI arrangements, custom MIDI records, cabinet colors, Record Player controls and baby dance/listening reactions. |
| [Testing](Babyz-Testing) | Authored browser checks, rebuilt-house verification and local installation comparisons. |

Planned work and open investigations live on the [Reframed roadmap](https://github.com/orgs/PetzReframed/projects/1) and [Babyz issues](https://github.com/PetzReframed/Reframed/issues?q=is%3Aissue+is%3Aopen+Babyz+in%3Atitle).

## Bugs

### Original

| Bug | Summary |
| --- | --- |
| [A spoonful loses the flavor of its food](Babyz-Bugs-Original-A-Spoonful-Loses-The-Flavor-Of-Its-Food) | The bite empties the spoon before it reads the flavor it gives the Food Blob, so every spoonful counts as flavor 13. |
| [A closed house carries out its last choice](Babyz-Bugs-Original-A-Closed-House-Carries-Out-Its-Last-Choice) | A house closed before the count of a chosen room ran out moves the player there once it is opened again. |
| [A sleeping baby never takes its third sleep pose](Babyz-Bugs-Original-A-Sleeping-Baby-Never-Takes-Its-Third-Sleep-Pose) | Both draws that choose the sleep of action 576 test a percentage below 0, so a baby never sleeps in that pose. |
| [An offered big noisy toy never starts the music goal](Babyz-Bugs-Original-An-Offered-Big-Noisy-Toy-Never-Starts-The-Music-Goal) | The offer test reads a big toy's nice noisy adjective and drops the value, so it always picks goal 23 and never goal 22. |
| [A Floor Piano lifted by a key ignores the next press](Babyz-Bugs-Original-A-Floor-Piano-Lifted-By-A-Key-Ignores-The-Next-Press) | A press on its top edge plays the key under it and lifts it, and nothing stops the key, so after the drop the next press on that key plays nothing. |
| [The Beach Ball rolls through two of its eight rolling groups](Babyz-Bugs-Original-The-Beach-Ball-Rolls-Through-Two-Of-Its-Eight-Rolling-Groups) | Its update raises the heading's quarter to at least 3 where its table points at the smaller of the two, so it only shows `UsedG` and `UsedH`, and nothing while it rolls straight left. |
| [A pillow from the closet stays on its hanging frame](Babyz-Bugs-Original-A-Pillow-From-The-Closet-Stays-On-Its-Hanging-Frame) | A pillow taken out of the Attic's storage closet clears the byte its release needs for its dropped and resting frames, and nothing sets it again, so after the release it keeps the last frame it showed in the hand. |
| [A bouncing block rolls only left or right](Babyz-Bugs-Original-A-Bouncing-Block-Rolls-Only-Left-Or-Right) | A block's bounce tests its heading for four rolls, and its second test takes every heading the first leaves, so the forward and backward rolls never play. |
| [The Red Toy Car forgets its beep](Babyz-Bugs-Original-The-Red-Toy-Car-Forgets-Its-Beep) | The car saves the beep it drew under one key and reads it back under another, so a car loaded again draws a new beep. |
| [Two Planted groups of the first variety are misnamed](Babyz-Bugs-Original-Two-Planted-Groups-Of-The-First-Variety-Are-Misnamed) | The table of a plant's resting groups names `PlantedDE` and `PlantedDF` where the seeds' filmstrips hold `PlantedAE` and `PlantedAF`, so a plant of the first variety at its two earliest stages asks for groups that do not exist. |
| [The photo limit warning names one photo too many](Babyz-Bugs-Original-The-Photo-Limit-Warning-Names-One-Photo-Too-Many) | Auto Save keeps 256 photos by default, and its warning says that no more than 257 can be saved. |
| [Insert Page and Move Page turn the book back to its cover](Babyz-Bugs-Original-Insert-Page-And-Move-Page-Turn-The-Book-Back-To-Its-Cover) | After inserting or moving a page, the Baby Book shows its cover instead of that page. |
| [An empty caption reads back an older caption](Babyz-Bugs-Original-An-Empty-Caption-Reads-Back-An-Older-Caption) | A Baby Book page whose caption was emptied shows the caption that the same page of another book held when that book was opened before. |
| [The Red Sunglasses' sound list has the Black Sunglasses' name](Babyz-Bugs-Original-The-Red-Sunglasses-Sound-List-Has-The-Black-Sunglasses-Name) | The garment asks for `Sounds_Clot_GlassesSun_Red.txt`, but its module holds the list as `SOUNDS_CLOT_GLASSESSUN_BLACK`, so the game finds no sound list for it. |
| [A drama variable forgets its second oldest occurrence](Babyz-Bugs-Original-A-Drama-Variable-Forgets-Its-Second-Oldest-Occurrence) | Once its oldest frame is too old to count, a new occurrence overwrites the second oldest and keeps the old one, so the variable can count one occurrence too few. |
| [A new cry keeps the tears of the last one](Babyz-Bugs-Original-A-New-Cry-Keeps-The-Tears-Of-The-Last-One) | A cry that starts clears the tears' level and not their balls, so tears that were drying stay until the new cry's have welled up and dried. |
| [An idle baby crawls out of view before it turns back](Babyz-Bugs-Original-An-Idle-Baby-Crawls-Out-Of-View-Before-It-Turns-Back) | The rule that turns a crawling baby back into the room acts only once at most 10 pixels of its rectangle are left in the room, and in two cases it lets the baby crawl on first. |
| [A glance at a toy does not end](Babyz-Bugs-Original-A-Glance-At-A-Toy-Does-Not-End) | A baby that glances at a toy goes on looking at it after the glance is over, because the end takes the toy that it still follows for a new interest. |
| [A new emotion erases the one before it](Babyz-Bugs-Original-A-New-Emotion-Erases-The-One-Before-It) | A baby that cries or laughs for a moment does not go back to what it felt before, because the loop that should move the older emotions down the list never runs. |
| [Standing practice at stage six](Babyz-Bugs-Original-Standing-Practice-At-Stage-Six) | A baby can keep balancing without reaching the fall that ends practice. The house lets another goal take over. |
| [The crawl meets fewer toys after a pillow or the Floor Piano](Babyz-Bugs-Original-The-Crawl-Meets-Fewer-Toys-After-A-Pillow-Or-The-Floor-Piano) | The collisions cut the box of the paws to its lowest 25 rows for a pillow or the Floor Piano and keep the cut for every toy after it in the same update. The pages keep this. |
| [A butterfly at a shut window never leaves](Babyz-Bugs-Original-A-Butterfly-At-A-Shut-Window-Never-Leaves) | A butterfly that comes to a shut window never rests on its sill, and only a resting butterfly leaves, so it flutters outside the window for good, though its update ends its life there one time in ten. The pages keep this. |
| [The Flowers never call butterflies of their own](Babyz-Bugs-Original-The-Flowers-Never-Call-Butterflies-Of-Their-Own) | The bowl's update calls butterflies out of doors only below level 2, and its constructor sets level 2, which nothing lowers for the Flowers. |
| [The Flowers' bowl never shows its dropped, resting or used frames](Babyz-Bugs-Original-The-Flowers-Bowl-Never-Shows-Its-Dropped-Resting-Or-Used-Frames) | The bowl's grab, release, rest and use name groups without a letter, which its filmstrip does not hold, so only its update's `GrabbedA` shows, in the hand, and the bowl keeps the frame it showed last wherever it lies. |
| [Quick presses on the fireplace switch queue the fire's frames without limit](Babyz-Bugs-Original-Quick-Presses-On-The-Fireplace-Switch-Queue-The-Fires-Frames-Without-Limit) | Every press adds the fire's lighting or going out after the frames it still has to show, so quick presses leave the fire lighting and going out after the last press, and nothing keeps the queue within its 256 entries. The pages keep the delay. |
| [The goal for the distant dog's barks never runs](Babyz-Bugs-Original-The-Goal-For-The-Distant-Dogs-Barks-Never-Runs) | The Back Yard registers a goal for the dog that barks far away, but its filter answers no event and its action does nothing, so the barks turn a baby's head, and only the cry and the poop answer them. |
| [Confirming the General Options turns the area sounds off](Babyz-Bugs-Original-Confirming-The-General-Options-Turns-The-Area-Sounds-Off) | The original dialog saves a missing checkbox as off. This silences the Back Yard, the Kitchen compressor and the taps. |
| [A dose of medicine never ends the suckle](Babyz-Bugs-Original-A-Dose-Of-Medicine-Never-Ends-The-Suckle) | The suckle ends by itself only when the medicine reaches 100, and the one dose of a dropper, given only at 50 or less, leaves it at 75 at most, so the suckle plan fails after every dose. |
| [A spoken word could lose a syllable](Babyz-Bugs-Original-Silent-Syllables) | Seven syllable names in the stock speech lists have no matching WAV in any of the five sound libraries. |
| [The medicine tip and the Kitchen's High Chair](Babyz-Bugs-Original-The-Medicine-Tip-Names-The-High-Chair-Where-No-Dropper-Comes) | Rules out the claim that the medicine tip names an unreachable room, while leaving live completion in the original game unverified. |

### Port

| Bug | Summary |
| --- | --- |
| [Changing playmates stopped a crying baby](Babyz-Bugs-Port-Group-Crying-And-Hiccups) | Continuing babies keep an active cry, tears, soothing, recent touches and hiccups when the group changes. |
| [Changing playmates moved babies off the couch, changing table, bath and pillows](Babyz-Bugs-Port-Group-Seats-Bath-And-Bubble-Suit) | Continuing babies keep an occupied couch cushion, changing table, bath or awake pillow sit, along with the bath's bubble suit in the Clothes Closet. |
| [Room restore could duplicate a moved Milk Bottle or a held utensil](Babyz-Bugs-Port-Moved-Bottles-And-Held-Copies-On-Restore) | Restore checks moved bottles and held or falling copies before importing room placements. |
| [An open Baby Book could overwrite newer pages and captions](Babyz-Bugs-Port-Open-Book-Edits) | The book checks for newer changes before saving a page or replacing an import. |
| [Removing a Baby Book page could erase a photo still in use](Babyz-Bugs-Port-Book-Snapshot-Deletion) | Shared photos remain in the gallery when a page changes. |
| [The Red Toy Car passed through utensils, food and records](Babyz-Bugs-Port-Car-Food-Record-Collisions) | A collision can push a loose Spoon or stop the car at a jar or record. |
| [Babies overlooked loose feeding objects](Babyz-Bugs-Port-Loose-Feeding-Objects) | Babies can notice bottles, Spoons and containers and learn their names. |
| [Dragging outside the room could lose the baby](Babyz-Bugs-Port-Pickup-Room-Bounds) | A held baby follows the original room limits, including when the browser interrupts a drag. |
| [Restoring rooms could discard pending care](Babyz-Bugs-Port-Zip-Pending-Care) | A restore keeps pending changes for babies staying in the house. |
| [A backup could count playtime as time away](Babyz-Bugs-Port-Zip-Visit-Time) | Back Up dates the copies of babies in play at the time of the backup. |
| [Records returned to the cabinet on reload](Babyz-Bugs-Port-Records-On-Reload) | Records stay where they were left, without starting music on their own. |
| [The crib glide used the wrong clock](Babyz-Bugs-Port-Crib-Clock) | The glide follows the baby's updates across pickups and room changes. |
| [A download could lose new chicken pox spots](Babyz-Bugs-Port-Download-New-Spots) | Downloads carry new spot patterns when the imported baby has matching stock appearance data and empty spot lists. |
| [The stock baby missed landings at a book or instrument](Babyz-Bugs-Port-Hidden-Landing-Point) | The stock form now keeps the invisible point used to line up with the toy. |
| [Flowers could not travel in the Toy Chest](Babyz-Bugs-Port-Flowers-Could-Not-Travel) | Carry the bowl from the Attic to the Back Yard to attract butterflies. |
| [The Medicine Bottle could not travel](Babyz-Bugs-Port-Medicine-Bottle-Travel) | Use the Toy Chest to take medicine to another room and fill the dropper there. |
| [Newborns picked unfamiliar toys without investigating them](Babyz-Bugs-Port-Idle-Play-And-Toy-Familiarity) | Babies notice new toys on the floor before choosing them in ordinary idle play. |
| [The Block Bucket and loose blocks stayed in the Playroom](Babyz-Bugs-Port-Block-Bucket-Travel) | Carry both in the Toy Chest and build towers in other rooms. |
| [Babies landed on top of each other at a picture book](Babyz-Bugs-Port-Shared-Book-Landing) | A new reader tries nearby seats if a playmate is already at the book. |
| [A download could miss new toys after a baby developed preferences](Babyz-Bugs-Port-Download-Toy-Preferences) | An imported baby can keep introductions alongside earlier likes and dislikes. |
| [Imported dolls could start outside the room](Babyz-Bugs-Port-Imported-Dolls-Could-Start-Outside-The-Room) | The first pose stays within reach at the edges of the room. |
| [A correction during a lesson could make the baby cry](Babyz-Bugs-Port-Teaching-Corrections-Counted-As-Scolding) | During a toy lesson, Yes and No correct pronunciation without a second reaction. |
| [The Record Player was fixed in the background](Babyz-Bugs-Port-Fixed-Record-Player) | Carry it in the Family Room with a song playing and the disc and needle still attached. |
| [Imported babies lost their painted markings](Babyz-Bugs-Port-Saved-Paint) | Keep supported paint and all seventeen spots in drawing order. |
| [Tickles went unnoticed from the crib or couch](Babyz-Bugs-Port-Tickle-By-The-Crib) | An awake baby can look and call without getting up. |
| [Take snacks to another room](Babyz-Bugs-Port-Snacks-In-The-Chest) | The chest carries the box and jar. Snacks come out where the container is. |
| [Hair edits disappeared on import](Babyz-Bugs-Port-Saved-Hair) | The house uses saved details for visible strands that match the baby's stock form. |
| [The Milk Bottle could not travel](Babyz-Bugs-Port-Milk-Bottle-Travel) | Take a bottle from the Kitchen or Nursery to feed a baby in another room. |
| [A toy lesson could scold another baby](Babyz-Bugs-Port-Toy-Lesson-Address) | The first baby to take a reply in a lesson listens for the next word. |
| [Distractions during standing practice](Babyz-Bugs-Port-Distractions-During-Standing-Practice) | Babies can call for help without interrupting the exercise with automatic chatter. |
| [A baby missed the player's voice during care](Babyz-Bugs-Port-Voices-During-Care) | Praise, soothing words and corrections reach babies on the couch, changing table, slide and sleeping on the floor. |
| [Switching babies counted play as time away](Babyz-Bugs-Port-Switch-Quiet-Visit) | The house records the end of a visit for the selected baby and playmates. |
| [A downloaded baby could be missing the diaper worn on arrival](Babyz-Bugs-Port-Download-Arrival-Outfit) | Downloads use the outfit worn by the active baby or a visiting playmate. |
| [Food containers stayed in the Kitchen](Babyz-Bugs-Port-Food-Container-Travel) | Carry any of the six jars and bowls in the chest and refill a Spoon in another room. |
| [Saved colors disappeared on import](Babyz-Bugs-Port-Saved-Colors) | Imported babies keep individual ball colors, painted group colors and upper eyelids. |
| [Pictures and clocks fell off clear walls](Babyz-Bugs-Port-Missing-Wall-Regions) | Frames and clocks can hang in all five rooms with original wall regions, including after a chest trip. |
| [Favorite toys ignored the baby's personality](Babyz-Bugs-Port-A-Babys-Favorite-Ignored-Familiar-Toys) | A baby can ask for a familiar favorite and be comforted by the same toy. |
| [A baby with a partial word list could miss a toy's name](Babyz-Bugs-Port-Partial-Word-Memory) | Babies can learn missing pronunciations from the objects they use. |
| [An imported baby could lose its stock appearance without a code](Babyz-Bugs-Port-Missing-Adoption-Form) | A matching pair of saved forms supplies a missing adoption code's appearance. |
| [A familiar toy went unnoticed](Babyz-Bugs-Port-Familiar-Toy-Glances) | Babies can respond to familiar toys before speaking and search for the one they want while crying. |
| [Changing playmates delayed the fifth minute](Babyz-Bugs-Port-Play-Minute-On-Switch) | Changing the group keeps the current minute running in the same tab. |
| [Changing rooms could delay a baby's next skill](Babyz-Bugs-Port-Time-Out-On-Arrival) | Time entering a room counts toward the fifth minute of play. |
| [Floor sitting always played the first script](Babyz-Bugs-Port-Floor-Sitting-Played-One-Script) | Babbling, looking around and landing can lead to either sitting motion. |
| [A downloaded baby could forget a playmate](Babyz-Bugs-Port-Playmate-Transfer) | Meetings and hits follow a baby between houses when the other baby has a unique identity. |
| [Play toys fell through the high chair tray](Babyz-Bugs-Port-High-Chair-Play-Toys) | Set toys on either tray and let the baby reach for the smaller ones. |
| [A second snack went unnoticed](Babyz-Bugs-Port-Another-Bite-On-The-Floor) | A baby on the floor can take a second bite from the hand while it is still eating. |
| [Toys fell through the Nursery crib](Babyz-Bugs-Port-Crib-Play-Toys) | Place a toy behind the bars, pick it back up or leave it there until next time. |
| [Babies stayed rigid while drinking](Babyz-Bugs-Port-Floor-Suckle-Torso) | Babies turn toward the hand holding a bottle or medicine dropper. Their arms and head follow the turn. |
| [Lifting a baby out of the bath left the water silent](Babyz-Bugs-Port-Lifting-A-Baby-Out-Of-The-Bath) | The water moves and makes a sound as the baby leaves the tub. |
| [Watching a toy in the hand](Babyz-Bugs-Port-Watching-A-Toy-In-The-Hand) | Babies can learn to recognize an unfamiliar toy while the player holds it near the floor. |
| [Babies reached past an offered toy](Babyz-Bugs-Port-Reach-Arm) | A baby can turn its arm from the shoulder to meet a moving toy while looking toward the hand. |
| [Animation choices changed the next decision](Babyz-Bugs-Port-Script-Choices) | Babies draw script variants from their own repeating tables. |
| [Picked flowers stayed in the Back Yard](Babyz-Bugs-Port-Picked-Flowers-In-The-Toy-Chest) | The chest, tray and crib treated a picked flower as a loose seed. |
| [Bubbles left in another room stopped new bubbles](Babyz-Bugs-Port-Hidden-Room-Bubbles) | At most four bubbles wait in the room you leave, freeing space for bubbles in other rooms. |
| [A seated baby could not invite a playmate over](Babyz-Bugs-Port-Visiting-A-Crib) | A visitor can approach an awake baby in the crib, on the couch or on the changing table. |
| [Kitchen shelves refused toys from the Toy Chest](Babyz-Bugs-Port-Visiting-Toys-On-Kitchen-Shelves) | Store a visiting toy on a free shelf and take back the same copy. |
| [Babies overlooked feeding tools when choosing a gift](Babyz-Bugs-Port-Kitchen-Gifts) | A loose Spoon or Milk Bottle can be gathered, offered or thrown to another baby. |
| [Meals changed an imported baby's shape incorrectly](Babyz-Bugs-Port-Saved-Body-Size) | Matching saved body adjustments apply to drawings, pickup areas and new portraits. |
| [Changing layouts hid moved toys](Babyz-Bugs-Port-First-Fill-Toys-Between-Layouts) | Toys moved from a larger room keep their saved places in the smaller house. |
| [Tickling interrupted Drum and Floor Piano practice](Babyz-Bugs-Port-Tickling-An-Instrumentalist) | A stroke over a musician's upper body leaves the instrument in play. A clapping baby can still be tickled. |
| [A house transfer marked its baby as unadopted](Babyz-Bugs-Port-Adoption-Transfer-Flag) | New single and twin transfers carry the adopted flag through the original header checksum. |
| [A learner missed a toy held by a playmate](Babyz-Bugs-Port-Learning-From-A-Playmate) | Teach with an object another baby is holding without taking it away. |
| [A record in another room kept its slot empty](Babyz-Bugs-Port-Record-Cabinet-Travel) | Leave a song in another room and the Family Room cabinet offers a new copy. |
| [A book unpacked elsewhere kept the Nursery shelf empty](Babyz-Bugs-Port-Book-Shelf-Travel) | A book in the Toy Chest travels with you. Leave it in another room to take a second copy. |
| [Stroking a baby on the floor could not interrupt a nap](Babyz-Bugs-Port-Waking-A-Baby-On-The-Floor) | A stroke can tickle a baby awake on the floor. The crib still protects a sleeping baby. |
| [Tickling after helping a baby](Babyz-Bugs-Port-Tickling-After-Helping-A-Baby) | Let go after offering a toy, feeding a bite or helping a baby stand. You can tickle again after the next update. |
| [Unrelated taps could interrupt a solo](Babyz-Bugs-Port-Spaced-Piano-Taps) | The player can join a jam by tapping an instrument in quick succession. |
| [Repeating a word interrupted play just after a lesson](Babyz-Bugs-Port-Repeating-A-Word-After-A-Toy-Lesson) | A baby that finds the toy gets three seconds to play before ordinary word practice can interrupt. |
| [The Kitchen shelves refused records and the player](Babyz-Bugs-Port-Records-In-Cabinets) | A stored player stops playing and keeps its disc mounted. A loose record keeps its own colour and place. |
| [Putting a bottle away left a baby following it](Babyz-Bugs-Port-Drinking-And-Refusal) | A baby now stops approaching a packed bottle and can still hear words when refusing medicine. |
| [Changing playmates could cost a baby another point of fullness](Babyz-Bugs-Port-Extra-Care-Step-On-Switch) | Babies staying in play keep their next care update when the group or appearance changes. |
| [A baby missed a wanted toy in a playmate’s hand](Babyz-Bugs-Port-Wanted-Toy-With-Playmate) | A baby can spot the toy and try to pick it up if the playmate lets go. |
| [Crawling after a lift](Babyz-Bugs-Port-Crawling-After-A-Lift) | After landing a baby can nudge toys, stop at furniture and react to a playmate’s throw. |
| [A book could go to another baby with the same name](Babyz-Bugs-Port-Numbered-Import-Book) | When you import a baby under a numbered name, File Manager asks before attaching the matching book. |
| [Listening during a sustained sound](Babyz-Bugs-Port-Listening-During-A-Sustained-Sound) | A baby practicing a word gets time to look back at the toy or reply between fresh sound cues. |
| [An imported baby appeared at the stock size](Babyz-Bugs-Port-Imported-Body-Scale) | Scale settings apply to the baby’s clothing, hit areas and new portraits. |
| [A baby looked past a bottle, a visitor or a playmate’s toy](Babyz-Bugs-Port-Looking-Around-The-Room) | A glance can lead to picking up a loose bottle or chasing a passing visitor. |
| [Imported babies turned past their saved limits](Babyz-Bugs-Port-Imported-Head-Movement) | The house uses the saved ranges for turns and nods. |
| [A baby ignored speech on a pillow](Babyz-Bugs-Port-Pillow-Listening) | An awake baby can hear praise, Shh, No and words to practice during a sit. |
| [A toy slipped through a box](Babyz-Bugs-Port-A-Toy-Slips-Through-A-Box) | Overlapping boxes, buckets and blocks get first refusal in drawing order. |
| [Changing playmates counted extra visits](Babyz-Bugs-Port-Extra-Visit-On-Switch) | Only new arrivals start a visit when the group changes. |
| [Crying for a playmate's toy](Babyz-Bugs-Port-Crying-For-A-Playmates-Toy) | A crying baby can follow a matching toy and settle after picking it up. |
| [Seeds and snacks in other boxes](Babyz-Bugs-Port-Seeds-And-Snacks-In-Other-Boxes) | A box can return the same item on the next press, including after a reload. |
| [Flowers drawn over toys](Babyz-Bugs-Port-Flowers-Drawn-Over-Toys) | Live plants sit behind loose toys until picked. |
| [Hidden details came back on import](Babyz-Bugs-Port-Imported-Omissions) | The house honors supported visibility changes to a saved face and its hair. |
| [A baby brought toys to the player in silence](Babyz-Bugs-Port-Bringing-A-Toy-To-The-Hand) | A baby can say the toy’s name, look up or follow the hand before the drop. |
| [Restore could skip a usable copy of a damaged gallery photo](Babyz-Bugs-Port-Restore-Damaged-Gallery-Photo) | Restore saves the readable copy under another number and links incoming pages and frames to it. |
| [The medicine cabinet took toys through the diaper pail](Babyz-Bugs-Port-Diaper-Genie-Cabinet-Overlap) | The Rubber Ducky falls into the room when let go over the pail. A clean diaper can still reach its shelf. |
| [An unreadable selection could change the wrong baby and block downloads](Babyz-Bugs-Port-Unreadable-House-Selection) | Switch to a healthy baby, bring one home or restore a backup from an unsaved preview. |
| [Tugging a bottle or Spoon from a baby](Babyz-Bugs-Port-Tugging-A-Bottle-Or-Spoon) | A baby keeps the utensil until the player completes the tug. |
| [The house lost a saved face shape](Babyz-Bugs-Port-Imported-Face-Placement) | Keep the saved placement of the head, eyes and irises in poses and expressions. |
| [A closed book missed the chest beside the Nursery shelf](Babyz-Bugs-Port-Book-Missed-Chest) | Test the picture book or dirty diaper at the release point before fitting a loose item inside the room. |
| [A Baby Book could lose a BabyPix photo or show another picture](Babyz-Bugs-Port-Babypix-Folder-Import) | Match each page to the right folder even when two backups have the same name. |
| [A baby ignored the toy in a playmate’s hand during ordinary play](Babyz-Bugs-Port-Playing-With-A-Playmates-Toy) | Babies can approach favorite or familiar toys and play with them after release. |
| [Records disappeared behind room objects](Babyz-Bugs-Port-Records-Behind-Toys) | Sort the player with its disc and needle, and give every loose disc its own place. |
| [Portraits left out records, butterflies and food stains](Babyz-Bugs-Port-Photo-Missing-Records) | Include the visible room objects and account for their bounds in the photo. |
| [A baby sitting on a pillow could miss a playmate’s greeting](Babyz-Bugs-Port-Visits-On-A-Pillow) | A visitor can approach an awake baby on the White or Blue Pillow. The seated baby can answer when the sit ends. |
| [Tapping a baby’s Drum started a tug](Babyz-Bugs-Port-Drum-Tug) | Beat the head in place or press the body to take the Drum. |
| [A baby on a pillow missed gifts](Babyz-Bugs-Port-Gifts-On-A-Pillow) | A named gift can end the sit and give the baby a chance to learn the toy's name before playing. |
| [Holding a Floor Piano key silenced the baby](Babyz-Bugs-Port-Floor-Piano-Duets) | A baby can strike a key while the player holds a note or slides between keys. |
| [Restore refused a download with a new picture](Babyz-Bugs-Port-Restore-New-Portrait) | The house checks the retaken portrait before restoring the baby's care. The stored picture stays in place. |
| [A baby could abandon a word lesson for a new request](Babyz-Bugs-Port-Interrupted-Word-Practice) | A baby can finish responding to a word or No while an ordinary request or a due diaper waits. |
| [A baby could set off with both eyes shut](Babyz-Bugs-Port-Walking-With-Shut-Eyes) | An awake baby reopens both closed eyes on the way to a playmate. |
| [Taking a serving from a baby](Babyz-Bugs-Port-Taking-A-Serving) | Hold onto a portion for ten updates to take it, put it on a Spoon or offer it to another baby. |
| [Restore skipped clothes a partial download could carry](Babyz-Bugs-Port-Restore-Partial-Wardrobe) | Available clothes return with the saved care while protected garment choices stay in the browser. |
| [A baby on a pillow could miss a nap, a cry or a dirty diaper](Babyz-Bugs-Port-Care-On-A-Pillow) | Urgent care interrupts sitting. A less urgent nap waits behind it. |
| [The entry pose missed its first eyelid expression](Babyz-Bugs-Port-Entry-Eyelids) | Each starting place uses the same eyelid request on its opening frame. |
| [Records fell through the crib and high chair trays](Babyz-Bugs-Port-Records-In-The-Crib-And-On-The-Tray) | A loose disc can stay inside the crib or on either tray as it moves. |
| [A visiting toy could block a room restore](Babyz-Bugs-Port-Room-Restore-Visitor) | A copy that moved to another room no longer hides the one at home. Importing the two rooms in either order keeps both. |
| [The Kitchen skipped loose food on Restore](Babyz-Bugs-Port-Kitchen-Room-Food) | Restoring loose utensils, jars and bowls keeps the food on the shelves. |
| [A baby could overlook a toy in a playmate's hand](Babyz-Bugs-Port-Noticing-A-Playmates-Toy) | A baby looking around can identify and approach the toy, then take it if the other baby lets go. |
| [Butterflies missed the hand and records](Babyz-Bugs-Port-Butterflies-Missed-The-Hand-And-Records) | Butterflies can follow the hand or land on a loose record or Record Player. |
| [Records and the player skipped pillows](Babyz-Bugs-Port-Records-Dropped-Through-Pillows) | A gentle drop presses the front pillow before a cabinet can take a loose record. |
| [A word lesson could skip a toy in hand](Babyz-Bugs-Port-Held-Toys-In-Word-Lessons) | Name a doll from across the room or practice the word while the baby plays with it. |
| [A baby could wear a fresh diaper in the bath](Babyz-Bugs-Port-Dressing-In-The-Bath) | Lifting a baby still in the tub takes the baby and leaves the bubble suit available. |
| [Waving a toy went unnoticed](Babyz-Bugs-Port-Waving-A-Toy) | A baby can respond to a wave and take or swat the toy while it is still in the hand. |
| [A baby could miss the toy in your hand after asking for it](Babyz-Bugs-Port-Playing-With-A-Toy-In-Hand) | A baby can take a toy from you after a request or a word lesson. |
| [A new photo could leave a book or frame blank](Babyz-Bugs-Port-Gallery-Replacement) | File Manager keeps linked, starred and renamed photos and gives a conflicting upload a numbered name. |
| [A baby left for Grandma without a smile or a pickup sound](Babyz-Bugs-Port-Grandma-Pickup) | The trip starts with a pickup, including a clean diaper for a baby leaving the bath undressed. |
| [Bubbles passed through block towers](Babyz-Bugs-Port-Bubbles-And-Blocks) | A bubble that touches the bottom row can knock out a support. |
| [A baby could overlook a bottle or food held across the room](Babyz-Bugs-Port-Teaching-With-Food-In-Hand) | A lesson can start before you bring the bottle or spoonful close enough to offer. |
| [Saved details moved with the wrong part of the baby](Babyz-Bugs-Port-Saved-Attachment-Turns) | A sleeve detail follows the reaching arm even when the baby looks away. |
| [Milk and medicine could not interrupt a pillow sit](Babyz-Bugs-Port-Medicine-And-Milk-On-A-Pillow) | An awake baby seated on either pillow can drink or refuse a dose and go back to sitting. |
| [Changing playmates could change a baby's favorite food](Babyz-Bugs-Port-Favorites-On-Switch) | Only babies starting a visit get the initial request and favorite food draws. |
| [A short visit could leave the chicken pox spots unset](Babyz-Bugs-Port-Hidden-Spots-On-Entry) | The house prepares hidden spots on a second visit even before the first care update. |
| [A full or unavailable gallery could cost a baby photo](Babyz-Bugs-Port-Blocked-Camera-Save) | The camera can download the picture as a bitmap even if the gallery cannot keep it. |
| [A prepared house could lose newly learned words on Restore](Babyz-Bugs-Port-Prepared-Word-Download) | A verified copy carries new pronunciations, and restoring older prepared copies preserves browser additions. |
| [The bunny turned too quickly after facing away](Babyz-Bugs-Port-Bunny-Half-Turn) | Landing on either half turn clears the speed before the next frame. |
| [A camera portrait could lose its subject after travel](Babyz-Bugs-Port-Camera-After-Travel) | The camera follows a visiting baby between rooms and verifies the baby's book again when saving. |
| [The bathtub could not move](Babyz-Bugs-Port-Moving-The-Bathtub) | Move an empty tub with its floating toys. A baby in the tub keeps it in place. |
| [Restore skipped growing plants](Babyz-Bugs-Port-Loading-Yard-Plants) | Tulips, daisies and roses can resume growth in the Back Yard. |
| [A loose record could not teach the baby to say music](Babyz-Bugs-Port-Loose-Record-Lessons) | A lesson can follow a loose record taken out of the Toy Chest until the player puts it away or mounts it. |
| [A car hit missed the toy's own action](Babyz-Bugs-Port-Car-Impact-Effects) | The Red Toy Car can squeeze a toy or shake a rooted flower without pulling it out of the soil. |
| [The Baby Book could open with controls off the screen](Babyz-Bugs-Port-Baby-Book-Out-Of-Reach) | The whole book and photo chooser fit on a phone and respond to a turn of the screen. |
| [The microwave refused loose crackers and cookies](Babyz-Bugs-Port-Microwave-Snacks) | Put a snack in the open microwave and take it out again to offer it warm. |
| [Previewing a different baby could rename the baby in play](Babyz-Bugs-Port-Roster-Edit-Target) | Rename a playmate separately while keeping the active baby's edits. |
| [A second microwave cycle hid the steam](Babyz-Bugs-Port-Reheating-Food) | Restarting the microwave keeps the steam moving while the food stays hot. |
| [Babies missed the hand moving a record](Babyz-Bugs-Port-Noticing-Records) | A baby can recognize another disc after discovering the first and can investigate the silent player separately. |
| [A book released beside the Nursery shelf opened on the floor](Babyz-Bugs-Port-Books-Missed-Shelf) | Return a book just beyond the shelf or put it in the open Toy Chest where the two overlap. |
| [An imported baby's accessories lost their fit](Babyz-Bugs-Port-Imported-Accessory-Fit) | Saved adjustments move and size worn accessories in the room, their pickup areas and new portraits. |
| [A pillow kept a baby out of a playmate's throw](Babyz-Bugs-Port-Pillow-Throws) | A baby can choose a toy while seated or react to a hit on the pillow. |
| [A baby missed recovery when storage was blocked](Babyz-Bugs-Port-Offline-Recovery) | A long absence now updates the prepared room and the downloadable copy together. |
| [Loose feeding toys could stay in midair](Babyz-Bugs-Port-Feeding-Toys-Stayed-In-The-Air) | A bottle, spoon, jar or bowl drops again when its support moves away. |
| [A held toy widened the camera's search](Babyz-Bugs-Port-Camera-Held-Toy-Crop) | A photo keeps the whole held toy while nearby objects must overlap the chosen baby or group. |
| [A newer bitmap could leave a blank page in the original game](Babyz-Bugs-Port-Extended-Book-Bitmaps) | The Baby Book ZIP uses compatible headers while individual downloads keep the original files. |
| [A clock or picture could hang through a record](Babyz-Bugs-Port-Records-Did-Not-Block-Wall) | Loose records and the Record Player keep a clock or picture from hanging through them in the current room. |
| [Putting a toy away left activities for that copy in the queue](Babyz-Bugs-Port-Chest-Goals) | Each baby can give up a lesson, a discovery or another plan when the player puts that toy in the chest. |
| [Travelling feeding items were lost during room import](Babyz-Bugs-Port-Travelling-Food-Restore) | Restore keeps the bottles, Spoons, jars and bowls left in other rooms. |
| [Microphone practice could keep running after its window closed](Babyz-Bugs-Port-Microphone-Practice-After-Close) | Closing practice returns the microphone to the babies and ends its prompts. |
| [Milk Bottles fell through the bath](Babyz-Bugs-Port-Milk-Bottles-In-The-Bath) | A bottle can bob in either free place and travel with the tub. |
| [Crawling through a playmate](Babyz-Bugs-Port-Crawling-Through-A-Playmate) | A crawler stops at another baby and can go around to reach a toy. |
| [A Baby Book lost the names of missing photos](Babyz-Bugs-Port-Missing-Book-Photo-Names) | Find a missing bitmap after an import without losing page order or captions. |
| [A fallen Cuckoo Clock came back hanging](Babyz-Bugs-Port-Fallen-Clock-Restore) | Restore the floor pose when the saved rectangle identifies it. |
| [A new picture frame could appear in the wrong room](Babyz-Bugs-Port-Frame-After-Travel) | If the room changes during a save, keep the picture in the gallery and leave the new room alone. |
| [Clean Up missed the Record Player outside the Family Room](Babyz-Bugs-Port-Visiting-Record-Player-Cleanup) | Cleaning a room returns a loose visiting player to its usual place and leaves packed players alone. |
| [Stroking ignored the baby’s personality](Babyz-Bugs-Port-Stroking-Ignored-Personality) | The baby’s saved trait and its changes determine how many matching strokes can prompt a look at the player. |
| [Calling a baby left in another room](Babyz-Bugs-Port-Absent-Name-Cue) | Only babies in the current room answer a name cue. |
| [A favorite Milk Bottle or Spoon could go unnoticed](Babyz-Bugs-Port-Favorite-Feeding-Toys) | Babies can ask for a favorite feeding toy even after a meal. |
| [Food offers ignored the baby’s preferences](Babyz-Bugs-Port-Food-Offer-Preferences) | Each baby considers the offered item and the player’s hand separately. |
| [The high chairs were fixed to the Kitchen](Babyz-Bugs-Port-Moving-High-Chairs) | Drag either chair by its back to move the baby and tray together. |
| [A Baby Book could take a snapshot from a different ZIP](Babyz-Bugs-Port-Mixed-Book-Archives) | Files from separate archives keep their own pictures, even if the archives have identical names. |
| [A baby missed the chance to ask for a clean diaper](Babyz-Bugs-Port-Missing-Diaper-Request) | The baby can ask again if the first request goes unanswered. |
| [Retaking a picture lost the saved pose](Babyz-Bugs-Port-Saved-Portrait-Pose) | Retakes and the Babyz menu can keep a wink, the eye target and a supported portrait pose. |
| [The Toy Chest could hang in the air](Babyz-Bugs-Port-Toy-Chest-In-The-Air) | A closed chest falls with its contents when released. |
| [A baby gathering toys missed the one in the hand](Babyz-Bugs-Port-Collecting-A-Toy-From-The-Hand) | A baby with enough grasp skill can reach for a toy in the hand. |
| [A pattern turned despite a saved texture lock](Babyz-Bugs-Port-Fixed-Textures) | The house respects the saved list of textures that stay still. |
| [Babbling made every baby sit the same way](Babyz-Bugs-Port-Babbling-Pose) | A baby can keep the resting pose from a crawl or a visit while babbling. |
| [The Red Toy Car drove through furniture](Babyz-Bugs-Port-Car-Through-Furniture) | The car can hit either high chair and the bathtub after you move them. |
| [A missing bitmap hid saved details](Babyz-Bugs-Port-Missing-Bitmap-Fill) | A curl and its paint keep the saved color and position even when the bitmap is missing. |
| [Picking up a toy kept the browser cursor](Babyz-Bugs-Port-A-Toy-Kept-The-Browser-Cursor) | The hand closes around the toy and opens when the player lets go or a baby takes it. |
| [A baby on a pillow could not ask for a pickup](Babyz-Bugs-Port-Pillow-Requests) | An awake baby can reach out for a lift or spot a wanted ball and leave the pillow to play. |
| [Water reached a seated baby through the furniture](Babyz-Bugs-Port-Watering-Seated-Babies) | A high chair or tub catches the pour. A baby on the floor can still feel the stream. |
| [A baby on a pillow missed standing practice](Babyz-Bugs-Port-Standing-From-A-Pillow) | A baby learning to stand can try from a pillow. |
| [A baby on a pillow missed the Record Player](Babyz-Bugs-Port-Record-Player-On-A-Pillow) | The start of a record can interrupt an awake sit and a baby can get up to dance. |
| [An individual room could lose its word list](Babyz-Bugs-Port-Voice-Without-Menu) | Say works even on a page without the house's Voice Rec menu. |
| [Fit Room could miss the first tap after a drag](Babyz-Bugs-Port-First-Tap-After-Panning) | Move View handles the drag so the next tap reaches the toolbar. |
| [A word lesson could skip the baby's own Milk Bottle or Spoon](Babyz-Bugs-Port-Held-Utensil-Lesson) | The baby considers the one in hand alongside copies on the floor and in a playmate's hand. |
| [Changing the play group could restart care timers](Babyz-Bugs-Port-Play-Together-Care-Clocks) | Each baby who stays in play keeps the time to the next care check and the time already spent hungry or in a dirty diaper. |
| [Babies waiting at home could miss a day of growth](Babyz-Bugs-Port-Household-Launch-Day) | Opening the house on a new day also ages the babies at home outside the play group. |
| [The Back Yard bunny repeated the same movements](Babyz-Bugs-Port-Bunny-Script-Choices) | Each visit uses its own sequence of animation choices for watching and hopping. |
| [Garments did not tip when the hand moved up or down](Babyz-Bugs-Port-Garment-Swing) | A held hat can tilt while it swings from side to side. |
| [Changing the group could wake a baby in the crib](Babyz-Bugs-Port-Keeping-The-Crib-On-Group-Changes) | Play Together keeps each settled baby in its own crib place and carries over the next check while the Nursery is out of view. |
| [The Back Yard bunny was missing its eyelids](Babyz-Bugs-Port-Bunny-Eyelids) | The eyelids follow the eyes and respect the parts of the face in front of them. |
| [A baby gathering toys skipped a held Spoon or Milk Bottle](Babyz-Bugs-Port-Collecting-Held-Kitchen-Tools) | A baby can take the tool before feeding begins. Releasing it or taking it up again ends that offer. |
| [Babies kept reacting to a stored Record Player](Babyz-Bugs-Port-Record-Player-Put-Away-During-Dance) | Putting the player away ends the current music activity. Checking for the end of a song uses the house clock. |
| [Returning to a sitting pose between quick offers](Babyz-Bugs-Port-Repeat-Reach) | A baby can reach again straight from a low or crawling grip. |
| [Music skipped seated listeners and chose a busy dance partner](Babyz-Bugs-Port-Music-And-Playmates) | A first note can introduce an awake baby on a ledge. A dancer waits for a successful throw to finish. |
| [Successful toy actions skipped the final reward](Babyz-Bugs-Port-Toy-Delivery-Reward) | Taking a toy to the hand or a playmate now consumes the original draw after the watch or gesture. |
| [The Red Toy Car needed a keyboard to drive](Babyz-Bugs-Port-Toy-Car-Touch-Steering) | On a touch screen use the arrow controls while the car is out. |
| [The camera ignored a second finger](Babyz-Bugs-Port-Second-Touch-Camera) | Hold a toy or baby with one finger and take a photo with another. |
| [Crying and other responses ran on a shorter clock](Babyz-Bugs-Port-House-Clock-And-Care) | Time spent in the hand or another room counts toward the next response. |
| [Imported babies lost their custom mouth](Babyz-Bugs-Port-Imported-Mouth-Polygons) | Solid saved faces follow the mouth in live play and portraits. |
| [A curl could disappear or stop a baby moving](Babyz-Bugs-Port-Attachment-Radius) | An attachment can follow the size of another body part, including a hidden one. |
| [A baby forgot its last seat cry when the play group changed](Babyz-Bugs-Port-Seat-Cries-After-Group-Change) | Changing playmates keeps the remaining time on a recent request to get out of a seat. |
| [Two imports could fill the last slot twice](Babyz-Bugs-Port-Import-Limit-After-Confirmation) | An import checks room in the household again after confirmation. |
| [File Manager could open a namesake after a restore](Babyz-Bugs-Port-File-Manager-Starter-Identity) | Reopen the list if another tab replaced the starter baby. |
| [Phones could miss a lift or a replay](Babyz-Bugs-Port-Touch-Secondary-Actions) | Use Right tap to lift a baby during standing practice or in the Clothes Closet, replay a record or choose a picture for a frame. |
| [A retake could leave the camera stuck](Babyz-Bugs-Port-Retake-Auto-Save) | A new shot keeps the Auto Save selection and closes the preview after a successful automatic save. |
| [A Medicine Bottle stayed silent when a baby played with it](Babyz-Bugs-Port-Medicine-Bottle-Foley) | A baby using the bottle or a hard enough hit on the floor plays its drop sound. |
| [Imported textures could lose their colors or hide paint](Babyz-Bugs-Port-Remapped-Baby-Textures) | Known bitmap names can use the saved full or partial palette remap on the body, hair and paint. |
| [A baby missed a chance to play with a toy in the hand](Babyz-Bugs-Port-Play-After-A-Glance) | A baby can take or swat an offered toy after a glance. Feeding still reserves the Spoon or Milk Bottle. |
| [A restored toy could fall at the wrong speed](Babyz-Bugs-Port-Imported-Toy-Gravity) | Room imports keep the toy's gravity and floor height through a backup and another visit. |
| [A sob played without the nod](Babyz-Bugs-Port-Head-Pitch-During-A-Sob) | During a sob the baby aims its head with the change of voice. |
| [Downloading a baby could change the adoption date](Babyz-Bugs-Port-Adoption-Clock) | Keep the starting dates separate from the last meal and last save. |
| [A toy behind a baby could take the press](Babyz-Bugs-Port-Overlapping-Pickup) | Pick up the visible baby or reach a toy through a gap. |
| [The adoption certificate could show bare eye circles](Babyz-Bugs-Port-Adoption-Eyes) | Draw the baby's pupils, irises and resting lids with the same shapes used in the room. |
| [A toy could float beside a high chair after reopening the Kitchen](Babyz-Bugs-Port-High-Chair-Tray-On-Reload) | Reposition a saved toy when its tray returns to its starting place. |
| [A rename could block restoring an earlier download](Babyz-Bugs-Port-Restore-Previous-Name) | Keep the current name and Baby Book when the file identifies only one baby. |
| [Changing the group let a baby try standing again too soon](Babyz-Bugs-Port-Lost-Standing-Wait) | Continuing babies keep the time since their last attempt and request for the player. |
| [Saved toys lost their individual comfort and softness](Babyz-Bugs-Port-Saved-Toy-Comfort) | A tired or crying baby now responds to the ratings carried by that copy of a toy. |
| [Babies could land on loose records and food containers](Babyz-Bugs-Port-Landing-On-Music-And-Food) | The landing search now considers loose discs, jars and bowls alongside the other toys. |
| [A baby could speak before its turn](Babyz-Bugs-Port-Voice-Turn) | The voice runs before a new action can ask for a sound, in the hand and in the room. |
| [Play Together could reset a listener's reactions](Babyz-Bugs-Port-Group-Listener) | A continuing baby remembers the wait after a lesson, the last loud sound and recent corrections. |
| [A crawling baby could pass through loose food and utensils](Babyz-Bugs-Port-Crawl-Over-Food) | Crawling can move a Spoon, Milk Bottle, jar or bowl. A loose record stays put and its player stops the baby. |
| [A blocked crawl could change the order of the wrong pair of babies](Babyz-Bugs-Port-Third-Baby-Overlap) | When two playmates are nearby, a stopped baby checks their actual overlap before deciding who appears in front. |
| [A new portrait could stop Restore from reading a download](Babyz-Bugs-Port-Retake-Local-Spots) | A retake shows only the spots the downloaded file can store. The house keeps the local pattern. |
| [A food splat stayed hidden after leaving the Kitchen](Babyz-Bugs-Port-Microwave-Stain-After-Travel) | When travel stops the microwave, a mark over its door becomes visible and washable. |
| [A baby on the floor could take a toy from a high chair](Babyz-Bugs-Port-Tray-Toy-Search) | Toys stay on the tray when a baby on the floor searches for something to play with, give or throw. |
| [Saving during entry could bring back an old diaper countdown](Babyz-Bugs-Port-Early-Save-After-Long-Return) | After 181 whole minutes away, each returning baby's new timer is saved before the first care update. |
| [A press could lift the baby behind a playmate](Babyz-Bugs-Port-Overlapping-Crib-Drops) | A press where two babies settle into the crib picks the one drawn in front. |
| [A quick second pickup could skip the lift](Babyz-Bugs-Port-Interrupted-Lift) | Release a baby above the floor and catch it again to see the lift change with its pose. |
| [A baby could miss a toy offered just after landing](Babyz-Bugs-Port-Offer-Clock) | Babies sample the hand at the same time even when put down on different updates. |
| [A baby in a high chair could turn toward the Record Player](Babyz-Bugs-Port-Music-Listeners) | High chairs keep their babies out of the room's music events. A listener on the floor follows the player when it moves. |
| [Babies could react to a song that never started](Babyz-Bugs-Port-Silent-Record-Start) | A record can be retried if playback is blocked. Babies wait for the music before they react. |
| [A baby forgot what it wanted when another baby joined](Babyz-Bugs-Port-Playmate-Request) | Babies who stay in play keep their requests and the timing of recent choices. |
| [Imported babies used the stock iris pairs](Babyz-Bugs-Port-Imported-Eye-Pairs) | Edited pairs now control the irises and eyelids in the room and in new portraits. |
| [Back Up could fail in a tab left open across updates](Babyz-Bugs-Port-Long-Running-Backup) | The hosted house loads the ZIP tools on entry so an older tab can still back up a household. |
| [A curl without a texture number hid the hairstyle](Babyz-Bugs-Port-Add-Ball-Without-Texture) | A saved curl or tuft can omit the texture number and still appear in play and portraits. |
| [The baby missed a distant Red Toy Car](Babyz-Bugs-Port-Red-Car-Glance) | A quiet Red Toy Car can catch a baby's eye from farther away than an ordinary toy. |
| [The Record Player and instruments drifted off the house clock](Babyz-Bugs-Port-Music-Clock) | The next sound after a song starts and the time between piano notes or drum beats follow house updates. |
| [Babies repeated introductions when a playmate joined](Babyz-Bugs-Port-Repeated-Introductions) | A group change keeps the time of the first meeting in this visit. |
| [A baby disappeared from the mirror in photos](Babyz-Bugs-Port-Mirror-Mixed-Photo) | Clothes Closet photos keep the baby, toy and hand in the same order as the reflection in the room. |
| [Changing rooms delayed a full baby's diaper countdown](Babyz-Bugs-Port-Diaper-Entry-Delay) | The first 2,520 updates include the brief wait at each door. |
| [A retake could prevent Restore after dressing a baby](Babyz-Bugs-Port-Overlapping-Accessories) | Retakes draw overlapping garments in the same order the downloaded baby will wear them. |
| [Babies overlooked loose treats and cabinet toys repeated a size](Babyz-Bugs-Port-Small-Gifts) | Cookies and crackers count as small gifts. New shelf copies can differ from the toys already in the room. |
| [An empty room could turn a baby around](Babyz-Bugs-Port-Live-Pose-After-Travel) | Room changes keep the drawing and click areas together. A glance updates even when the body stays still. |
| [A baby could miss a soft landing or a nearby bottle](Babyz-Bugs-Port-Landing-Near-Toys) | The Sponge and Towel can cushion a landing. Ordinary landings also notice loose feeding tools, food and records. |
| [Copies of a toy could lose the traits a baby compares](Babyz-Bugs-Port-Toy-Play-Traits) | New toys keep their own size, softness and play ratings when taken from a closet or restored from a room. |
| [Switching toy chests ignored the pointer](Babyz-Bugs-Port-Switch-Chest-Position) | A new chest picks a free slot at the pointer for each toy that fits. |
| [Changing playmates interrupted word practice](Babyz-Bugs-Port-Group-Word-Practice) | A continuing baby keeps the word it was trying to say and how often it has tried. |
| [A hidden eye could stop play when a baby cried](Babyz-Bugs-Port-Hidden-Eye-Tears) | Tears, the Blue Brush and the Thermometer follow each eye’s position even if its ball cannot be clicked. |
| [Changing playmates moved seated babies to the floor](Babyz-Bugs-Port-Group-Kitchen-Seats) | Babies who stay in the Kitchen keep their chairs and waiting time. The large Kitchen counts all babies at home. |
| [A tap during a baby’s note could play an extra key](Babyz-Bugs-Port-Piano-Press-During-Note) | Holding a different key sounds it on the next update. A quick tap adds no note to the count for playing together. |
| [The record cabinet did not show the song in the banner](Babyz-Bugs-Port-Record-Label) | Point to an available record or hold it to see the song name. |
| [A dirty diaper could miss the pail without a mouse move](Babyz-Bugs-Port-Stationary-Diaper) | The pail checks the diaper on pickup and accepts a gentle keyboard drop. |
| [A food splat could hide behind a baby](Babyz-Bugs-Port-Splat-Depth) | A direct hit comes forward on contact, and a floor splat rises on the next update. |
| [Temporary changes to an imported baby's traits came back after reload](Babyz-Bugs-Port-Returning-Attributes) | The house keeps the remaining adjustment for each baby across visits and transfers. |
| [An empty Spoon stayed straight near a baby on the floor](Babyz-Bugs-Port-Spoon-Before-A-Bite) | The Spoon aims at a mouth or a closer bowl even before a meal starts. |
| [Overlapping toys traded places on a return visit](Babyz-Bugs-Port-Equal-Depth-On-Return) | Toys at the same depth keep the order they had when you left the room. |
| [A Spoon or Medicine Dropper stopped turning in an empty room](Babyz-Bugs-Port-Aiming-Without-A-Baby) | The hand can aim a Spoon at a bowl or a Dropper at a bottle while a baby stays in the crib. |
| [Loose crackers and cookies disappeared on room import](Babyz-Bugs-Port-Loose-Treats) | A snack outside its box or jar can return to the room where it was saved. |
| [Bubbles always covered a lifted baby](Babyz-Bugs-Port-Lifted-Bubble-Order) | Bubbles now sort individually against a held baby and the toy it carries. |
| [Two copies could inherit the same introduction](Babyz-Bugs-Port-Shared-Introduction) | Babies distinguish meetings in this house when two imports have the same original identifier. |
| [Changing playmates woke a baby on the floor](Babyz-Bugs-Port-Floor-Nap-Playmates) | A baby that stays in the room can carry on sleeping in the same place. |
| [An interrupted camera press could block the room map](Babyz-Bugs-Port-Interrupted-Travel-Controls) | After switching windows or cancelling a touch, use the camera and Nav again without reloading. |
| [Food from an imported cabinet fell differently](Babyz-Bugs-Port-Cabinet-Motion) | Each shelf keeps the saved landing height, gravity and bounce of its own bottle, Spoon, jar or bowl. |
| [A ball beside a baby on a pillow stayed still](Babyz-Bugs-Port-Pillow-Toy-Contact) | An awake baby can nudge and use a nearby toy. A nap leaves the toy alone. |
| [Lifting a baby during play could skip the correct pose](Babyz-Bugs-Port-Lifting-During-Toy-Play) | The lift follows the baby's pose when holding or putting down a toy or building with blocks. |
| [A block near a room edge could be one pixel out](Babyz-Bugs-Port-Block-At-The-Room-Edge) | The stacking check uses the center of the block as drawn, even if part of it is outside the room. |
| [A bowl or block tower could hide the wrong part of a baby](Babyz-Bugs-Port-Food-And-Block-Draw-Order) | A baby plays behind a bowl or bucket and in front of the tower being built. |
| [A visit to Grandma could split up a group](Babyz-Bugs-Port-Grandma-Playmates) | Playmates stay together when a baby leaves and join a returning visitor. |
| [Grandma could only visit with the selected baby](Babyz-Bugs-Port-Grandma-Selection) | Choose a baby from everyone at home and confirm before sending them to visit. |
| [Babies missed a chance to name an offered toy](Babyz-Bugs-Port-Offer-Speech) | A baby can say a toy's name, babble as it reaches, or ask for the next block. |
| [Space in the room could not take a photo](Babyz-Bugs-Port-Spacebar-Camera) | Take a picture while holding a baby or toy without disturbing focused controls. |
| [Saved picture books disappeared outside the Nursery](Babyz-Bugs-Port-Books-Outside-The-Nursery) | The house reads each book’s saved page and placement in all seven rooms. |
| [The hand stayed stiff during a reach](Babyz-Bugs-Port-Reach-Hand-Layer) | Babies can flex their fingers while reaching for a toy and talking. |
| [Bringing a baby home played the ordinary room entrance](Babyz-Bugs-Port-Visitor-Landing) | Visitors arrive from the left and greet the player as they settle. |
| [A baby missed a chance to answer a first gift](Babyz-Bugs-Port-First-Gift-Word) | A playmate can learn a missing toy word when accepting a gift and reply before playing. |
| [Cabinet doors closed on reload](Babyz-Bugs-Port-Cabinet-Door-State) | The Kitchen and Clothes Closet keep six door positions independently. |
| [Food splats and the Sponge ran slowly](Babyz-Bugs-Port-Slow-Food-Splats) | The Sponge can wipe away a mark on each room update. |
| [Food stains outside the Kitchen](Babyz-Bugs-Port-Food-Stains-Outside-The-Kitchen) | A travelling Spoon can leave marks in another room. A Sponge wipes them away. |
| [Carrying a baby paused the wait between requests](Babyz-Bugs-Port-Request-Waits-While-Held) | Request waits continue in the hand. Answering a request starts the next wait. |
| [A crying baby finished a request in its ordinary voice](Babyz-Bugs-Port-Crying-Voice) | A spoken request keeps the crying tone while the baby is upset. |
| [A raised toy escaped a baby's curiosity](Babyz-Bugs-Port-High-Toy-Investigation) | An unfamiliar toy can be recognized on sight above the floor. |
| [An open tab could transfer a meeting to the wrong first baby](Babyz-Bugs-Port-Stale-Starter-Download) | After Restore replaces the first baby, downloads in another tab leave out memories of the old one. |
| [A baby with a dependent left new toy memories and spots behind](Babyz-Bugs-Port-Dependent-Save-Progress) | Downloads can add both to the first baby's records without changing the dependent or either portrait. |
| [A baby floated without hands during pickup](Babyz-Bugs-Port-Pickup-Hands) | The two original hand sprites close around the baby and open on release. |
| [Dolls slipped in a baby's hands](Babyz-Bugs-Port-Dolls-Slip-In-A-Babys-Hands) | The hidden grip now follows the baby's hand as both poses change. |
| [Different appearance records hid clothes and saved colors](Babyz-Bugs-Port-Different-Appearance-Caches) | Imported babies can keep a recognized outfit and binary colors even when the two appearance records differ. |
| [A baby sitting between activities never called to the player](Babyz-Bugs-Port-Pause-Player-Call) | A pause can give a sound, a first syllable or a word as speech develops. |
| [Standing practice waited too long after a pickup](Babyz-Bugs-Port-Standing-Practice-Clock) | The wait between attempts and the looks during help use the shell clock. |
| [Babies ignored the Record Player between dances](Babyz-Bugs-Port-Record-Player-Play) | A baby can investigate the player, remember it and bat it across the floor. |
| [The Medicine Dropper stayed upright](Babyz-Bugs-Port-Medicine-Dropper-Aim) | The tip follows the baby's mouth until the player pulls the dropper away. |
| [Babies in high chairs could not aim food at a playmate](Babyz-Bugs-Port-High-Chair-Food-Fight) | A thrown serving can reach a playmate or splatter on a Kitchen wall. |
| [Drawing an iris without a ring could stop a portrait](Babyz-Bugs-Port-Iris-Without-A-Ring) | An iris with no outline now uses just its fill colour. |
| [Babies disappeared on the way to Grandma's House](Babyz-Bugs-Port-Grandma-Departure) | The hands carry the chosen baby away after the house saves the visit. |
| [A baby's Rattle kept its pickup angle](Babyz-Bugs-Port-A-Babys-Rattle-Kept-Its-Pickup-Angle) | The Rattle follows the baby's wrist, and the player's hand can tilt it in depth. |
| [A raised hand could stop a crawl at the toy chest](Babyz-Bugs-Port-Raised-Hand-At-The-Chest) | When a hand lifts near the chest the foot on the same side takes its place in the collision check. |
| [A jam stopped in the middle of a score](Babyz-Bugs-Port-Jam-Session-Timing) | Babies playing together follow the shared score without the solo time limit. |
| [The petting hand was missing](Babyz-Bugs-Port-The-Petting-Hand-Was-Missing) | The pointer turns with each stroke and plays one of four sounds. |
| [The slide skipped the baby's landing gestures](Babyz-Bugs-Port-Slide-Landing) | A baby who slides down the dinosaur cheers on landing and stops looking around for the rest of the ride. |
| [The baby rode in front of the slide rail](Babyz-Bugs-Port-Slide-Rail) | The dinosaur covers the rider during descent in the yard and in photos. |
| [Toy lessons asked for feedback too early](Babyz-Bugs-Port-Toy-Lesson-Feedback-Timing) | Say now indicates when each baby can hear an answer and when to wait for another try. |
| [Full browser storage blocked downloads of the latest visit](Babyz-Bugs-Port-Storage-Full-Export) | Back Up and Download can save pending changes to a file when the browser cannot keep them. |
| [A baby waking on its tummy skipped a gesture and always crawled the same way](Babyz-Bugs-Port-Tummy-Wake-Up) | The baby can stretch and use either crawl after a nap on the floor or in the crib. |
| [A baby could land on a playmate or the Toy Chest](Babyz-Bugs-Port-Landing-Clearance) | A release near the floor checks for a clear spot before the hand lets go. |
| [Babies missed feeding tools, flowers and butterflies](Babyz-Bugs-Port-Learning-Care-Tools-And-Flowers) | Babies learn what a feeding tool is and can study rooted flowers and butterflies. |
| [A household with many adoptions could not back up](Babyz-Bugs-Port-Backup-Care-Record-Limit) | Back Up and Restore now allow room for each baby's care, words, clothes and book within the same size limit. |
| [A tickled baby missed a chance to ask for a diaper change](Babyz-Bugs-Port-Diaper-Tickle) | Tickling a dirty diaper can prompt a word or an early attempt to say it. |
| [One missing garment hid the rest of an imported outfit](Babyz-Bugs-Port-Missing-Garment-Hid-Outfit) | Known clothes still appear. A download keeps the missing piece and can carry changes to independent garments. |
| [Taking food off the Spoon](Babyz-Bugs-Port-Taking-Food-Off-The-Spoon) | Lift a serving by hand to feed a baby or fill another Spoon. |
| [A baby missed a name during a lesson](Babyz-Bugs-Port-Lesson-Name) | Hearing another baby's name ends the current lesson. The learner can answer its own name without being scored. |
| [A baby sat down again on the way into a room](Babyz-Bugs-Port-Arriving-Pose) | The baby's first stride starts from its previous pose without replaying a sitting transition. |
| [A car could pass through the edge of a block tower](Babyz-Bugs-Port-Car-Block-Contact) | A moving Red Toy Car can knock a tower over with its edge. |
| [Earlier scoldings and soothing lasted too long](Babyz-Bugs-Port-Soothing-And-Discipline) | Corrections and comfort wear off while a baby is in the current room. |
| [A toy a baby accepted could reappear in the chest](Babyz-Bugs-Port-Chest-Offer-Save) | An accepted toy leaves its saved slot immediately, even when the baby is still holding it. |
| [Saved rooms lost toys brought in from elsewhere](Babyz-Bugs-Port-Toys-From-Other-Rooms) | A saved toy keeps its copies, position and sounds outside the room where it started. |
| [A baby could age twice after a backup made with full storage](Babyz-Bugs-Port-Backup-Aged-Baby-Twice) | An imported baby keeps the day of the visit and its minutes of play together during a backup or retry. |
| [A baby ignored a playmate's hit](Babyz-Bugs-Port-Playmate-Hit) | A toy or food thrown at a baby on the floor could bounce or splat without interrupting the baby. |
| [The Watering Can missed loose room toys](Babyz-Bugs-Port-Watering-Can-Room-Toys) | The spout can pour over Spoons, meal containers, loose records and the Record Player. |
| [Saved rooms lost their food stains](Babyz-Bugs-Port-Saved-Food-Stains) | A house prepared with room records keeps settled splashes until they are wiped up. |
| [A baby could only catch a fever on loading](Babyz-Bugs-Port-Illness-In-Play) | A baby can also get sick during play after a long time without food, a clean diaper or attention. |
| [Toys could jump across the room when the chest changed](Babyz-Bugs-Port-Chest-Overflow-Position) | Extra flat toys fall from their old pictures when an open chest shrinks. |
| [An imported baby could lose new skills on reload](Babyz-Bugs-Port-Imported-Baby-Lost-Growth) | The browser and Back Up retain practice when the original file has no usable skill fields. |
| [A lesson ended when the baby saw the Spoon](Babyz-Bugs-Port-Offered-Spoon-Lesson) | Keep teaching a food word while holding out the same spoonful. |
| [Playing with a baby left the old contact time in the save](Babyz-Bugs-Port-Saved-Play-Time) | Compatible files keep the time a baby was tickled or noticed a toy in the player's hand. |
| [Kitchen cabinets refused a Rag or Medicine Bottle from another room](Babyz-Bugs-Port-Visiting-Cabinet-Toys) | Carry either item from the Clothes Closet to a free Kitchen shelf. |
| [An imported baby could forget word practice on reload](Babyz-Bugs-Port-Imported-Word-Practice) | Back Up keeps new words when the original word list cannot be edited safely. |
| [The Red Toy Car could hit a toy that went back in a cabinet](Babyz-Bugs-Port-Cancelled-Cabinet-Copy) | Cancelling a pickup clears the toy from the floor when it returns to the shelf. |
| [A baby could drink from a bottle but could not learn its name](Babyz-Bugs-Port-Offered-Bottle-Lesson) | Offer a Milk Bottle to teach a baby on the floor to say milk or bottle. |
| [A baby could hear a visitor's name but could not learn it](Babyz-Bugs-Port-Visitor-Lessons) | Teach a baby to name a butterfly or a visiting bunny. |
| [An imported baby could miss the welcome home from Grandma](Babyz-Bugs-Port-Imported-Baby-Visits) | A baby with an unreadable visit counter now keeps a separate count in the house. |
| [Some toys moved more slowly than the baby](Babyz-Bugs-Port-Slow-Toy-Updates) | Books, dolls, magnets, picture frames, plants and plush toys now follow the room clock. |
| [Idle play ignored toy values](Babyz-Bugs-Port-Toy-Choice-Filters) | The baby checks each copy of a toy before choosing one for ordinary play. |
| [The Intercom and Block Bucket had incomplete play traits](Babyz-Bugs-Port-Missing-Toy-Traits) | New copies draw all six values that babies use to judge them and keep them through reloads. |
| [Tickling always used the same sitting pose](Babyz-Bugs-Port-Tickling-Gestures) | A tickled baby's gestures depend on the sitting pose and how far the hand moved. |
| [Babies skipped ordinary play with a butterfly](Babyz-Bugs-Port-Ordinary-Butterfly-Play) | A baby can try to pick up or swat a butterfly. The visitor keeps flying. |
| [Restoring a baby could discard unsaved practice and clothes](Babyz-Bugs-Port-Restore-After-Full-Storage) | Restore keeps changes the file cannot hold or leaves the visit open for another attempt. |
| [A two-button release could leave the petting hand active](Babyz-Bugs-Port-Petting-With-Two-Buttons) | Releasing the left button ends a bare stroke even while another button is held. |
| [The original game ignored the name on a renamed download](Babyz-Bugs-Port-Renamed-Download-Kept-The-Old-Filename) | The Nursery uses the new name for the file and the saved baby. |
| [Unchecked picture references](Babyz-Bugs-Port-Unchecked-Picture-References) | The house bar, food stains and live drawing now check picture references before using them. |
| [Restore could erase the spots of a baby with chicken pox](Babyz-Bugs-Port-Restoring-Spots-Without-Slots) | Restoring an active illness without a saved spot list keeps that baby’s browser pattern. |
| [Babies could enter a room on top of one another](Babyz-Bugs-Port-Group-Arrival-Height) | Play Together uses a separate height for each baby on the way into a room. |
| [A playmate missed the microphone turning off](Babyz-Bugs-Port-Playmate-Missed-Mute) | A playmate in a crib or entering a room kept reacting to a loud sound after the microphone was muted. |
| [Playmates interrupted a bottle feed](Babyz-Bugs-Port-Drinking-Playmate) | A baby drinking on the floor stays out of directed play until the bottle is released. |
| [Restoring rooms could lose part of a visit](Babyz-Bugs-Port-Restore-Retained-Visits) | A baby left in the house keeps its visit count and current diaper countdown. |
| [A long visit counted as time away on transfer](Babyz-Bugs-Port-Quiet-Visit-Counted-As-Time-Away) | A baby in play keeps its current energy and illness when downloaded and immediately imported. |
| [A backup could replace another house's first baby](Babyz-Bugs-Port-Backup-Replaced-A-Different-Starter) | Restore asks before replacing a saved first baby with a different identity, even before export. |
| [A second baby gave up on the bottle](Babyz-Bugs-Port-A-Second-Baby-Gave-Up-On-The-Bottle) | Babies can take turns without a second offer. |
| [A baby kept babbling after choosing a toy](Babyz-Bugs-Port-A-New-Activity-Waited-Behind-Babble) | New play and sleep requests can interrupt a babble. A loose toy can still wait for investigation. |
| [A numbered import lost its original filename format](Babyz-Bugs-Port-Numbered-Import-Filename) | A duplicate import could make a valid name too long for the original game. |
| [Approaching a moving instrument](Babyz-Bugs-Port-Approaching-A-Moving-Instrument) | A baby kept looking at the old location and could take a slow stride even when rested. |
| [Building at the side of a tower](Babyz-Bugs-Port-Building-At-The-Side-Of-A-Tower) | The baby could land beside an outer column and lose track of its top. |
| [Spoon stays in the chest after a room change](Babyz-Bugs-Port-Spoon-Clock-On-Chest-Pickup) | Taking a Spoon out could stop before the hand grabbed it. |
| [The Rattle went quiet in a baby’s hand](Babyz-Bugs-Port-Baby-Held-Rattle) | A baby can shake the Rattle after picking it up or taking it from the player. |
| [Practice ended without a chance to learn at stage six](Babyz-Bugs-Port-Stage-Six-Movement) | A balancing baby can now advance to stage 7 after a completed fall. |
| [Removing a garment behind another](Babyz-Bugs-Port-Removing-A-Garment-Behind-Another) | After a turn, pressing two overlapping accessories could take off the one at the back. |
| [A press on a playmate reached the record behind it](Babyz-Bugs-Port-Playmate-Press) | A guest in front of a record could lose the press to the record player. |
| [An incomplete Babyz card could replace the wrong part of the chooser](Babyz-Bugs-Port-Chooser-Card-Markers) | The server leaves the page unchanged when the card markers are missing, repeated or reversed. |
| [A house replacement could break the running game](Babyz-Bugs-Port-House-Replacement) | If a prepared file changes while the server is running, the browser can still load the version the server verified at startup. |
| [A rooms-only restore could switch babies](Babyz-Bugs-Port-Restore-Active-Baby) | Restoring room settings keeps the active baby when the backup contains no roster. |
| [A selected house baby could still look like the default baby](Babyz-Bugs-Port-Appearance-Before-Storage) | The house reads the baby's appearance and clothes before it starts drawing. |
| [A plain adoption stopped the renderer](Babyz-Bugs-Port-Empty-Adoption-Seed) | Choosing a look without an adoption code keeps the stock form's prepared positions. |
| [A lift made the baby forget its last cry](Babyz-Bugs-Port-A-Lift-Made-The-Baby-Forget-Its-Last-Cry) | Moving a baby between a seat, crib, bath and changing table keeps that baby's recent cry to get out. |
| [Restoring a baby lost a playmate’s progress](Babyz-Bugs-Port-Restore-Playmate-Progress) | A single-file restore now saves visiting babies before it replaces the selected baby. |
| [File Manager downloaded a playmate's previous outfit](Babyz-Bugs-Port-Playmate-Download-Outfit) | A visiting baby's download now includes the clothes worn in the room. |
| [A downloaded baby could arrive with a different name](Babyz-Bugs-Port-Native-Download-Name) | A native download keeps the original filename stem when it fits the game and Windows. |
| [Importing a baby lost its food and toy preferences](Babyz-Bugs-Port-Imported-Preferences) | The house reads each baby's lists of favorites and dislikes and its own starting weight. |
| [An imported baby could use the wrong variation seed](Babyz-Bugs-Port-Saved-Variation-Seed) | An imported baby uses its saved variation when shown in its original appearance. |
| [Imported babies arrived without their saved outfit](Babyz-Bugs-Port-Stock-House-Wardrobe) | The stock house now includes the catalog that matches saved clothes to their models. |
| [Changing a baby's name could leave the book behind](Babyz-Bugs-Port-Book-After-Rename) | Renaming a baby moves its Baby Book and keeps the old pages if the save fails. |
| [Restore could lose a saved baby after a refused write](Babyz-Bugs-Port-Restore-Refused-Write) | Restore keeps the previous baby if the browser refuses to save the replacement. |
| [Restore could remove the Baby Book of a baby it kept](Babyz-Bugs-Port-Restore-Retained-Book) | Babies outside the backup keep their books, captions and page order. |
| [Restored photos were missing from Baby Books and frames](Babyz-Bugs-Port-Restore-Numbered-Photos) | Restore gives incoming photos new numbers when names collide and updates the links to them. |
| [A moving toy could overwrite its restored place](Babyz-Bugs-Port-Restored-Toy-Motion) | Leaving a room after Restore no longer saves a moving toy over its restored position. |
| [Copied picture frames fell off the wall](Babyz-Bugs-Port-Copied-Picture-Frames-Fell-Off-The-Wall) | All three frame colors can hang on clear wall space, including copies from the camera and closet. |
| [An unresponsive bottle in the Nursery](Babyz-Bugs-Port-Nursery-Bottle-Without-Feeding) | The Nursery offers a Milk Bottle only when the house includes the controls and animations for feeding. |
| [A record could keep playing outside the Family Room](Babyz-Bugs-Port-Record-On-Exit) | Leaving the Family Room stops the record and rests the needle. |
| [A failed restore could leave photos in the gallery](Babyz-Bugs-Port-Partial-Photo-Restore) | A storage error during Restore cancels photo additions and restores the earlier records. |
| [A short return reset the diaper countdown](Babyz-Bugs-Port-Diaper-Countdown-On-Return) | A clean diaper keeps its countdown until the baby has been away for 181 whole minutes. |
| [Carrying a baby paused care](Babyz-Bugs-Port-Carrying-Paused-Care) | Illness, spots, age and the diaper countdown keep advancing in the hand and during the fall and landing. |
| [A crying baby refused the requested toy](Babyz-Bugs-Port-A-Crying-Baby-Refused-The-Requested-Toy) | A crying baby watches the toy it asked for and skips its refusal when offered that toy. |
| [The sink and refrigerator ran slowly](Babyz-Bugs-Port-Slow-Kitchen-Sounds) | The water animation and drip took too long. The refrigerator also waited too long between chances to start. |
| [The microwave took too long](Babyz-Bugs-Port-Slow-Microwave) | Heating a meal took over ten seconds. The microwave, food and steam now advance together every 30 ms. |
| [The Back Yard ran slowly](Babyz-Bugs-Port-Slow-Back-Yard) | The bunny moved slowly and had too few chances to visit. The same delay stretched the waits between outdoor sounds. |
| [Butterflies moved slowly and visited too rarely](Babyz-Bugs-Port-Slow-Butterflies) | An incorrect update interval stretched flight, visits and the time between signals to the baby. |
| [Sitting down slowed care](Babyz-Bugs-Port-Slow-Seat-Updates) | A couch, slide, pillow, book or instrument stretched the interval between care updates. |
| [Bath water slowed after a lift](Babyz-Bugs-Port-Slow-Empty-Tub) | The slosh, drip and bubbles now keep their pace after the baby leaves the water. |
| [An older tab could overwrite a saved baby](Babyz-Bugs-Port-Stale-Baby-Save) | A room checks for care changes made in another tab before saving. |
| [The record player accepted text as a needle frame](Babyz-Bugs-Port-Record-Player-Needle-Frame) | Only numeric frame indices can select the needle image. |
| [The baby was drawn back to front](Babyz-Bugs-Port-The-Baby-Was-Drawn-Back-To-Front) | The room pose drew the deepest balls last, so the back of the head covered the face. |
| [A keyboard lift left the Floor Piano's keys playing](Babyz-Bugs-Port-A-Keyboard-Lift-Left-The-Floor-Pianos-Keys-Playing) | Enter or Space lifted the piano while a press played its keys, and the press went on playing them on the lifted piano. |
| [A baby lifted from its crib or high chair drew its next goal too early](Babyz-Bugs-Port-A-Baby-Lifted-From-Its-Crib-Or-High-Chair-Drew-Its-Next-Goal-Too-Early) | The page drew the next goal in the landing's hand-off, where the original draws it in the next update. |
| [The Rubber Star Ball never showed its roll](Babyz-Bugs-Port-The-Rubber-Star-Ball-Never-Showed-Its-Roll) | A thrown or dropped ball slid across the floor showing its resting frame instead of rolling through its rolling frames. |
| [The Red Toy Car stayed in the air](Babyz-Bugs-Port-The-Red-Toy-Car-Stayed-In-The-Air) | The port missed the previous holder on release, so the car could not fall or slide and the Rattle spun too long. |
| [A spilled Red Toy Car stayed above the floor](Babyz-Bugs-Port-A-Spilled-Red-Toy-Car-Stayed-Above-The-Floor) | A smaller chest returned the car to the room without starting its fall. |
| [A toy from a closet kept the frame the room's toy showed](Babyz-Bugs-Port-A-Toy-From-A-Closet-Kept-The-Frame-The-Rooms-Toy-Showed) | A copy cloned the frame that the room's toy showed and kept it on top of its own frames, and a Rattle copy took the room's Rattle's roll as its resting roll. |
| [A closet button kept scrolling after a release outside its room](Babyz-Bugs-Port-A-Closet-Button-Kept-Scrolling-After-A-Release-Outside-Its-Room) | A press on Up or Down that ended outside the room's scene left the button firing every eighth update until the closet reached its end. |
| [A baby carried away mid-landing stopped playing](Babyz-Bugs-Port-A-Baby-Carried-Away-Mid-Landing-Stopped-Playing) | A room change before a landing ended left that room's goals switched off, so the baby did nothing there until it was lifted again. |
| [Hidden rooms kept animating](Babyz-Bugs-Port-Hidden-Rooms-Kept-Animating) | Toys moved, frames advanced and sound cues fired after the player left a room. |
| [The baby kept a separate voice in each room](Babyz-Bugs-Port-The-Baby-Kept-A-Separate-Voice-In-Each-Room) | The house page kept the baby's sound history and its heard-word listeners once per room, so the baby forgot what it had said when it changed rooms. |
| [Play entry stopped the baby until it was lifted](Babyz-Bugs-Port-Play-Entry-Stopped-The-Baby-Until-It-Was-Lifted) | Replaying the entry after the baby had started its goals left it still on an entry frame until the next pickup. |
| [The baby and the 3D toys were drawn without the after-tilt](Babyz-Bugs-Port-The-Baby-And-The-3d-Toys-Were-Drawn-Without-The-After-Tilt) | The pages turned the balls of the baby and the 3D toys without the tilt that the original gives every ball model by its turn, so their balls lay higher or lower than the original's. |
| [The baby showed the first frame of each action](Babyz-Bugs-Port-The-Baby-Showed-The-First-Frame-Of-Each-Action) | On the floor each action's first frame, which the original reads only to line the baby up, was shown for one update. |
| [A baby turned back kept playing the action it was in](Babyz-Bugs-Port-A-Baby-Turned-Back-Kept-Playing-The-Action-It-Was-In) | A baby turned back into the Nursery showed up to five more frames of its action before it crawled back, where the original starts the crawl at once. |
| [Dragging a toy out of the food closet selected the room](Babyz-Bugs-Port-Dragging-A-Toy-Out-Of-The-Food-Closet-Selected-The-Room) | The press that took a toy from the food closet also started a selection, so the browser painted its selection color over the room while the hand carried the toy. |
| [A toy carried with the mouse kept a focus ring](Babyz-Bugs-Port-A-Toy-Carried-With-The-Mouse-Kept-A-Focus-Ring) | A press with the mouse focused a toy, and the browser framed it with its focus ring until the focus moved. |
| [The high chair's tray was drawn under the seated baby](Babyz-Bugs-Port-The-High-Chairs-Tray-Was-Drawn-Under-The-Seated-Baby) | The Kitchen drew the tray below the whole baby, where the original draws it after the seated baby's belly and before the rest of the baby. |
| [The baby's face never moved](Babyz-Bugs-Port-The-Babys-Face-Never-Moved) | A baby drawn in the browser kept the mouth and the brows of its action's frames, so its mouth never opened for food and its chews and its voice moved nothing. |
| [The baby and the dolls were drawn without their outline](Babyz-Bugs-Port-The-Baby-And-The-Dolls-Were-Drawn-Without-Their-Outline) | The pages drew the baby and the dolls without the outline of one pixel that the original puts around their whole shape. |
| [A saved baby was drawn without its hair and never walked](Babyz-Bugs-Port-A-Saved-Baby-Was-Drawn-Without-Its-Hair-And-Never-Walked) | A baby prepared from a save was drawn without its hair, its freckles and its eye color, and it stayed where it sat, because the pages drew it from prepared pictures only. |
| [The baby's eyes never closed](Babyz-Bugs-Port-The-Babys-Eyes-Never-Closed) | The pages drew the baby's eyes without lids, so it never blinked and slept, cried and yawned with round open eyes. |
| [Lifting the baby lost a bite](Babyz-Bugs-Port-Lifting-The-Baby-Lost-A-Bite) | Picking the baby up while it chewed used up the spoonful or treat without feeding the baby. |
| [The baby forgot which food it was chewing](Babyz-Bugs-Port-The-Baby-Forgot-Which-Food-It-Was-Chewing) | After a lift and a new offer, a baby could spit out the first bite without any food appearing. |
| [The irises showed past their eyes](Babyz-Bugs-Port-The-Irises-Showed-Past-Their-Eyes) | On the house page an iris showed past the edge of its eye and over a hand or hair before it. |
| [The tears grew with their level](Babyz-Bugs-Port-The-Tears-Grew-With-Their-Level) | A crying baby's tears grew to large drops, and they lay over its picture only on the floor and only while it faced the player. |
| [Toys and the baby were drawn in a fixed order](Babyz-Bugs-Port-Toys-And-The-Baby-Were-Drawn-In-A-Fixed-Order) | The baby covered every toy of the room, the one in the hand and those nearer to the player among them, and a toy from a closet covered the baby wherever it lay. |
| [A toy tossed from the ground knocked no block](Babyz-Bugs-Port-A-Toy-Tossed-From-The-Ground-Knocked-No-Block) | A toy thrown upward from the floor flew through a block structure without knocking a block, because the page took the toss for a toy falling in front of the sprites behind it. |
| [The plans' emotions never reached the baby](Babyz-Bugs-Port-The-Plans-Emotions-Never-Reached-The-Baby) | The poop, the reach for an offered toy and the reaction to clothes never showed the emotions their plans give, and the reaction to clothes skipped one of its draws. |
| [A toy held to the baby's face broke off its poop or its dance](Babyz-Bugs-Port-A-Toy-Held-To-The-Babys-Face-Broke-Off-Its-Poop-Or-Its-Dance) | The offer test went on while the active goal had priority 99, so a toy held before the baby's face could end its poop, its dance or its reaction to new clothes and start the reach. |
| [Babies mistook a new first baby for an old playmate](Babyz-Bugs-Port-Starter-Inherited-Meetings) | After a confirmed replacement, babies staying in the house no longer attribute an earlier meeting or hit to the new first baby. |
| [An adoption portrait with eyelashes could stop the certificate opening](Babyz-Bugs-Port-Adoption-Portraits-With-Eyelashes) | Choosing a baby with eyelashes could fail portrait drawing and leave the adoption certificate without a portrait. |
| [A backup could contain a baby too large to restore](Babyz-Bugs-Port-Backup-Baby-Size) | Back Up could write saves over 1 MiB into a ZIP that Restore then refused. |
| [Back Up could miss the latest care after a refused write](Babyz-Bugs-Port-Backup-Unsaved-Care) | When browser storage refused a write, Back Up exported older stored values and reported success. |
| [A Baby Book import could give two photos the same filename](Babyz-Bugs-Port-Book-Photo-Import) | Importing a book with both `Garden.bmp` and `Garden (2).bmp` when `Garden.bmp` existed could collide on the second filename. |
| [Reloading after leaving a baby in the crib opened the wrong room](Babyz-Bugs-Port-Crib-Reload-Room) | Leaving a baby in the Nursery crib and reloading in another room reopened the Nursery. |
| [Dolls turned too fast when picked up](Babyz-Bugs-Port-Doll-Turn-Speed) | Taking a doll from the Playroom closet turned its head too far on the first update. |
| [File Manager could not download a twin before the first visit](Babyz-Bugs-Port-Downloading-An-Unplayed-Twin) | Downloading the second adopted twin before visiting a room with them reported invalid development. |
| [A tap on a Rag or Towel brought from another room made no sound](Babyz-Bugs-Port-First-Tap-After-Toy-Travel) | A Rag or Towel carried to the Kitchen via the chest made no sound when tapped on a high chair tray until reload. |
| [Picking up the car ended a chase](Babyz-Bugs-Port-Picking-Up-The-Car-Ended-A-Chase) | Picking up the Red Toy Car while a baby followed it cleared the car from the baby's chase target. |
| [A toy could return to the chest after a rejected slot](Babyz-Bugs-Port-Rejected-Chest-Slot) | A toy that could not reclaim its saved chest slot reappeared in the room while its record still claimed the slot. |
| [A backup of rooms could erase a saved baby's belongings](Babyz-Bugs-Port-Restore-Kept-Belongings) | Restoring a rooms-only ZIP with a code adoption could keep a native save while erasing its clothes, words and care. |
| [A hanging frame could lose its photo on reload](Babyz-Bugs-Port-Room-Before-Camera) | Reloading a Nursery with a newly framed camera photo kept the frame position but reverted to the stock picture. |
