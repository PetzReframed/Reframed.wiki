# The sink and refrigerator ran slowly

The [Kitchen sink](Babyz-Kitchen#sink-and-windows) took almost a second to drip after the last faucet closed. Even with the refrigerator door open, the [compressor](Babyz-Kitchen#the-compressor) waited at least 26 seconds for its first chance to start.

The page treated 14 frames as one second of elapsed time. The [original shell](Babyz-Autonomous-Play#update-timing) requests a frame every 30 ms. The Kitchen updates its sprites first, including the water. At Kitchen RVA `0x4555` it divides the frame count by 14. A nonzero remainder sends it straight to the faucets at `0x4735`. A zero remainder lets it check the compressor first.

The [sink](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/kitchen-sink.mjs) now advances every 30 ms and plays the drip 13 frames after shutoff, a delay of 390 ms. The [refrigerator](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/kitchen-fridge.mjs) checks the doors every 420 ms. With either door open the first chance comes after 26 checks, or 10.92 seconds. Leaving the room cancels the pending drip and stops the motor sound. Returning resumes the compressor checks on the original schedule.

The [sink](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/kitchen-sink.test.mjs) and [refrigerator](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/kitchen-fridge.test.mjs) tests track the requested delays and exercise both controls across room changes. The [Kitchen comparison](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_kitchen.py) checks the original update calls and counter tests. Actual playback can take longer under load.
