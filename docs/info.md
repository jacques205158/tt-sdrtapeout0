<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This SDR readout captures serial I and Q samples on `ADC_D0` and `ADC_D1`. It drives the ADC chip select (`ADC_CS_N`) and serial clock (`ADC_SCLK`) in a 64-clock conversion frame. The readout computes instantaneous power as I² + Q² and pulses `POWER_VALID` when a new power sample is available.

The circuit averages groups of 64 power samples and correlates the averages against a quadrature reference selected by `BIN[4:0]`. It publishes a 13-bit score after each 64-sample correlation window.

- `PAGE = 0` exposes power bits 4–0 on `uo[7:3]` and score bits 7–0 on `uio[7:0]`.
- `PAGE = 1` exposes power bits 7–5 on `uo[5:3]` and score bits 12–8 on `uio[4:0]`. `NEW_TOGGLE` on `uio[5]` flips each time a score is published. `READY` on `uio[6]` goes high after the first score and stays high until reset.

## How to test

1. Open the [Wokwi project](https://wokwi.com/projects/482554281771835393) and start the simulation. Set the clock selector next to the Step button to the left for continuous clocking. Set the I-source selector to the left for the built-in 4 Hz signal.
2. Set only DIP switch 6 on to select bin 4. Hold RESET for at least one clock edge, then release it. Turn DIP switch 3 on to select page 1.
3. Watch the seventh score LED (`READY`) go high after the first result. Check that the sixth score LED (`NEW_TOGGLE`) changes state as new results arrive. The top five LEDs show the upper score bits, with bit 8 at the top.
4. Turn DIP switch 3 off to select page 0. The eight score LEDs now show the low score byte, with bit 0 at the top.

## External hardware

List external hardware used in your project (e.g. PMOD, LED display, etc), if any
