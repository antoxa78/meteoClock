# Mhz19 2.0.2 — patched for meteoClock

This is the upstream **Mhz19 2.0.2** library by Eduard Malokhvii with
changes required by the meteoClock firmware:

1. `src/Mhz19.cpp` — `getCarbonDioxide()` reads the reply with
   `readBytes()`, which waits for the reply itself. The previous version
   waited up to 200 ms for the first byte and then read a fixed 9-byte
   packet. The firmware now sets a 200 ms Stream timeout, so a missing
   sensor cannot block the main loop for a second.
2. `src/Mhz19.cpp` — the receive buffer is flushed before each command.
   A partially received packet used to leave every following reply shifted
   by a few bytes; after that all checksums failed and CO2 stayed `---`
   until the Arduino was rebooted. Flushing lets the next request recover.
3. `src/Mhz19.cpp` — `sendCommand()` also flushes the input and checks that
   all 9 response bytes arrived before validating the checksum.
4. `src/Mhz19.h` — `MHZ19_PREHEATING_DURATION` is **0** instead of 180000.
   The sensor is powered continuously in meteoClock, so the library’s
   3-minute software preheat is unnecessary; without this the display shows
   `-1` after every Arduino reset.

Wiring used by meteoClock v1.8:

- `D2` = Nano RX ← sensor **Tx**
- `D3` = Nano TX → sensor **Rx**

(Note: this is the opposite of the original `scheme2-5.jpg`; the actual
working wiring was verified on the bench.)

To install this patched library in the Arduino IDE, copy this directory to
`~/Arduino/libraries/Mhz19` (or point the sketchbook `libraries` path at the
project’s `libraries` directory).
