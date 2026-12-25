# Interface

[Documentation](Home) | [Petz 5](Petz)

These pages describe the controls players use to manage pets, take pictures and change Petz 5 settings on desktop and touch screens. For windows used by both games, see the [shared interface](Interface).

| Page | Contents |
| --- | --- |
| [AI Asset Editor](Petz-Interface-Asset-Editor) | Connect a local MCP client on desktop, preview drafts and try a pet in a private Test Pen. |
| [Browser storage design](Petz-Interface-Browser-Storage-Design) | How local data, breed dependencies and backups fit together. |
| [Browser pet storage](Petz-Interface-File-Storage) | Where the game keeps pets, pictures, sounds, playscenes and breed files in the browser, how saving works, and the files Back Up makes for the original Petz 5 and for Petz 4. |
| [The Help menu and Petz Profile](Petz-Interface-Help-And-Profile) | The Help menu's topics and windows, and the Petz Profile window and command. |
| [Menus and the pointer](Petz-Interface-Menus) | The game's menus as the port shows them: the menu bar, popup menus and their keyboard, the native Go To and Options page menus, Select Skinz and the pointer. |
| [Mods catalog and resource packs](Petz-Interface-Mods) | The Mods window, the browser installer, skin, music and room packs, and the catalog. |
| [Options windows](Petz-Interface-Options-Windows) | General Options, Screen Saver Options, Behavior Options, Mutation Options, Keybind Options, the keyboard and Options > Cleanup. |
| [The pet editor (Tools > Basic Petz Editor)](Petz-Interface-Pet-Editor) | The editor that opens one of the player's pets or a template pet over the whole window while the game is saved and paused: the chooser, the swap and the way back, where the pet's bytes come from, and the editor's tools and limits. |
| [Petz Photo, postcards and pictures](Petz-Interface-Petz-Photo) | The Case camera and the Petz Photo dialog, postcards, and how pet pictures are rendered and stored. |
| [Petz Player for websites](Petz-Interface-Petz-Player) | Create an interactive HTML player locally and share it without the pet file. |
| [The pet picture renderer](Petz-Interface-Pet-Picture-Renderer) | The still and animations the rehoming bot posts of a waiting pet, drawn by the editor's preview outside the game: the pose, the choice of animations, the limits, the folder the bot reads, the service and what the pictures leave out. |
| [Rehoming and sharing between players](Petz-Interface-Rehoming-And-Sharing) | Rehoming a pet to another player, the suitcase of toys that travels with it, and sending a Vase of flowers to another room. |
| [The Scene menu](Petz-Interface-Scene-Menu) | The port's Scene menu with the settings of the room the game is in: Mouse Holes Closed, Disable Ants and Disable Cockroaches. |
| [The Tools menu and the Breed window](Petz-Interface-Tools-Menu) | The port's Tools menu and its Breed window, which makes kids of two pets at once through the game's own breeding routines. |
| [Touch input and phone layout](Petz-Interface-Touch-And-Phone) | How touch input is turned into the game's mouse input, and the layout used on a phone. |
| [File > Import From](Petz-Interface-Import-From) | The original's import of pets from earlier Petz games and the port of ImportAnyPetz. |
| [Intro pages](Petz-Interface-Intro-Pages) | Petz 5's startup screens: the Welcome page, the gift page and How To Order, and how the port fills them. |

## Bugs

- [Bred and hexed pets failed to load or draw in Petz Player](Petz-Interface-Bugs-Port-Player-Bred-And-Hexed-Pets)
- [Thick outlines formed spikes on Petz Player labels](Petz-Interface-Bugs-Port-Player-Label-Outline)
- [Toyz drifted across the pen after a throw](Petz-Interface-Bugs-Port-Player-Toy-Motion)
- [Restore Original Colors left painted fur looking different](Petz-Interface-Bugs-Port-Restore-Painted-Coats) (port, fixed).
- [The browser menu opened over the Toy Case menu](Petz-Interface-Bugs-Port-Toy-Case-Context-Menu)
- [File Manager changed size in the Editor folder](Petz-Interface-Bugs-Port-Editor-Folder-Window-Size)

