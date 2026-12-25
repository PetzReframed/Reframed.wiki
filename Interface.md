# Interface

[Documentation](Home)

Petz 5, Oddballz and Babyz share the game chooser, browser windows and tools for managing files, backups and pictures, while Petz 5 and Oddballz also share the Music Box Jukebox and error/bug reports. [Petz 5 menus and windows](Petz-Interface) covers controls specific to Petz 5.

| Page | Contents |
| --- | --- |
| [Backup and restore](Interface-Backup-And-Restore) | Backup contents, how the game restores them, the choice of making files for an original game instead, and when it reminds players to save a backup. |
| [File > File Manager](Interface-Local-Files) | Files players import and files the game saves. |
| [The Music Box Jukebox](Interface-Music-Box-Jukebox) | Playback controls, track selection and limits of the Music Box Jukebox. |
| [The page around the game and its windows](Interface-Page-And-Windows) | The browser page, shared window controls and how the port draws game dialogs. |
| [File > Picture Gallery](Interface-Picture-Gallery) | How the games display pictures saved in the current browser. |

## Bugs

### Port

| Bug | Summary |
| --- | --- |
| [Custom Petz 4 toys failed to load](Interface-Bugs-Port-Custom-Toy-Imports) | File Manager rejected high toy IDs, changed animation lengths and dispensers with a second sprite. |
| [Petz 4 clothing could fail to import or lose its pattern](Interface-Bugs-Port-Clothing-Templates-And-Textures) | Renamed garments and separate cat and dog sizes could fail import. Added BMPs inside the garment could be skipped. |
| [Blank lines in imported clothing could stop the closet](Interface-Bugs-Port-Clothing-Section-Breaks) | An extra blank could hide the garment size or parts. A missing blank could change attachments. |
| [File Manager refused custom clothing with a different shape](Interface-Bugs-Port-Custom-Clothing-Geometry) | A garment with its own ID could fail the checks for the original item's shape and closet frames. |
| [Delete was unavailable for multiple selected Petz](Interface-Bugs-Port-File-Manager-Pet-Selection) | The toolbar, context menu and Delete key required a single file. |
| [Returned Petz was missing from File Manager](Interface-Bugs-Port-Returned-Pet-Files) | Backups included returned copies that players could not remove. |
| [A pet could stay silent after choosing a voice](Interface-Bugs-Port-Muted-Pet-Voice) | A missing sound list prevented playback from reaching the selected folder. |
| [File Manager rejected Resource sound lists](Interface-Bugs-Port-Imported-Sound-List-Paths) | A valid voice could fail to import because of its sound root or slashes. |
| [Sound folder errors hid the failing file](Interface-Bugs-Port-Sound-Folder-Errors) | A rejected action list could be reported as a damaged WAV. |
| [Base Game sound previews could be silent](Interface-Bugs-Port-Sound-Previews) | The browser received an object instead of WAV bytes. |
| [A pet with a WAV-only folder could be silent](Interface-Bugs-Port-Missing-Sound-List) | The pet needed a sound list before it could play any recordings. |
| [An assigned folder could miss pet sounds](Interface-Bugs-Port-Assigned-Pet-Sound-Lists) | A breed could use different filenames for the same actions. |
| [Room sounds could stop the game](Interface-Bugs-Port-Custom-Sounds-On-Room-Objects) | Custom pet sound lookup could read outside a room object's storage. |
| [Returning to My Files could stop the game](Interface-Bugs-Port-File-Manager-Return-To-Root) | File Manager tried to measure a child folder after closing its group. |
| [A second click could miss a folder](Interface-Bugs-Port-File-Manager-Folder-Navigation) | File Manager replaced the folder button between clicks. |
| [A Repeat mode change reached only one of two Music Boxes](Interface-Bugs-Port-Repeat-Mode-Reached-Only-One-Music-Box) | Only the box whose window was open followed a Repeat change. |
| [A browser too old for the game's scripts showed the loading line for ever](Interface-Bugs-Port-Old-Browser-Showed-The-Loading-Line-For-Ever) | Browsers that could not run the game scripts continued to show the loading message. |
| [Error reports hid the browser's version numbers](Interface-Bugs-Port-Error-Reports-Hid-The-Browser-Version) | Error reports replaced version numbers in the browser’s user agent with `[path]`. |
| [Confirmation dialogs stopped the desktop game with an ACL error](Interface-Bugs-Port-Desktop-Confirmation-Dialogs-Stopped-The-Game) | `tauri-plugin-dialog` replaced `window.alert` and `window.confirm` with blocked async IPC calls. |
| [The notice that a picture is in a frame never went away](Interface-Bugs-Port-Frame-Notice-Never-Went-Away) | The notice after Put in a frame... stayed over the game. |
| [The desktop loading screen overflowed small windows](Interface-Bugs-Port-Desktop-Loading-Overflow) | Reapplying page layout before the first room left extra padding and vertical overflow. |
| [Desktop File Manager could reject custom textures](Interface-Bugs-Port-Desktop-Texture-Folder) | The desktop resource table lacked a dedicated `Textures` folder beside `Palettes`. |
| [File Manager rejected every toy and clothing download](Interface-Bugs-Port-File-Manager-Closet-Imports) | The upload handler stopped at the Windows module header for supported toy and clothing files. |
| [Disabled pets remained in the running game](Interface-Bugs-Port-File-Manager-Live-Switches) | Unticking a folder saved its checkboxes without removing active pets from the running roster. |
| [Drawing toys and clothing with palette swaps](Interface-Bugs-Port-Item-Palette-Drawing) | Loose toys and garments could stop the game when the palette renderer looked for pet clothing records. |
