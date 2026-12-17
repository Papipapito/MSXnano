# MSXnano — MSX2+ FPGA Core for Tang Nano 20K

**MSXnano** is an open-source MSX2+ FPGA implementation for the Tang Nano 20K (Gowin GW2AR-18). It runs a complete MSX2+ system — Z80 CPU, V9958 VDP with HDMI output, SCC/OPLL sound, SD card with Nextor, USB keyboard, joystick and mouse, and optional WiFi — entirely on the FPGA, with no original MSX hardware required.

> 📖 Project page, install guides and community: **[msx.barcelona](https://msx.barcelona)**

> **Project status: v2.1.1** ([`v2.1.1`](https://github.com/Papipapito/MSXnano/releases/tag/v2.1.1)): the MSXnano board, updates from
> MSX-DOS with `MXUPDATE.COM`, a sorted SD browser and a faster CPU read path; the core still fills ~89 % of
> the GW2AR-18, so no larger features fit. Everything that
> works is documented; everything that was left out is listed, with the reasons, in
> [docs/tecnica/09-pendientes.md](docs/tecnica/09-pendientes.md). Larger features live on
> in [MSXimus](https://github.com/Papipapito/MSXimus) (Tang Console 60K).

## Features

* Z80 with authentic MSX timing (per-M1 wait state, ~100% of real MSX speed)
* V9958 VDP with HDMI output
* MSX2+ BIOS · 4 MB mapper · 2 MB Megaram SCC · RTC
* PSG · OPLL · SCC+ (×2) · stereo
* SD card with **Nextor 2.1.4**, boot menu and file browser
* **USB keyboard, joystick and MSX mouse** through an RP2040 companion
* **Turbo** — Panasonic WSX protocol at an exact 5.369318 MHz
* Optional **WiFi** (MSX UNAPI) via ESP-01S, or an **ESP32-C6** that adds a status screen

---

## What's new in v2.1

- **The SD browser is sorted**: folders first, then ROMs and disks together, alphabetical and
  case-insensitive. Hidden and system files stay out of the list (Windows' `System Volume
  Information`, the `.Trashes` and `._name.rom` a Mac leaves behind). A folder holds up to 112
  entries; if there are more, the counter ends in `+` (`112/112+`). On the gamepad, left and
  right (page jumps) now count once per press.
- **A faster CPU read path**: the read multiplexer is a tree instead of a 31-deep chain, with
  exactly the same priority (proven with a formal equivalence check). The CPU clock now closes
  on 6 placements out of 6, against 3 out of 6 before; this build runs at 62.5 MHz for the
  54 MHz it needs.
- **BIOS packs in English** as well as Spanish: four packs, English or Spanish menu, Nextor
  2.1.4 or 3.
- Settings shows **2.1** as the FPGA version. The RP2040 and ESP32-C6 firmwares do not change.

## What's new in v2.0

### 🎛️ One BIOS, and the menu is now an option

There used to be two BIOS builds — one that booted straight to MSX, one with the SD
browser — so you had to pick which one to flash. There is now **a single BIOS** and the
menu is a **setting**: press **S** at boot, tick *Menu al arrancar*, `Save & Restart`.
Untick it and you are back to booting straight into MSX. The choice is stored in flash.

### 📥 Downloads from the boot menu (File-Hunter)

With WiFi connected, press **F** in the browser to search and download ROMs and disk
images straight to the SD card, without a PC.

### 🕹️ RP2040 companion — better keyboards, and an MSX mouse

The onboard **BL616 is no longer needed**. USB keyboard, joystick and mouse are now served
by an **RP2040-Zero** over a single wire. The core has no BL616 path since v2.0, so the
`.ini` and firmware in [`fpga/bl616/`](fpga/bl616/README.md) only apply to v1.9 and earlier.

This removes the biggest compatibility headache of the previous versions: Tang Nano 20K
boards made since 2024 (marked **`3921`**) ship a BL616 in a secure-boot state that often
could not run the companion firmware, leaving you **without a keyboard** and needing an
external M0S Dock. **With the RP2040 that problem is gone** — every board behaves the same.

And it adds what the BL616 never did: a **real MSX mouse**, from any USB mouse.

### 🖥️ Optional companion screen

Alongside WiFi you can fit an **ESP32-C6 with a 240×240 LCD** that shows connection
status, the clock and whether Turbo is on — plus the classic MSX boot logo. The
**ESP-01S** is still supported if you only want WiFi.

---

## Builds

The same core (`.fs` 2.1.1) runs in two setups. Only **the RP2040-Zero firmware and its wiring**
change:

| Build | USB host | Firmware | Notes |
|---|---|---|---|
| **Hand-wired** | RP2040-Zero wired to pin 31 | `rp2040_keyboard_zero.uf2` | Keyboard, pad or mouse on its USB-C, or through a hub. Optional ESP32-C6 or ESP-01S |
| **MSXnano board** ([MSXnano-Boards/carrier](https://github.com/Papipapito/MSXnano-Boards/tree/main/carrier), rev B) | RP2040-Zero in its socket, 3 USB-A | `rp2040_keyboard_placa.uf2` | No wiring, no hubs. ESP32-C6 on J4 or ESP-01S on J6 |

---

## 🔌 Wiring

All three companions are **optional and independent**. The core boots and runs with none
of them (you just get no keyboard, so fit the RP2040 at least).

### FPGA ↔ RP2040 (keyboard, joystick, mouse)

| RP2040-Zero | Tang Nano 20K | Notes |
|---|---|---|
| **GP15** (TX) | **pin 31** | PIO-UART, 115200 8N1 |
| GND | GND | common ground |
| VBUS | 5V | powers the Zero |

Plug the USB keyboard, gamepad or mouse into the Zero's own USB-C port (a hub works).

On the MSXnano board this is already routed. Firmware: **`rp2040_keyboard_zero.uf2`** for the Waveshare **RP2040-Zero**
(or **`rp2040_keyboard_placa.uf2`** on the MSXnano board) — both in the release. Source
and the same binaries are in [`fpga/rp2040/`](fpga/rp2040/) (there the Zero one is named
`rp2040_keyboard.uf2`).

### FPGA ↔ ESP-01S (WiFi only)

| ESP-01S | Tang Nano 20K |
|---|---|
| RX | **pin 27** |
| TX | **pin 28** |
| VCC | 3.3V |
| GND | GND |

### FPGA ↔ ESP32-C6 (WiFi + status screen)

The C6 replaces the ESP-01S on the same UART and adds one wire for the Turbo indicator.

| ESP32-C6 | Tang Nano 20K | Signal |
|---|---|---|
| **GPIO17** (RX) | **pin 27** | FPGA → C6 |
| **GPIO16** (TX) | **pin 28** | C6 → FPGA |
| **GPIO3** | **pin 29** | Turbo status |
| GND | GND | common ground |

**With the Placa MSXnano** (connector J4 `5V · GND · NC · TX · RX · TURBO`): the board's **TX** pin
goes to the C6's **GPIO17** and **RX** to **GPIO16**; **TURBO** to **GPIO3**, **5V** to 5V and **GND**
to GND. The board's TX and RX are the FPGA's: do not cross them.

Board: Waveshare **ESP32-C6-LCD-1.3**. Firmware: **[ESP32-for-FPGA](https://github.com/Papipapito/ESP32-for-FPGA)**.

---

## 💾 What to flash

Everything is attached to the **[v2.1.1 release](https://github.com/Papipapito/MSXnano/releases/tag/v2.1.1)**.

| Step | File | Address | Tool |
|---|---|---|---|
| 1 | `msxnano_v2.1.1.fs` | `0x000000` | [Gowin Programmer](https://www.gowinsemi.com/en/support/download_eda/) — External Flash mode |
| 2 | **One** pack: `pack_bios_msxnano.bin` (Spanish menu, Nextor 2.1.4, recommended), `pack_bios_msxnano_en.bin` (English menu), `pack_bios_msxnano_nextor3.bin` / `pack_bios_msxnano_en_nextor3.bin` (Nextor 3.0, in MSX SD Maker choose *Nextor 3.0 final*) | `0x200000` | Gowin Programmer — *exFlash C Bin Erase, Program thru GAO-Bridge* |
| 3 | `rp2040_keyboard_zero.uf2` (RP2040-Zero wired by hand) **or** `rp2040_keyboard_placa.uf2` (MSXnano board) | — | Drag onto the Zero's `RPI-RP2` drive (hold BOOTSEL while plugging in) |
| 4 | `firmware_esp32c6_v3.8_merged.bin` | `0x0` | `esptool` — only if you fit the ESP32-C6 (the ESP-01S uses the ducasp UNAPI firmware). It erases the saved WiFi settings |
| 5 | `MXUPDATE.COM` | on the SD card | Run it from MSX-DOS to update the core and the pack later on |

> The BIOS packs bundle the MSX2+ BIOS, sub-ROM, kanji, MSX-MUSIC, Nextor, the WiFi ROM,
> the boot menu and the config block. The system ROMs in them are copyrighted by their
> owners. Flashing a pack resets the saved Settings.

### The SD card

The best way to prepare the microSD is **[MSX SD Maker](https://github.com/Papipapito/SD_Maker)**,
a Windows and macOS program that splits the card into 2 or 4 GB FAT16 partitions the way Nextor's FDISK does, copies Nextor 2.1.4 or 3
(to match your pack), SofaRun, Multi Mente and a set of utilities, and writes the `AUTOEXEC.BAT` that mounts the other
partitions as C:, D:… Nextor cannot read FAT32, so MSX-DOS needs FAT16.

---

## Keyboard

| MSX key | USB key |
|---|---|
| **GRAPH** | Left Alt, or either **Windows** key |
| **CODE / KANA** | Right Alt |
| **STOP** | F12, or Scroll Lock |
| **SELECT** | End |
| **CAPS** | Caps Lock |
| **F6–F10** | F6–F10 — sent as SHIFT+F1..F5, exactly as on a real MSX |
| F1–F5, arrows, HOME/INS/DEL, ESC/TAB/BS/RETURN | 1:1 |

**F11** toggles Turbo on the fly. It can also be set at power-on from **Settings**
(*Boot Turbo*) or by software through the Panasonic ports `$40/$41` (software wins if
both change it in the same cycle).

---

## Slot map

![MSXnano MSX2+ slot map / memory layout for the Tang Nano 20K FPGA core](/pics/mapa_slots4.png)

The layout is fixed by design: **Megaram in slot 2**, SD in **3-2**. SofaRun detects the
Megaram automatically; other software may need it set by hand.

---

## Hardware: case & bill of materials

* Parts list: [`docs/BOM.md`](docs/BOM.md) (spreadsheet: [`docs/MSXnano_BOM.xlsx`](docs/MSXnano_BOM.xlsx)).
* 3D-printable case: [`case/`](case/README.md) — a Bambu Studio project with every part,
  plus the STLs. Two top-left lids: one with a window for the ESP32-C6 screen, one plain.

> The 3D case is based on [this Thingiverse design](https://www.thingiverse.com/thing:4066021), which served as the inspiration and starting point for our improved version.

---

## 📚 Documentation

Full documentation (in Spanish) is in [`docs/INDICE.md`](docs/INDICE.md):

| | |
|---|---|
| [`docs/manual/`](docs/manual/01-que-es.md) | **User manual** — install, SD card, boot menu, ROMs and mappers, keyboard/mouse/joystick, WiFi and File-Hunter, audio/video/turbo, case, troubleshooting |
| [`docs/mxupdate/`](docs/mxupdate/MXUPDATE_manual_EN.pdf) | **MXUPDATE 1.10 manual** (PDF: [English](docs/mxupdate/MXUPDATE_manual_EN.pdf), [Spanish](docs/mxupdate/MXUPDATE_manual_ES.pdf)) — updating the core and the pack from MSX-DOS |
| [`docs/tecnica/`](docs/tecnica/01-arquitectura.md) | **Technical reference** — architecture, I/O ports, memory maps, the BIOS pack, the RP2040 protocol, synthesis and timing (why nothing more fits), simulation, changelog, open items |
| [`docs/historico/`](docs/historico/README.md) | Index of bug-hunt reports, design documents and retired code kept in the tree |

## Credits

This project is based on the work of **jabadiagm** ([MSXgoauldSD_tn20k](https://github.com/jabadiagm/MSXgoauldSD_tn20k)), licensed under **GPLv3**.

It is a standalone FPGA implementation that does not rely on the original physical MSX hardware, so all hardware-related files (PCB, MSX interface, schematics) have been removed.

**Claude (Anthropic)** collaborated on this project.

---

## Community & links

- 🌐 Project page & guides: [msx.barcelona](https://msx.barcelona)
- 🐙 Other MSX FPGA projects: [github.com/Papipapito](https://github.com/Papipapito)
- 🗣️ Barcelona MSX community: [AAMSX](https://www.aamsx.com)
