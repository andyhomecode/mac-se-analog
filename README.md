# Mac SE analog

The inside of the Mac: what takes a picture off the Wi-Fi and puts it on an original Macintosh SE's CRT, in place of its
logic board. An ESP32 gets the pictures, and an FPGA sends them to the analog board as the video of a 1987 Mac. The tube, the case and the power supply are
Apple's own.

![Look at this happy Mac SE](photos/2025-04-26-Mac-Logo-from-framebuffer-2.jpg)

**Status:** an FPGA has driven the CRT since April 2025. The design for the new board, a Tang Nano 20K, builds and is right to the dot in simulation.
The Wi-Fi part, and the link between the two chips, aren't built. See [DESIGN.md](DESIGN.md) for how it works and [PLAN.md](PLAN.md) for what's next.

> It started as an HDMI video card. That version worked, and it's archived, with its full build log, at the tag `hdmi-final`, here and
> [on GitHub](https://github.com/andyhomecode/mac-se-monitor/tree/hdmi-final).
> [Video of it running](https://youtube.com/shorts/68_aQ-0gMAc).

## Three projects

| | |
|---|---|
| [`mac-se-monitor`](https://github.com/andyhomecode/mac-se-monitor) | The server. Gets the data, draws the show, and sends it live to every screen |
| **`mac-se-analog`** | This one: the Mac's own screen |
| [`mac-se-keyboard`](https://github.com/andyhomecode/mac-se-keyboard) | The keypad with two knobs, and the little console with an LCD |

This was part of `mac-se-monitor` until December 28, 2026, and everything that was ever done to it there is in this one's history.

## What's here

- `fpga/`: the FPGA project (Tang Nano 20K). `make sim` tests it, `make` builds it, `make load` tries it on the board and `make flash` leaves it there,
  with [OSS CAD Suite](https://github.com/YosysHQ/oss-cad-suite-build) in `~/tools/`
- `hardware/`: schematic and [wiring list](hardware/WIRING.md) for the new board
- `docs/`: how the Mac's video works, and the build log
- `Gowin/macse-tang-20k/`: the 2025 FPGA project (Tang Primer 20K). Not only for reference: the simulation checks the new video against its timing
- `bram_initializer/`: turns a 512 × 342 BMP into the FPGA's power-on picture
- `reference-docs/`: Mac SE schematics and timing, Gowin manuals, scope captures of the working video signals
- `photos/`: the happy Mac, and the wiring

## How to drive a Mac SE's CRT

![Test pattern on the SE](photos/2025-04-26-test-pattern-1.jpg)

The analog board wants just three digital signals, and 3.3 V from an FPGA is enough.

- **[Driving the Mac's CRT](docs/driving-the-mac-crt.md):** the connector, the timing, oscilloscope traces, and what went wrong
- **[Build log](docs/build-log.md):** how it got here, late nights included
- **[Wiring for the new board](hardware/WIRING.md)**

![vsync, hsync and video on the oscilloscope](docs/images/scope-syncs-and-video.png)

## Disclaimer

This is an experimental project. Proceed with caution when modifying vintage
hardware. And remember kids, electricity kills. Be very, very careful around the CRT.
