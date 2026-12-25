# Engine

[Documentation](Home) | [Petz 5](Petz)

The Petz 5 engine loads pets from disk, runs their scripts on each update, draws the scene and saves the roster. These pages trace those operations from the original executable to the browser port.

For related systems, see [pet behaviour](Petz-Pets), [rooms and toys](Petz-World), [performance](Petz-Performance) and [native dialogs](Interface).

| Page | Contents |
| --- | --- |
| [Primary action execution](Petz-Engine-Action-Execution) | Execution of a pet's primary script commands one update at a time: child queues, action boundaries, Fudger advancement, heading and geometry caches, alignment, contact cues, rectangle publication and positional prediction. |
| [Eyelids, eyes and irises](Petz-Engine-Eyelids) | The original eyelid, circle and iris drawing, its materials, the normal-update eyelid slice and the easing and blink feedback, with the opt-in native renderer of the port. |
| [Host services](Petz-Engine-Host-Services) | Small services the original program expects from Windows and that the port supplies: the thread's last error, error-report diagnostics and audio position bookkeeping. |
| [Layered and secondary actions](Petz-Engine-Layered-Actions) | Stored-action preparation, the start and advancement of layered (secondary) scripts, their restarts, and how frame sequences and mixed frame programs are prepared and imported. |
| [Look targets, Fudgers and frame feedback](Petz-Engine-Look-Targets) | How scripts aim a pet's gaze and body: world-look commands, screen-target conversion, grouped Fudger targets, tracked-target refresh, secondary-frame composition and the rectangle and state queries they depend on. |
| [Native script playback](Petz-Engine-Native-Script-Playback) | The original action and script machinery as traced from the tug behaviours: action setup and logical references, the state and stack readers, Fudger setup and ticks, frame lifecycle, layered command playback, action scheduling, gaze, spatial playback and sound playback. |
| [Pet construction and start-up](Petz-Engine-Pet-Construction) | How a pet actor is built from its saved file and breed resources: library preparation, seeds and breed selection, adult and juvenile loading, and the fields the constructors fill. Each original routine is paired with its counterpart in the port. |
| [Random number streams](Petz-Engine-Randomness) | The original program's random sources and where each is consumed: the C runtime stream, the separate raw source for random frames, selector initialisation, and the reseeding done by the LNZ parser. The port reproduces the streams so that a seed gives the original choices. |
| [Raw frames and pose composition](Petz-Engine-Raw-Frames-And-Pose-Composition) | How the original program caches, modifies and sizes raw animation frames, composes added and head poses, keeps Cartesian caches, and how the port's live rendering connects to those caches. |
| [Rendering: balls, lines and colour](Petz-Engine-Rendering-Balls-Lines-And-Colour) | The original rules for admitting and ordering balls, drawing connecting lines and surfaces, palette aliases, paintballs, colour resolution, parent shading, outlines and whiskers. |
| [Rendering: size, rotation and anatomy](Petz-Engine-Rendering-Size-And-Anatomy) | Frame sizing, actor rotations, breed scale profiles, age-dependent scales and anatomy, fatness, the extension and enlargement fields of a breed, added-ball attachment, Move offsets and Project Ball geometry. |
| [Rendering and anatomy](Petz-Engine-Rendering) | How a pet is drawn: display conversion, the application palette, coat textures, and the experiments and adapters around ball drawing, frame presentation and clothing. Two further pages cover balls, lines and colour, and size and anatomy. |
| [Saving pets and the saved roster](Petz-Engine-Saving) | How saved pets are admitted as actors, how a live pet is synchronised and written, the save-failure dialog, saving at shutdown with the daily history, and what the persistence checks on the real page established. |
| [SCP execution and animation](Petz-Engine-Script-Runtime) | The SCP script format, control flow, transitions, motion, sound requests, glue joins and cues. |
| [Native shell and actor updates](Petz-Engine-Shell-And-Actor-Updates) | How the port composes the original Application, its shared actor world and the browser platform owners, and how one native update walks the actors. It also records main-window limits, plan and state re-entry depth and small guards found while running the real page. |
| [Shutdown and teardown](Petz-Engine-Shutdown-And-Teardown) | What the original program releases and in which order when a pet, an area or the whole game ends: state-machine resources, PetSprite teardown, shutdown settings, scene flags, media, static observers and process-lifetime tables. |
| [Game stops found by soak runs](Petz-Engine-Soak-Findings) | Failures that long unattended runs of the real page exposed, each with its cause in the port and the correction. The soak checks themselves are described in the testing pages. |
| [Native start-up sequence](Petz-Engine-Startup) | The order in which the original program initialises its globals, state machine, managers and emotions, and the host bindings the port must supply before the first update. Pet construction has its own page. |
| [Drawing surfaces and the main backing port](Petz-Engine-Surfaces) | Ownership of the native surface lookup and the initialisation of the main backing port that every actor draws into. |
| [Worker runtime and the pose drawing worker](Petz-Engine-Worker-Runtime) | The game can run in a Web Worker, and pet poses can be drawn by a separate worker. This page describes both: what moves between threads, what stays shared and the limits of each mode. |

