# Plan and notes

What's next, what's done, and what we've learned. The design itself is in
[DESIGN.md](DESIGN.md), and the wiring in [hardware/WIRING.md](hardware/WIRING.md).

Last updated 2026-12-28.

**Priority: the core first.** Get any picture from the server to the CRT, reliably. The server is way ahead: it has 94 scenes, and
nothing but a web page to show them on.

## Where things stand

**Start here next: the SPI protocol (step 2).** It needs no hardware.

| Part | Status |
|---|---|
| Mac video timing in the FPGA | Worked on the real CRT in 2025, on the Primer. Moved to the Nano: passes simulation and builds |
| SPI receiver, two frame buffers | Not started |
| ESP32: the shared code | Not started. It'll be in `mac-se-monitor`, for the console too |
| ESP32: the Mac's own part, SPI and the speaker | Not started |
| Carrier board | Schematic and wiring list done. Not built |
| Parts | All ordered or on hand, as of 2026-12-22 |

## Before the parts arrive

Nothing here needs hardware.

- [x] **1. Set up tools.** OSS CAD Suite (2026-12-22) is in `~/tools/oss-cad-suite`: simulator, builder and
      USB loader. PlatformIO was already here.
- [ ] **2. Write down the SPI protocol.** How a frame starts and ends, how to
      say "show it", and what happens to a broken one. Keep it tiny. **"Show it" carries a transition number
      and a length in frames** from the start, so transitions fit later without changing the protocol. 0 is
      a plain cut, and the only one the core needs; a number it doesn't know should also be a cut.
- [ ] **3. FPGA core, in simulation.** SPI receiver, two buffers, swap at vertical sync,
      ready signal.
      *Done when:* frames from the server (`/screen.bin` is one, ready to use) sent into the simulated SPI pins come out of the video pin
      pixel for pixel, sync timing matches the current design, a swap never tears, and a
      cut-off frame leaves the old picture up.
- [x] **4. Nano project.** `fpga/`: the Happy Mac alone, with new pins, clock and memory. Builds in 15 s, meets
      timing (120 MHz possible, 15.66 needed), and uses 1% of the logic and 10 of 46 block RAMs.
      In simulation all 175,104 pixels are right. Not yet run on a real board.

