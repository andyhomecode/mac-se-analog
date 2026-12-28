# Mac SE analog

The FPGA, the wiring and the CRT. Read [PLAN.md](PLAN.md) first: it has the steps and the decisions. [DESIGN.md](DESIGN.md) says how it works. Keep both up to date.

- This project is separate from the server that draws the pictures (`mac-se-monitor`). Never change anything there, and don't read it
  unless explicitly asked, except for two parts: "Talking to the server" in `../mac-se-monitor/DESIGN.md`, and "The ESP32's code" in its `PLAN.md`. Read them before
  any work on the ESP32, and only them, since the files are long. Never keep a copy of them here.
- The ESP32 code that the Mac and the console share belongs in `mac-se-monitor`. Only what's special to the Mac goes here: SPI to the FPGA, the speaker, the pins.
- Work straight on `main`, no branches or pull requests. Commit and push only when asked.
- After any change in `fpga/`, run `make sim` there, then `make`. It takes about half a minute.
- Keep the interesting parts of the docs: research, traces, photos, mistakes. Move them if they're in the way, but don't cut them.
- Shrink photos to about 1400 pixels and strip their metadata before adding them.
- Use original Susan Kare Macintosh icons wherever one exists. Keep Apple's files out of git.

## This can hurt somebody, or an irreplaceable Mac

Say so again whenever a step comes near one of these:

- The CRT and the analog board hold a dangerous charge, even unplugged.
- J12 pins 6, 7 and 14 are −5 V, −12 V and +12 V. Any of them on our board will probably kill it.
- Never USB and J12's 5 V at the same time. Jumper JP1 comes off before a USB cable goes in.
- Never stop or glitch hsync while the Mac is on: it drives the high voltage, too.
