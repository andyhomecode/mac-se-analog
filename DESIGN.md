# Mac SE analog: design

Started 2026-12-22, in `mac-se-monitor`. For status and next steps, see [PLAN.md](PLAN.md).

## Why not HDMI any more

- The input resolution was too high, so it had to be scaled or cropped.
- Modern Linux/Mac/Windows desktops draw everything gray and anti-aliased.
  Turned into 1-bit, that looks bad.
- If we draw every pixel ourselves at 512 × 342, 1-bit, it can be as crisp as an
  original Mac.

## How it goes together

    thinkcentre  --Wi-Fi-->  ESP32-S3  --SPI-->  FPGA  --buffer-->  analog board, CRT
    draws                    keeps the           two frame buffers,
    everything               picture up to date  Mac video timing

| Part | Does | Doesn't |
|---|---|---|
| **thinkcentre** | Everything about what's on the screen. It's the `mac-se-monitor` project | |
| **ESP32** | Holds the stream open, keeps the picture up to date, and sends it to the FPGA. Plays the sounds. Draws only one thing itself, what's wrong when there's no server | Render scenes, process data, or keep pictures for later |
| **FPGA** | Receives frames over SPI into a back buffer, swaps at vertical sync, generates Mac video, wanders the picture against burn-in | Sprites or effects, at least at first |

Changing how something looks should only ever mean changing server code.

## The ESP32

**How it talks to the server isn't here.** It's in one place, in the server's project, under "Talking to the server":
[DESIGN.md](../mac-se-monitor/DESIGN.md#talking-to-the-server). Read that first, and don't copy it here.

The Mac is one of three screens that all work the same way, with the web page and the console. So most of the ESP32's code is written once, in `mac-se-monitor`, for the Mac and the console alike:
Wi-Fi, the stream, the sounds, and what to show when something's wrong. It isn't started. What belongs here is only what's different about the Mac:

- **Showing a picture:** the whole frame over SPI, 21,888 bytes, when the FPGA says it's ready.
- **Making a sound:** the Mac's own speaker, through a small amplifier. See [the plan](PLAN.md#the-speaker).
- **Which pins** everything's on: [hardware/WIRING.md](hardware/WIRING.md).
- **No knobs or buttons.** The keypad talks to the thinkcentre.

It loses power with the Mac. When it's back it opens the stream again, and the first message is always a whole picture.

## The numbers

- **Frame:** 512 × 342 × 1 bit = 175,104 bits = 21,888 bytes.
- **Refresh:** 15.6672 MHz / (704 × 370) = 60.15 Hz, 16.6 ms per frame. The
  current clock is close to this, not exact.
- **SPI, one data line:** 17.5 ms per frame at 10 MHz, 8.8 ms at 20 MHz, plus
  overhead. 10 MHz is enough for 30 fps. 4-bit SPI is there if we need it.
- **FPGA block RAM:** 828 Kbit. One frame takes about 11 of 46 blocks at 1 bit
  wide, so two buffers take about 22.
- **ESP32 with 8 MB of PSRAM:** a picture is 22 KB and all the sounds 1.9 MB, so there's plenty of room.
- **From a knob to the CRT:** about 40 to 110 ms, we think, typically 70. The SPI link is 18 of those, and waiting for vertical sync, then the beam, 0 to 33.

## Hardware

- **FPGA: Tang Nano 20K**, replacing the Tang Primer 20K. Same class of chip and
  same block RAM, on simple pin headers. No need for more LUTs: buffering uses
  block RAM. The Nano's 8 MB of in-chip
  SDRAM stays unused.
- **ESP32-S3 N16R8** (16 MB flash, 8 MB PSRAM; two clone boards) with an external antenna connector, so the antenna can
  sit away from the CRT and the metal chassis.
- **74AHCT125** buffer: 3.3 V to 5 V for video, hsync and vsync. (The FPGA
  drove the Mac directly at 3.3 V before and it worked; this is for margin and
  protection.)
- **Hand-wired perfboard**, modules in sockets. No custom PCB.

### Connections

| From | To | Signals |
|---|---|---|
| ESP32 | FPGA | SPI clock, data, chip select, ground |
| FPGA | ESP32 | vsync / ready for next frame |
| FPGA | J12, through the buffer | video, hsync, vsync, ground |
| J12 | both modules | +5 V |

J12 pins: grounds 1–5 and 8, video 9, hsync 10, vsync 11,
+5 V 12 and 13, +12 V 14. **Pins 6 and 7 are −5 V and −12 V.**

Pins are chosen: see [hardware/WIRING.md](hardware/WIRING.md) for the schematic and wiring list.

### Wiring rules

Long, unshielded wires ruined the HDMI signals, so:

- SPI wires under about 2 inches, with a ground wire beside the clock.
- About 33 Ω in series with clock and data, at the ESP32 end.
- 0.1 µF at the buffer's power pin.
- Start SPI at 10 MHz, then raise it.
- Keep it all away from the CRT's high voltage.
- Avoid the Nano's boot and flash pins. On the Primer, the HDMI clock on R9
  (FASTRD_N) stopped the FPGA booting.
- Never connect USB while J12 powers the boards: the Nano has no diode between them.
  Take jumper JP1 off first.

## FPGA changes

- **Keep:** `mac_se_timing_generator.v`, and reading the framebuffer on the Mac
  pixel clock.
- **Remove:** HDMI/RGB input, scaler, crop, `scale_crop` switch.
- **Add:** SPI receiver on the framebuffer's write port, second buffer, swap at
  vertical sync, vsync/ready output.
- **Regenerate for the Nano:** pin assignments, clock/PLL and block RAM modules.
- **Keep the smiling Mac** as the power-on image until the first frame arrives.

## Blanking and burn-in

- **Small wandering:** the FPGA's job, always on (`fpga/src/mac_video.v`). The whole picture moves one pixel
  every 2 min 16 s, between pictures, over 9 places across and 5 up. It softens edges and text; it
  can't save solid white areas like the menu bar. Only the picture moves, never the syncs. It never goes lower than
  the 2025 position, which already ends on the frame's last line.
- **Bigger changes** are the server's job: it hides the menu bar now and then, and changes what's on.
- **Short blanks:** the server sends black frames, but **never stop hsync or vsync**. In
  compact Macs hsync also drives the high-voltage circuit, so stopping or
  glitching it can stress old parts.
- **Off at night and when nobody's around:** a smart outlet cuts power to the
  whole Mac, which also rests the tube's heater. The server will switch it.

## What the tube is like

- **No flickering grays.** The phosphor fades almost at once, so a lit pixel
  flashes 60 times a second. Lighting it every other refresh to fake gray drops
  that to 30, which is visible.
- **30 fps animation is fine:** each frame is shown twice, so lit pixels still
  flash at 60.
