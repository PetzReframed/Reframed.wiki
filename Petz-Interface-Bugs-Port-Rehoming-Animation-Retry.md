# A waiting pet can stay on its saved portrait

The [picture service](Petz-Interface-Pet-Picture-Renderer) used to skip a folder whenever `set.json` existed.
The bot checks every listed picture, so a missing GIF could leave the bot unable to use the entire set.
The [service](https://github.com/PetzReframed/Reframed/blob/main/tools/petz/pet_picture/service.mjs) now checks the listed files and their lengths.
When animations are enabled again, it also replaces a still whose report shows every candidate was skipped
because of the set size. A still stays valid if the renderer tried the clips and rejected them.

An unavailable breed resource could take the same queue slot every pass. The service tries new work first
and moves blocked downloads to the back in attempt order. A full set that exceeded the time or heap limit
used to fail permanently. It now gets one smaller attempt with one animation under the same limits.

The [service tests](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/pet-picture-service.test.mjs) use a substitute drawing process
to check file loss, still-only sets, queue order and the retry limit across restarts.
