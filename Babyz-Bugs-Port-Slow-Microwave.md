# The microwave took too long

Heating a bottle, jar or bowl in the [Kitchen microwave](Babyz-Kitchen#microwave) took over ten seconds. The first beep, steam and cooling were all slow. The page used 14 updates per second because some game rules divide the frame count by 14 to count seconds.

The [original room timer](Babyz-Autonomous-Play#update-timing) requests a frame every 30 ms. The Kitchen's Host table uses `Host::RunAlways` at slot `+4` (Kitchen RVA `0xb5f4`). It calls the same slot of each sprite in the room (`Babyz.exe` VA `0x5e39cf`). The microwave's slot at Kitchen RVA `0xb178` leads to `0x3030`. Each call updates the food before checking and decrementing the two counters.

The [Kitchen controls](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/kitchen-fridge.mjs) now request 30 ms for the microwave, food temperature and steam. At that interval a cold meal starts steaming after 2.37 seconds and the cycle ends after 4.32 seconds. Leaving the Kitchen still stops the cycle and clears the steam.

The [control tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/kitchen-spoon.test.mjs) use a clock that advances by the requested delays. They check the sounds, light, first steam and cooling. The [room timer](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_garden.py) and [Kitchen](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_kitchen.py) comparisons trace the calls in a supplied installation. Actual frame rates in a running original game can vary.