## Bugs

For defects across all Petz 5 systems, see the [original-game bug index](Petz-Original-Game#bugs-of-the-original-game).

### Original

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

### Port

| Bug | Summary |
| --- | --- |
| [A byte from 128 in a pet's LnZ text stopped the port's parser](Petz-Engine-Bugs-Port-Lnz-Byte-From-128-Stopped-The-Parser) | The parser stopped at a byte from 128 in a pet's LnZ text. |
| [The window's Maximize box stopped the game](Petz-Engine-Bugs-Port-Maximize-Box-Stopped-The-Game) | WM_SIZE had no route to FixSpritesOffscreen. |
| [A maximized window was shown restored again after every Go To](Petz-Engine-Bugs-Port-Maximized-Window-Shown-Restored-After-Go-To) | WM_WINDOWPOSCHANGED was never sent. |
| [A window resize after a sound's mixer was deleted stopped the game](Petz-Engine-Bugs-Port-Resize-After-A-Mixer-Was-Deleted-Stopped-The-Game) | XSoundPauseAll dereferenced a stale mixer word. |
| [PopScript on an unused slot stopped the game](Petz-Engine-Bugs-Port-Popscript-On-An-Unused-Slot-Stopped-The-Game) | PopScript did not ignore slot -1 and inactive slots. |
| [Deep plan re-entry overflowed the JavaScript stack](Petz-Engine-Bugs-Port-Deep-Plan-Re-Entry-Overflowed-The-Stack) | Nested state re-entry overflowed the JavaScript stack. |
| [Green outlines on toys in Desktop mode](Petz-Engine-Bugs-Port-Green-Outlines-On-Desktop-Toys) | Partial sprite coverage at the edge of a toy. |
| [The palette used the browser's CSS system colors](Petz-Engine-Bugs-Port-Palette-Used-The-Browsers-Css-System-Colors) | Chromium's CSS system colors made ten palette entries wrong. |
| [The game could not close after the Editor was used](Petz-Engine-Bugs-Port-Close-After-Editor-Use-Failed) | The Editor SurfaceMap's destructor route was missing. |
| [A sound name with a slash stopped the game](Petz-Engine-Bugs-Port-A-Sound-Name-With-A-Slash-Stopped-The-Game) | The resource lookup threw for a name that no module can hold. |
| [A frame for a released canvas stopped the game](Petz-Engine-Bugs-Port-A-Frame-For-A-Released-Canvas-Stopped-The-Game) | A canvas's handle release overtook its last frame on the way to the page. |
| [Taking patterned clothing from the closet could stop the game](Petz-Engine-Bugs-Port-Partial-Texture-Tiles) | The last repeat of a pattern could extend past the texture row. |
| [Worn clothes lost transparency after a palette change](Petz-Engine-Bugs-Port-Worn-Palette-Transparency) | Colour 253 became opaque on worn parts that used a different colour table. |
| [A colour outside the colour table stopped the game](Petz-Engine-Bugs-Port-A-Colour-Outside-The-Colour-Table-Stopped-The-Game) | A colour outside 0 to 255 threw where the original reads the bytes beside its colour table. |
| [A pet that failed to load could stop startup](Petz-Engine-Bugs-Port-Failed-Breed-Admission) | Roster admission tried to delete a partially constructed actor when a saved pet failed to initialise. |
| [Markings and whiskers could change in a pet preview](Petz-Engine-Bugs-Port-Preview-Markings-And-Whiskers) | A pet preview could lose markings, recolour whiskers or fail to load on coats with saved changes. |
