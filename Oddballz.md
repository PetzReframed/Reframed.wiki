# Oddballz

[Documentation](Home)

PF.Magic released Oddballz in 1996. Reframed rebuilds its playpen, creatures and toys from the original program and game files.

For test coverage, see the [testing overview](Oddballz-Testing), [tests](Oddballz-Testing-Tests), [page checks](Oddballz-Testing-Page-And-Chooser), [creature and playpen components](Oddballz-Testing-Components) and [play with several creatures](Oddballz-Testing-Several-Creatures).

| Page | Contents |
| --- | --- |
| [Oddballz: scope and assets](Oddballz-Scope-And-Assets) | Port scope, assets from the original disk, downloadable eggs and how to import, verify and rebuild `resources/oddballz/`. |
| [Oddballz: formats and the bundle](Oddballz-Formats-And-Bundle) | Oddballz file formats, their relationship to Petz 5 formats and the bundle the browser loads. |
| [Oddballz: the page and its dialogs](Oddballz-Page-And-Dialogs) | Phone views, game selection, the Oddballz page, menus, dialogs, the Welcome page, Help, reports, Online Options and browser support. |
| [Oddballz: storage, Local Files and backups](Oddballz-Storage) | Desktop egg profiles, File Manager (Songs, Egg Profiles, Palettes, Skinz and Toyz), backups, files for the original game and persistent storage. |
| [Oddballz: the playpen and the creature](Oddballz-Playpen-And-Creature-Drawing) | How the game draws the playpen and its creatures, and how scripts animate them. |
| [Oddballz: hatching, hands and behaviour](Oddballz-Creature-Behaviour) | Hatching, hand interactions, creature responses from the original program, the creatures' food preferences, transformation coats and natural play. |
| [Oddballz: the camera and the Pop Box](Oddballz-Camera-And-Pop-Box) | Camera and gallery features shared with Petz 5, the Photo window, postcards and the Pop Box panel. |
| [Oddballz: sound](Oddballz-Sound) | The original sound model, a defect in its sound-start cache, and how the playpen loads sounds. |
| [Oddballz: several creatures out](Oddballz-Several-Creatures-Out) | How the port runs several creatures in one playpen, including how they notice each other, OddLove, egg copies and duplicate Shelf toys and Pop Boxes. |
| [Oddballz: state of the work and verification limits](Oddballz-Milestones-And-Limits) | Implementation status by feature, the creature state table and the evidence for individual behaviours. |
| [Oddballz playpen cost](Oddballz-Playpen-Cost) | Browser timings for updates, drawing and painting with one to twenty creatures. The page measures the effects of caching texture pixels, counting bits directly, writing whole rows and copying four unchanged pixels at a time. |

## Bugs

### Original

| Bug | Summary |
| --- | --- |
| [A failed sound start writes past the sound cache](Oddballz-Bugs-Original-Failed-Sound-Start-Writes-Past-The-Cache) | A failed sample start writes the retirement flag past the cache. |
| [Added-ball groups can reuse stale poses](Oddballz-Bugs-Original-Added-Ball-Groups-Reuse-Stale-Poses) | The native pose-cache key omits group geometry. The port refreshes changed marker geometry and bounds together. |

### Port