- [Saved pet pictures could show the wrong body size or coat](Petz-Interface-Bugs-Port-Saved-Coat-Preview)
- [A saved eyelid color masked a new coat during blinks](Petz-Interface-Bugs-Port-Asset-Editor-Eyelids)
- [The Test Pen started at the saved age after selecting Child or Adult](Petz-Interface-Bugs-Port-Editor-Trial-Age)
- [Pets moved outside the live Test Pen](Petz-Interface-Bugs-Port-Asset-Editor-Playpen-Bounds)
- [The room shifted sideways after closing the AI Asset Editor](Petz-Interface-Bugs-Port-Asset-Editor-Room-Return)

- [Pig and bunny exports for the original games](Petz-Interface-Bugs-Port-Pig-Bunny-Exports) (port)
- [Popups clipped by the visible room](Petz-Interface-Bugs-Port-Popups-Clipped-By-Visible-Room) (port): Colour and Go To menus fitted the full workspace instead of the visible window.

- [A missing selected supply-case skin blocked startup](Petz-Interface-Bugs-Port-Missing-Selected-Skin-Blocks-Startup) (port): Recover with the default skin when the saved selection cannot be found.

For defects across all Petz 5 systems, see the [original-game bug index](Petz-Original-Game#bugs-of-the-original-game).

### Original

| Bug | Summary |
| --- | --- |
| [Closing Petz Photo leaks its camera icon bitmap](Petz-Interface-Bugs-Original-Petz-Photo-Leaks-Its-Camera-Icon) | Every Petz Photo dialog leaks its camera icon bitmap. |
| [Go To menus and More Scenes lists leak icon bitmaps](Petz-Interface-Bugs-Original-Go-To-Menus-Leak-Icon-Bitmaps) | The Go To menus and the More Scenes list lose their scene icon bitmaps in four paths. |
| [Screen saver activation failed on Windows](Petz-Interface-Bugs-Port-Screen-Saver-Activation-Failed-On-Windows) | The File command failed to open the saver. |
| [Name tag on the empty Case door](Petz-Interface-Bugs-Port-Name-Tag-On-The-Empty-Case-Door) | A returned pet’s name stayed on the Case. |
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

### Port

- [Cropped rooms shook as page scrollbars changed](Petz-Interface-Bugs-Port-Cropped-Room-Scrollbar-Shake)
- [Cropping a room moved mounted items](Petz-Interface-Bugs-Port-Cropped-Room-Mounted-Items-Moved)
- [Expanding a room exposed the previous room](Petz-Interface-Bugs-Port-Expanded-Room-Stale-Pixels)
- [Zoomed-out widescreen rooms lost strokes of their text](Petz-Interface-Bugs-Port-Zoomed-Out-Wide-Room-Text-Lost-Strokes)

[Cropped rooms kept boundaries outside the visible window](Petz-Interface-Bugs-Port-Cropped-Rooms-Kept-Hidden-Boundaries)
describes how room cropping follows the available browser or desktop window.

- [Colour swatches shifted between rows](Petz-Interface-Bugs-Port-Color-Swatches-Shifted-Between-Rows)
- [The Moonshine engine fetch rejected its own notices file](Petz-Interface-Bugs-Port-Moonshine-Engine-Fetch-Rejected-Its-Notices)
- [Options panels outside the visible game area](Petz-Interface-Bugs-Port-Options-Panels-Outside-Visible-Area)
- [Debug room outlines were offset from the displayed scene](Petz-Interface-Bugs-Port-Debug-Room-Geometry-Offset)
- [Debug room labels overlapped](Petz-Interface-Bugs-Port-Debug-Room-Labels-Overlap)
- [Intro centered in a stale work area](Petz-Interface-Bugs-Port-Intro-Centered-In-Stale-Work-Area)

| Bug | Summary |
| --- | --- |
| [A press over the game was dropped during a save](Petz-Interface-Bugs-Port-A-Press-During-A-Save-Was-Dropped) | A press over the game during a durable write was dropped. |
| [A click on a message box also reached the game](Petz-Interface-Bugs-Port-A-Click-On-A-Message-Box-Reached-The-Game) | The message box did not end the game's capture, so the click reached the game too. |
| [RemoveMenu by command did not search submenus](Petz-Interface-Bugs-Port-Remove-Menu-Did-Not-Search-Submenus) | RemoveMenu by command did not search submenus. |
| [A minimized game stayed hidden until the page was reloaded](Petz-Interface-Bugs-Port-Minimized-Game-Stayed-Hidden) | A minimized window had no way back. |
| [Go To after deleting a playscene stopped the game](Petz-Interface-Bugs-Port-Go-To-After-Deleting-A-Playscene-Stopped-The-Game) | The window place that the deleted room empties was not kept. |
| [Go To put the home scenes above their separator](Petz-Interface-Bugs-Port-Go-To-Put-The-Home-Scenes-Above-Their-Separator) | The scene rows were inserted at fixed places instead of after the first separator. |
| [A shared pet could disappear while being adopted](Petz-Interface-Bugs-Port-Shared-Pet-Lost-During-Adoption) | A visit could end during adoption, and server acceptance deleted the offered file before the browser saved it. |
| [Entering the Adoption Center with the tips Banner stopped the game](Petz-Interface-Bugs-Port-Entering-The-Adoption-Center-With-The-Tips-Banner-Stopped-The-Game) | The tips Banner's +208 had no answer. |
| [Turning off on-screen tips stopped the game](Petz-Interface-Bugs-Port-Turning-Off-On-Screen-Tips-Stopped-The-Game) | The Banner's move to the Crib asked the host for missing services. |
| [A Bunny cat or Pig dog stopped the game where its icon is shown](Petz-Interface-Bugs-Port-Bunny-Cat-Or-Pig-Dog-Icon-Stopped-The-Game) | LoadBitmapA served only the executable's bitmaps. |
| [Page menu clicks were lost while the game held the mouse capture](Petz-Interface-Bugs-Port-Page-Menu-Clicks-Lost-While-The-Game-Held-The-Capture) | Clicks on the page's menus went to the window holding the capture. |
| [A scene change with the Petz Photo dialog open stopped the game](Petz-Interface-Bugs-Port-Scene-Change-With-The-Photo-Dialog-Open-Stopped-The-Game) | IsWindow was asked for under a name no host provides. |
| [Resizing the Case with the Petz Photo dialog open stopped the game](Petz-Interface-Bugs-Port-Resizing-The-Case-With-The-Photo-Dialog-Open-Stopped-The-Game) | The Case's message to the dialog used a name no host provides. |
| [The Case search button and field stayed over the Adoption Center](Petz-Interface-Bugs-Port-Case-Search-Controls-Stayed-Over-The-Adoption-Center) | The search controls were not closed with the Case. |
| [The Case search button trailed the dragged Case](Petz-Interface-Bugs-Port-Case-Search-Button-Trailed-The-Dragged-Case) | The search button was not placed with the Case's frame. |
| [The port's Case buttons were drawn over toys and pets in front of the Case](Petz-Interface-Bugs-Port-Case-Buttons-Drawn-Over-Toys-And-Pets) | The magnifier and the gear were page elements over the whole game picture. |
| [Pet pictures and photos had a black background](Petz-Interface-Bugs-Port-Pet-Pictures-Had-A-Black-Background) | XFillRect read a palette copy that stayed zero. |
| [Missing adoption dates showed January 1, 1970](Petz-Interface-Bugs-Port-Missing-Adoption-Dates) | Undated editor pets now use their first save in the Petz folder. |
| [Report a Bug... showed no introduction](Petz-Interface-Bugs-Port-Report-A-Bug-Showed-No-Introduction) | The statement that adds it sat inside a comment. |
| [Portraits were drawn without the native full depth sort](Petz-Interface-Bugs-Port-Portraits-Drawn-Without-The-Full-Depth-Sort) | The renderer read +78e8 as zero during portrait capture. |
| [Growing up part of a litter stopped the game at the Growing Up message](Petz-Interface-Bugs-Port-Growing-Up-Part-Of-A-Litter-Stopped-The-Game) | Grow up grew one dependent at a time, and a litter restored with its first kitten still young left the dialog's first portrait at index -1. |
| [The editor could not show a bunny](Petz-Interface-Bugs-Port-The-Editor-Could-Not-Show-A-Bunny) | The preview required a master definition, which the Bunny's packet does not hold. |
| [The editor drew a white bunny's specks brown](Petz-Interface-Bugs-Port-The-Editor-Drew-A-White-Bunnys-Specks-Brown) | The preview took a coat's pixel indices as they are, not through the texture's own colour table. |
