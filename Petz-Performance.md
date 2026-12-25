# Performance

[Documentation](Home) | [Petz 5](Petz)

Petz 5 runs game logic at its original update rate. These measurements show what takes time during start-up, simulation and drawing, and how much memory the browser holds over a long session.

| Page | Contents |
| --- | --- |
| [Ballz drawing cost](Petz-Performance-Ballz-Drawing) | Drawing costs for balls, lines and textures, including pen rotation, literal runs and frame publication. Explains why a pig family gets no in-between poses. |
| [Crowded-room update-cost experiments](Petz-Performance-Crowded-Room-Experiments) | Game-thread and helper tuning trials in a ten-pet Family Room: footsteps, actor lookups, scene searches, goal weighting and span batches. |
| [Helper-thread pet drawing](Petz-Performance-Helper-Thread-Drawing) | Experiments offloading pet rasterization and whole-pet drawing to helper threads and persistent drawing replicas. |
| [Memory](Petz-Performance-Memory) | Start-up allocations, mounted files, shared filesystem snapshots and when the browser releases the start-up payload. Includes memory measurements from long sessions. |
| [Native record access](Petz-Performance-Native-Records) | The cost of reading and writing native records in JavaScript. Covers pointer tokens, DWORD runs, interior projections, registration and field-by-field access. |
| [Simulation rate and smooth presentation](Petz-Performance-Presentation) | Timer pacing, game speed and why frames are published within each update. Covers interpolation of movement and poses, the drawing worker and motion capture. |
| [Profiling and rejected optimisations](Petz-Performance-Profiling) | Room-by-room profiles before and after optimisation, the crowded-room measurement plan, reference timings on a quiet machine and reasons for rejecting or deferring individual changes. |
| [Release build](Petz-Performance-Release-Build) | Module changes and lockstep checks against the standard build. The release build is opt-in because benchmarks showed a gain in Node and none in Edge. |
| [Start-up time](Petz-Performance-Startup) | Time from Start to the first update, including bundle decoding, room loading and native initialisation. |
| [Update cost: the Case and refresh checkpoints](Petz-Performance-Update-Cost-Case) | The cost of drawing the Case and taking idle refresh checkpoints, measured alongside goal requests, garbage collection and start-up in pig and bunny sessions. |
| [Update cost: record reads, the memory layer, pose geometry and the tick](Petz-Performance-Update-Cost-Records-And-Memory) | Timings for record reads, heap access, actor construction, pose geometry, Ballz draw order and world checkpoints before the drawing kernels were introduced. |
| [Update cost: collection pauses, goal requests, the heap layer and worker sound](Petz-Performance-Update-Cost-Longest-Updates) | Sources of long updates include collection pauses, goal requests, snapshot copies, Fudger stores, raw frames, Ballz lines and worker sound starts. Includes worker timings under load. |
| [Update cost: poses, physics, scripts and sound](Petz-Performance-Update-Cost-Pets-And-Dispatch) | Time spent on the pose cache, Alpo physics, PopScript, idle Mouse updates, calls between ported routines, footsteps, footprints and sound. |
| [Update cost: scenes and weather](Petz-Performance-Update-Cost-Scenes-And-Weather) | Outdoor room timings compared with the Family Room. Covers weather particles, sprite passes, region updates and scene searches. |
| [WebAssembly pixel kernels](Petz-Performance-Wasm-Kernels) | How the browser loads WebAssembly for display conversion and motion comparison, which page policy it needs and when it falls back to JavaScript. Includes benchmark results. |

## Bugs

For defects across all Petz 5 systems, see the [original-game bug index](Petz-Original-Game#bugs-of-the-original-game).

### Port

| Bug | Summary |
| --- | --- |
| [Scene list growth bypassed a replacement pointer writer](Petz-Performance-Bugs-Port-Scene-Vector-Writer) | Direct stores skipped the remaining callbacks after the first slot. |
| [Compressed packets were missing from the transfer memory budget](Petz-Performance-Bugs-Port-Compressed-Packet-Memory-Budget) | Admission counted reconstructed files without the compressed inputs held alongside them. |
| [The banner's text was drawn in full for every changed rectangle](Petz-Performance-Bugs-Port-Banner-Text-Redrawn-For-Every-Changed-Rectangle) | Each raindrop crossing a tip banner redrew the banner's whole text. |
| [A toy in the air slowed the weather rooms nearly to a stop](Petz-Performance-Bugs-Port-Things-In-The-Air-Slowed-The-Weather-Rooms) | Scene order took its slow path while a toy was in the air. |
| [Part of the Case panel was drawn outside its sliding layer](Petz-Performance-Bugs-Port-Case-Panel-Drawn-Outside-Its-Sliding-Layer) | Motion capture clipped without the native surface origin. |
| [An already locked texture could leave a pose without its pixels](Petz-Performance-Bugs-Port-Locked-Texture-First-Pose) | A nested lock reused a pointer that the replica had not received. |
| [An interrupted cache write could stop startup](Petz-Performance-Bugs-Port-Cache-Stream-Startup) | Streaming a large download into the browser cache could leave an interrupted entry that stopped startup. |