The ESP32's code, up to a pretend one on a PC, is planned [in the server's project](../mac-se-monitor/PLAN.md#the-esp32s-code), since the console uses it, too.

## When the parts arrive

Each step uses only things already proven by the one before.

- [ ] **5. Nano alone, on USB.** Happy Mac build. Scope hsync, vsync and video against
      `reference-docs/oscope-saves/`.
- [ ] **6. ESP32 alone, on USB.** Check PSRAM size, 5 V input, printed pin labels, Wi-Fi.
- [ ] **7. ESP32 to Nano, short jumpers, no Mac.** Test patterns at 10 MHz, then faster. Needs a way to
      see errors, such as a checksum light on the Nano.
- [ ] **8. Build the carrier board** and do the checks in [WIRING.md](hardware/WIRING.md#checks-before-the-mac).
- [ ] **9. On the CRT.** Happy Mac first, then a still, then the live stream at 30 fps. Needs the shared ESP32 code.
- [ ] **10. Inside the case.** Wi-Fi with it closed, J12's 5 V under load, then a week of running.

## The speaker

Asked for on 2026-12-24: the Mac's own speaker, starting with the Beep. The server's part is done and the web page plays the sounds; the Mac's speaker isn't started.

- **Where it plugs in:** the SE's speaker goes to the logic board, not the analog board (service guide, volume 1, page 2), so with our
  electronics in place of the logic board nothing else drives it. Measure it before choosing an amplifier: resistance, and which wire is which.
- **The right tool is the ESP32, with a small I2S amplifier** such as a MAX98357A. It can play recordings, so it can do any sound: the
  real Beep, Boing, Clink-Klank, Monkey and Sosumi, a modem dialing for the news, a click for the knob. It already gets
  things over Wi-Fi and has the memory. It needs three free pins, 5 V and ground. They aren't on the schematic yet.
- **The FPGA could only do the Beep simply:** a square wave from a counter, on one pin, through a transistor and a capacitor. It's the
  most like 1984, and has perfect timing, but any other sound would need memory and a player. Keep it as a quick first test.
- **Never drive the speaker straight from a pin** of either one.
- **What to play and when** comes with the pictures: see [Talking to the server](../mac-se-monitor/DESIGN.md#talking-to-the-server). It has to mix up to five sounds at once. Getting and mixing them is the shared code's job; this
  project's is the wire to the speaker.
- *Done when:* an urgent message beeps on the real speaker as its box opens.

## Things the spare FPGA room could do

The core needs about 22 of 46 block RAMs and very little logic. None of these need new hardware.

- **Real grays.** Light a pixel for part of its time slot, so it glows dimmer: no flicker, no dither. An SE
  never could. Unknown: whether its video circuit is fast enough. A scope experiment.
- **Transitions at 60 fps** (we want these: first after the core works; the look is settled in the server's
  `bs-mac-display-service/transitions.py`: window zooms, plus HyperCard effects for full-screen scenes, no fades), done by the FPGA from the two frames it already holds. Inspiration: the gallery in
  [Decker](https://beyondloom.com/decker/transitions.html#gallery), a modern take on HyperCard. Each of its
  transitions is a small function of the old picture, the new one, and how far along it is (0 to 1). For us they fall into two kinds:
  - *Choose, per pixel, old or new:* wipes, boxes, blinds, slits, dissolve, melt, circle, clock, star, heart. The
    FPGA only needs a rule on x, y and time. Wipes, boxes and blinds are just comparisons, so start there.
  - *Move or squash the pictures:* slides, stretches, rotates, page turns. The FPGA reads from a different address.
  - Loading the next frame during a transition would take a third buffer: about 33 of 46 block RAMs.
- **Sprites:** toasters or a plane gliding at 60 fps over a still background, for almost no data.
- **Self-running art,** such as Conway's Game of Life. Also a good fallback when the network is down.
- **Longer loops** in the Nano's 8 MB of SDRAM, about 380 frames.

Transitions, sprites and loops were thought of before the live stream, which has no way to ask for them. They'd be special to this one screen, and the rule now is
[one design for every screen](../mac-se-monitor/DESIGN.md#one-design-for-every-screen), so they'd need a change there first.

## Open questions

- Is the Wi-Fi inside the Mac good enough for the live stream? If not, try a short delay first.
- Can J12's 5 V supply both boards, including Wi-Fi peaks?

## Decisions

2026-12-22 unless marked.

- **Not HDMI.** Modern desktops look bad in 1-bit, so we draw every pixel. The old version is at tag `hdmi-final`.
- **Server draws, ESP32 passes it on, FPGA displays.** Looks change without reflashing anything.
- **SPI, one data line,** starting at 10 MHz. Fast enough for 30 fps.
- **Tang Nano 20K** instead of the Primer: same block RAM, simple headers.
- **Hand-wired perfboard,** not a custom PCB.
- **Straight to the Nano.** An earlier plan tested the link on the Primer first.
- **Open-source FPGA tools** (Yosys, nextpnr, Apicula) instead of Gowin's. Free Gowin Education for Linux is the fallback.
- **Power from the Mac's 5 V,** with jumper JP1 to break it for USB.
- **Smart outlet for blanking.** Short blanks are black frames; the syncs never stop.
- **One design for every screen, and no clips** (2026-12-28). The Mac shows the same live stream as the web page and the console. The server doesn't make anything ahead of time for the ESP32 to keep.
- **Its own project** (2026-12-28), moved out of `mac-se-monitor` with its history. The shared ESP32 code stays there, next to the server it talks to.

## Keeping the docs

When updating the README and other docs, **keep the interesting parts**: how the FPGA talks to the Mac's
analog board, the research, the testing, the oscilloscope traces, the photos, the mistakes. Move them
if they're in the way, but don't cut them. They live in `docs/`. Add new traces and findings as we go.

Before adding a photo, shrink it to about 1400 pixels and strip its metadata. Phone photos are 4 MB each and
carry GPS coordinates.

## Notes

- 27 MHz × 29 / 50 gives 15.66 MHz, within 0.05% of the Mac's pixel clock.
- The 2025 video code lost the last two pixels of every line. Fixed in `fpga/src/mac_video.v`.
- J12 pins 6 and 7 are −5 V and −12 V, not "nc" as the old README said. That's from the
  SE/30 diagram and Trammell Hudson's measurements on an SE.
- The Nano has no diode between USB and its 5 V pin.
- Nano pins 71–76 and 86 are shared with its USB chip.
- GPIO35–37 on the ESP32 belong to the PSRAM.
- `main.v` in `Gowin/` still has a leftover `assign J16 = scale_crop;`. It goes away with the HDMI code. Only if the HDMI version is used again: check how that
  scale/crop switch is wired. The comment in `main.v` says pull-down, but `macse-tang-20k.cst` sets `PULL_MODE=UP`.
- Lessons from the HDMI version are in [docs/driving-the-mac-crt.md](docs/driving-the-mac-crt.md).
