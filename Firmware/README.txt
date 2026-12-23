Arduinoboy Host Edition, ready-to-flash firmware

File: Arduinoboy-Host-Edition.uf2
Version: 1.3.7, TEST BUILD
Works on boards with or without the link buffer chip (74LVC125).
Status: Built 2026-12-22 from the 1.3.7 commit. New in 1.3.7: GPIO2 and GPIO3 set the clock direction of the link buffer chip (74LVC125) on the board with the buffer. This is not yet tested on hardware. Boards without the buffer leave GPIO2 and GPIO3 unconnected, so nothing changes for them. From earlier builds, the steady mode light and the mGB voice lights are tested on hardware. The LSDJ modes and the repeated key fix in LSDJ keyboard mode are not yet tested on hardware.

How to install
1. Short the FIRMWARE pads on the board and plug in USB-C.
2. A drive appears on your computer (usually named RPI-RP2). Drag the .uf2 file onto it.
3. The board restarts by itself and the lights run in order.

Built with arduino-pico 5.6.1, MIDI Library 5.0.2 and the edited libraries in Arduinoboy/libraries, board Waveshare RP2040 Zero, 240 MHz, USB Stack Adafruit TinyUSB.