| Bug | Summary |
| --- | --- |
| [A returning Honker's calendar response stopped the game](Oddballz-Bugs-Port-Returning-Honkers-Calendar-Response-Stopped-The-Game) | Response 238 to calendar event 169 stopped the game. |
| [Loose eyes headed for the Shelf](Oddballz-Bugs-Port-Loose-Eye-Shelf-Target) | A popped-out eye could head for the Shelf when it chose its Oddball. |
| [A hatchling could overlook a loose Grub](Oddballz-Bugs-Port-Hatchling-Overlooked-Loose-Grub) | A previous visitor's food reaction could suppress the incoming creature's first loose-Grub check. |
| [Walking to the funnel blocked coat strokes](Oddballz-Bugs-Port-Walking-To-Funnel-Blocked-Coat-Strokes) | The hand could stroke an emerging Oddball but could not interrupt its walk back to the Incubator. |
| [A hatchling missed hand waves and shaking](Oddballz-Bugs-Port-Hatchling-Missed-Hand-Waves-And-Shaking) | In a playpen without Grub and eye sprites, a hatchling ignored a wave and a dangling creature ignored shaking. |
| [The walk back to the Incubator lacked a destination](Oddballz-Bugs-Port-Compact-Playpen-Missing-Walking-Point) | A hatchling asked to walk to the funnel could stop a playpen that loaded the creature without the shelf toys. |
| [A narrower playpen stranded an idle hatchling](Oddballz-Bugs-Port-Narrower-Playpen-Stranded-Idle-Hatchling) | An idle hatchling outside the new right edge continued playing its idle action instead of starting to walk back. |
| [Compact egg voices without Shelf recordings](Oddballz-Bugs-Port-Compact-Egg-Only-Whistles) | A playpen with egg voice data but no Shelf sound group could fail while initializing creature audio. |
| [Compact hatchlings skipped periodic fear](Oddballz-Bugs-Port-Compact-Hatchling-Periodic-Fear) | A compact playpen without Snow also disabled the creature’s independent calendar and slider reactions. |
| [Missing OddLove partner with no tip box](Oddballz-Bugs-Port-Compact-Missing-Oddlove-Tip) | A compact playpen could stop during the mature hatchling’s missing-partner reaction. |
| [Compact Incubator tab](Oddballz-Bugs-Port-Compact-Incubator-Tab) | The compact Shelf could display tab artwork but kept the egg crate permanently open. |
| [Picking up an egg on the moving compact Shelf](Oddballz-Bugs-Port-Compact-Moving-Egg-Pickup) | Between paints, a click on the displayed egg could miss as the Incubator coasted past. |
| [Compact Shelf window-size button](Oddballz-Bugs-Port-Compact-Shelf-Window-Size) | The compact playpen ignored the full-screen button even with all four button frames available. |
| [Compact Shelf Help and Egg Info](Oddballz-Bugs-Port-Compact-Shelf-Help-And-Egg-Info) | The two buttons could not open their installed pages in a compact playpen. |
| [Directed wall exploration stopped at idle](Oddballz-Bugs-Port-Compact-Playpen-Missed-Directed-Wall-Exploration) | A compact playpen accepted Brain response 204 but skipped the hatchling's wall action. |
| [A hatchling could not finish its jump through the moved funnel](Oddballz-Bugs-Port-Compact-Playpen-Moved-Funnel-Return) | A compact playpen skipped Shelf dragging and assumed a sound table was available during the return jump. |
| [The compact Incubator gave no refusal sound](Oddballz-Bugs-Port-Compact-Incubator-Refusal-Sound) | Clicking an empty cell or trying to take one more egg at capacity stayed silent even when the playpen carried the recording. |
| [Loose eggs retained a temporary pickup rectangle](Oddballz-Bugs-Port-Loose-Egg-Retained-Pickup-Rectangle) | A loose egg kept its temporary hit area after the playpen finished sampling the buttons. |
| [Two first returns could lose a naming prompt](Oddballz-Bugs-Port-Simultaneous-First-Returns-Lost-A-Naming-Prompt) | Two eggs returning during one update could consume both first-visit flags and show only the last naming prompt. |
| [Idle's scan stopped the game when sprite type 33 answered nothing](Oddballz-Bugs-Port-Idle-Scan-Stopped-When-Type-33-Answered-Nothing) | During an idle scan, the game tried to read the holder of an empty response. |
| [Window reactions ignored coat strokes](Oddballz-Bugs-Port-Window-Reactions-Ignored-Coat-Strokes) | The petting receiver skipped creatures in global state 20. |
| [A shared funnel could take a creature released on the floor](Oddballz-Bugs-Port-Shared-Funnel-Took-A-Creature-From-The-Floor) | Another unit's return could carry a distant creature into the funnel. |
| [A swallowed Gravitron did not pull loose toys](Oddballz-Bugs-Port-Swallowed-Gravitron-Did-Not-Pull-Toys) | While the creature owned the Gravitron, the toy's field could not move loose playpen objects. |
| [General Options kept its portrait size after the viewport shrank](Oddballz-Bugs-Port-General-Options-Kept-Portrait-Size) | The Game Speed slider could fall below the phone screen. |
| [How To Order was missing from Help when enabled](Oddballz-Bugs-Port-How-To-Order-Missing-From-Help) | A second deployment policy hid the retail ordering command after the game enabled it. |
| [Spitting out a Gravitron could move the player’s toy](Oddballz-Bugs-Port-Spitting-Out-Gravitron-Moved-The-Player-Toy) | The spit cue could move another Gravitron and leave the swallowed toy hidden. |
| [Swallowed Gravitron play blocked coat strokes](Oddballz-Bugs-Port-Swallowed-Gravitron-Blocked-Coat-Strokes) | The creature ignored a free hand touching exposed coat during swallowed Gravitron play. |
| [A bare-hand snag blocked coat strokes](Oddballz-Bugs-Port-Bare-Hand-Snags-Blocked-Coat-Strokes) | Pressing exposed coat while the creature held the bare hand could leave it hanging. |
| [Recovering a detached eye blocked coat strokes](Oddballz-Bugs-Port-Eye-Recovery-Blocked-Coat-Strokes) | A free hand could not interrupt the creature while it held or restored a captured eye. |
| [Handling a released Slime Tube blocked coat strokes](Oddballz-Bugs-Port-Released-Slime-Tube-Blocked-Coat-Strokes) | The creature ignored a free hand while it took the released tube. |
| [Some attacking phases blocked coat strokes](Oddballz-Bugs-Port-Attack-Phase-Gates-Blocked-Coat-Strokes) | A per-phase filter skipped the shared attacking coat-contact rule. |
| [A presented Jar Grub could fail to delay coat input](Oddballz-Bugs-Port-Presented-Grub-Missed-Coat-Gate) | The Cat used the wrong Food state to decide whether the Grub was hidden. |
| [A favorite Grub could miss its greeting](Oddballz-Bugs-Port-Presented-Favorite-Grub-Missed-Greeting) | The creature could skip action 925 while its favorite Grub was visible at the Jar. |
| [The Cat could miss its favorite Grub at the Jar](Oddballz-Bugs-Port-Presented-Grub-Missed-Food-Poll) | The food poll could skip a Grub while it was visible and presenting. |
| [Lining up with a dropped Locopop blocked coat strokes](Oddballz-Bugs-Port-Dropped-Locopop-Alignment-Blocked-Coat-Strokes) | An Oddball could ignore a stroke while it lined up for the first floor lick. |
| [Active Oddballz missed their periodic overlays](Oddballz-Bugs-Port-Periodic-Cat-Animation-Layer-Missing) | The third animation layer skipped the original timer and its shared random draws. |
| [Hatching could retain reversed head tracking](Oddballz-Bugs-Port-Egg-Hatch-Inherited-Reversed-Gaze) | The new creature could look away from its next target. |
| [Hatching could retain the previous walking target](Oddballz-Bugs-Port-Egg-Hatch-Retained-Walking-Target) | The walking target and waypoint were carried into the next visit. |
| [A replacement touch could cancel a creature’s funnel release](Oddballz-Bugs-Port-Quick-Touch-Regrab-Cancelled-Funnel-Release) | A new second-finger press could arrive before the original two-sample release completed. |
| [A stationary touch could lift a creature through Help](Oddballz-Bugs-Port-Stationary-Touch-Lift-Through-Help) | The hold timer could generate a playpen press after an article covered the finger. |
| [The hand could return to rest before the hatch response](Oddballz-Bugs-Port-Cat-Input-Update-Order) | The Cat’s hand, Brain, Gravitron and food updates ran in a different order. |
| [Desktop icons used a different frame from Petz](Oddballz-Bugs-Port-Desktop-Icon-Frame) | Desktop shortcuts enlarged the unframed 32-pixel browser icon instead of using the yellow-framed icon. |
| [Fitted phone views need space above the funnel](Oddballz-Bugs-Port-Fitted-Phone-View-Funnel-Clearance) | Fitting the 375 by 300 minimum playpen placed the Shelf against the top edge without room for funnel returns. |
