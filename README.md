# Emulators for the Olimex ESP32-P4-PC

76 old and new computers and consoles, emulated on a small board that plugs into a monitor and a USB keyboard. Each one also runs on a Linux or Windows PC.

**For additional systems, or bug fixes, contact paul AT robsons.org.uk**

## The launcher

The launcher lets the board hold up to seven emulators, with a menu to choose between them. **It has none in it to begin with** : its seven slots are empty, and you fill them with the ones you want. It is only for the board. Every system here can go in a slot but the Lisp machine, which is too big.

### [Download the launcher](https://github.com/esp32-systems/loader/releases/latest)

**To install it** (it replaces the emulator that is on the board now ; the SD card isn't changed) :

1. Download `loader-board.bin` from the link above, and [esptool](https://github.com/espressif/esptool/releases) for your computer. Put them in the same folder.
2. Connect the board's USB-C socket to your PC.
3. In a terminal in that folder, type `esptool write-flash 0 loader-board.bin` (`./esptool` on Linux or a Mac). The board restarts, and shows the launcher's menu, with seven empty slots.

**Or install it from a web page**, with nothing but the file to download. It needs Chrome or Edge on a PC or Mac :

1. Download `loader-board.bin`, and connect the board's USB-C socket to your PC.
2. Open [Espressif's web page](https://espressif.github.io/esptool-js/), press Connect under "Program", and choose the board in the list.
3. Set the Flash Address to `0x0`, choose `loader-board.bin` as the file, and press Program.
4. When it has finished, press the board's reset button.

**To put an emulator in a slot** :

1. In the menu, hold Ctrl and press the slot's number, 1 to 7. A list of the emulators appears.
2. Go to the one you want with Up and Down, or press its first letter.
3. Press Return. It goes into the slot, and the bar at the bottom shows how far it has got.

Those with a version number are on the SD card already. Those that say GitHub are fetched from there first, which needs an Ethernet cable in the board. With no cable, copy the `-board.bin` file from an emulator's release to `/systems/binaries` on the SD card, and it is in the list. Its ROMs, if it needs them, go on the card too, as its own `install.md` says.

**In the menu** :

| Key | |
| --- | --- |
| 1 to 7 | Run the emulator in that slot. From then on, it starts by itself when the board is switched on |
| Ctrl and 1 to 7 | Change what is in that slot |
| Up, Down, then Return | Another way to run one |

**In the list of emulators** :

| Key | |
| --- | --- |
| Up, Down, or a letter | Choose one |
| Return | Put it in the slot |
| Tab | Refresh : bring all the emulators you have up to date |
| Escape | Go back, and change nothing |

**To get back to the menu** from an emulator, press Shift-Pause. Or hold Shift while the board is switched on.

The rest is in its [install.md](https://github.com/esp32-systems/loader/blob/main/documents/install.md) and [usage.md](https://github.com/esp32-systems/loader/blob/main/documents/usage.md).

## Keys that are the same in every emulator

| Key | |
| --- | --- |
| Ctrl-F11 | The emulator's menu : disks, tapes, cartridges and settings |
| Scroll Lock | The debugger, in nearly all of them |
| Ctrl-F12 | Turbo, in most of them |
| Shift-Pause | Back to the launcher, if the board has it |

**The menu was on Print Screen until the releases of 1st January 2027.** Windows and Linux use that key themselves. The rest of an emulator's keys are in its `usage.md`.

## The board

[<img src="board.jpg" width="420" alt="The Olimex ESP32-P4-PC board">](https://www.olimex.com/Products/IoT/ESP32-P4/ESP32-P4-PC/open-source-hardware)

### [Buy the ESP32-P4-PC from Olimex : 24.95 EUR](https://www.olimex.com/Products/IoT/ESP32-P4/ESP32-P4-PC/open-source-hardware)

It is made by [Olimex](https://www.olimex.com/), in Bulgaria. You also need :

- an SD card
- an HDMI monitor
- a USB keyboard
- speakers
- a USB-C data cable, to put the emulators on it from a PC (some cables only charge)
- an Ethernet cable, for getting online
- a USB gamepad and a USB mouse, if you want them

These sell it too :

| Supplier | Price |
| --- | --- |
| [Mouser](https://www.mouser.com/ProductDetail/Olimex-Ltd/ESP32-P4-PC?qs=Omd18uQ5iJEaqvHntT7MFw%3D%3D) | About 29 USD |
| [DigiKey](https://www.digikey.com/en/products/detail/olimex-ltd/ESP32-P4-PC/29208985) | About 25 EUR |

Olimex has [more distributors](https://www.olimex.com/Distributors/) around the world, which may have it or be able to get it. The prices are those of December 2026. Tax and postage may be extra.

## The systems

### Acorn and Sinclair

| System | Download |
| --- | --- |
| [Acorn Atom](https://github.com/esp32-systems/acorn-atom) | [Latest release](https://github.com/esp32-systems/acorn-atom/releases/latest) |
| [Acorn Archimedes (A3000, A3010, A3020, A4000)](https://github.com/esp32-systems/acorn-archimedes) | [Latest release](https://github.com/esp32-systems/acorn-archimedes/releases/latest) |
| [BBC Micro Model B and B+, and Master 128](https://github.com/esp32-systems/acorn-bbc-micro) | [Latest release](https://github.com/esp32-systems/acorn-bbc-micro/releases/latest) |
| [Sinclair QL](https://github.com/esp32-systems/sinclair-ql) | [Latest release](https://github.com/esp32-systems/sinclair-ql/releases/latest) |
| [Sinclair ZX81](https://github.com/esp32-systems/sinclair-zx81) | [Latest release](https://github.com/esp32-systems/sinclair-zx81/releases/latest) |
| [Sinclair ZX Spectrum 16K, 48K, 128K, +2, +2A and +3](https://github.com/esp32-systems/sinclair-spectrum) | [Latest release](https://github.com/esp32-systems/sinclair-spectrum/releases/latest) |

### Atari, Commodore and Tandy

| System | Download |
| --- | --- |
| [Amiga A1200, A500 and CD32](https://github.com/esp32-systems/amiga-1200) | [Latest release](https://github.com/esp32-systems/amiga-1200/releases/latest) |
| [Atari 400, 800, 800XL, 130XE and XEGS](https://github.com/esp32-systems/atari-8-bit) | [Latest release](https://github.com/esp32-systems/atari-8-bit/releases/latest) |
| [Atari ST, STE and Mega STE](https://github.com/esp32-systems/atari-mega-ste) | [Latest release](https://github.com/esp32-systems/atari-mega-ste/releases/latest) |
| [Commodore 64](https://github.com/esp32-systems/commodore-64) | [Latest release](https://github.com/esp32-systems/commodore-64/releases/latest) |
| [Commodore 128](https://github.com/esp32-systems/commodore-128) | [Latest release](https://github.com/esp32-systems/commodore-128/releases/latest) |
| [Commodore 65](https://github.com/esp32-systems/commodore-65) | [Latest release](https://github.com/esp32-systems/commodore-65/releases/latest) |
| [Commodore PET](https://github.com/esp32-systems/commodore-pet) | [Latest release](https://github.com/esp32-systems/commodore-pet/releases/latest) |
| [Commodore Plus/4](https://github.com/esp32-systems/commodore-plus4) | [Latest release](https://github.com/esp32-systems/commodore-plus4/releases/latest) |
| [Commodore VIC-20](https://github.com/esp32-systems/commodore-vic20) | [Latest release](https://github.com/esp32-systems/commodore-vic20/releases/latest) |
| [Tandy Color Computer 2 and 3, and Dragon 32 and 64](https://github.com/esp32-systems/tandy-coco-dragon) | [Latest release](https://github.com/esp32-systems/tandy-coco-dragon/releases/latest) |
| [Tandy MC-10](https://github.com/esp32-systems/tandy-mc10) | [Latest release](https://github.com/esp32-systems/tandy-mc10/releases/latest) |
| [TRS-80 Model I, III and 4](https://github.com/esp32-systems/trs-80) | [Latest release](https://github.com/esp32-systems/trs-80/releases/latest) |

### Other home computers

| System | Download |
| --- | --- |
| [Amstrad CPC 464, 664 and 6128, Plus and GX4000](https://github.com/esp32-systems/amstrad-cpc) | [Latest release](https://github.com/esp32-systems/amstrad-cpc/releases/latest) |
| [Apple II, II Plus, IIe and IIc](https://github.com/esp32-systems/apple-ii) | [Latest release](https://github.com/esp32-systems/apple-ii/releases/latest) |
| [Apple IIgs](https://github.com/esp32-systems/apple-iigs) | [Latest release](https://github.com/esp32-systems/apple-iigs/releases/latest) |
| [Apple Macintosh LC](https://github.com/esp32-systems/apple-macintosh-lc) | [Latest release](https://github.com/esp32-systems/apple-macintosh-lc/releases/latest) |
| [Camputers Lynx](https://github.com/esp32-systems/camputers-lynx) | [Latest release](https://github.com/esp32-systems/camputers-lynx/releases/latest) |
| [COMX-35](https://github.com/esp32-systems/comx-35) | [Latest release](https://github.com/esp32-systems/comx-35/releases/latest) |
| [Cybervision 2001](https://github.com/esp32-systems/cybervision) | [Latest release](https://github.com/esp32-systems/cybervision/releases/latest) |
| [DAI Personal Computer](https://github.com/esp32-systems/dai) | [Latest release](https://github.com/esp32-systems/dai/releases/latest) |
| [Dragon Beta (Dragon 128)](https://github.com/esp32-systems/dragon-beta) | [Latest release](https://github.com/esp32-systems/dragon-beta/releases/latest) |
| [Elan Enterprise](https://github.com/esp32-systems/elan-enterprise) | [Latest release](https://github.com/esp32-systems/elan-enterprise/releases/latest) |
| [Flare One](https://github.com/esp32-systems/flare-one) | [Latest release](https://github.com/esp32-systems/flare-one/releases/latest) |
| [Interact Family Computer](https://github.com/esp32-systems/interact) | [Latest release](https://github.com/esp32-systems/interact/releases/latest) |
| [Jupiter Ace](https://github.com/esp32-systems/jupiter-ace) | [Latest release](https://github.com/esp32-systems/jupiter-ace/releases/latest) |
| [MicroBee](https://github.com/esp32-systems/microbee) | [Latest release](https://github.com/esp32-systems/microbee/releases/latest) |
| [Mindset](https://github.com/esp32-systems/mindset) | [Latest release](https://github.com/esp32-systems/mindset/releases/latest) |
| [MSX 1, 2, 2+ and Turbo R](https://github.com/esp32-systems/msx-turbor) | [Latest release](https://github.com/esp32-systems/msx-turbor/releases/latest) |
| [NABU PC](https://github.com/esp32-systems/nabu) | [Latest release](https://github.com/esp32-systems/nabu/releases/latest) |
| [Oric-1, Oric Atmos and Telestrat](https://github.com/esp32-systems/oric) | [Latest release](https://github.com/esp32-systems/oric/releases/latest) |
| [Powertran Cortex](https://github.com/esp32-systems/powertran-cortex) | [Latest release](https://github.com/esp32-systems/powertran-cortex/releases/latest) |
| [SAM Coupé](https://github.com/esp32-systems/sam-coupe) | [Latest release](https://github.com/esp32-systems/sam-coupe/releases/latest) |
| [Sharp MZ-700, MZ-80K and MZ-80A](https://github.com/esp32-systems/sharp-mz700) | [Latest release](https://github.com/esp32-systems/sharp-mz700/releases/latest) |
| [Sharp X1 and X1 turbo](https://github.com/esp32-systems/sharp-x1) | [Latest release](https://github.com/esp32-systems/sharp-x1/releases/latest) |
| [TI-99/2](https://github.com/esp32-systems/ti99-2) | [Latest release](https://github.com/esp32-systems/ti99-2/releases/latest) |
| [TI-99/4A](https://github.com/esp32-systems/ti99-4a) | [Latest release](https://github.com/esp32-systems/ti99-4a/releases/latest) |
| [TI-99/8](https://github.com/esp32-systems/ti99-8) | [Latest release](https://github.com/esp32-systems/ti99-8/releases/latest) |

### Workstations

| System | Download |
| --- | --- |
| [Commodore 900, a Unix-like workstation](https://github.com/esp32-systems/commodore-900) | [Latest release](https://github.com/esp32-systems/commodore-900/releases/latest) |
| [MIT CADR Lisp Machine](https://github.com/esp32-systems/cadr) | [Latest release](https://github.com/esp32-systems/cadr/releases/latest) |
| [Smalltalk-80](https://github.com/esp32-systems/smalltalk-80) | [Latest release](https://github.com/esp32-systems/smalltalk-80/releases/latest) |
| [Xerox Alto](https://github.com/esp32-systems/xerox-alto) | [Latest release](https://github.com/esp32-systems/xerox-alto/releases/latest) |

### Consoles

| System | Download |
| --- | --- |
| [Atari 5200](https://github.com/esp32-systems/atari-5200) | [Latest release](https://github.com/esp32-systems/atari-5200/releases/latest) |
| [Atari 7800 and 2600](https://github.com/esp32-systems/atari-7800) | [Latest release](https://github.com/esp32-systems/atari-7800/releases/latest) |
| [Bally Astrocade](https://github.com/esp32-systems/bally-astrocade) | [Latest release](https://github.com/esp32-systems/bally-astrocade/releases/latest) |
| [Casio PV-1000](https://github.com/esp32-systems/casio-pv1000) | [Latest release](https://github.com/esp32-systems/casio-pv1000/releases/latest) |
| [ColecoVision](https://github.com/esp32-systems/colecovision) | [Latest release](https://github.com/esp32-systems/colecovision/releases/latest) |
| [VTech CreatiVision](https://github.com/esp32-systems/creativision) | [Latest release](https://github.com/esp32-systems/creativision/releases/latest) |
| [Emerson Arcadia 2001](https://github.com/esp32-systems/emerson-arcadia) | [Latest release](https://github.com/esp32-systems/emerson-arcadia/releases/latest) |
| [Epoch Cassette Vision](https://github.com/esp32-systems/epoch-cassettevision) | [Latest release](https://github.com/esp32-systems/epoch-cassettevision/releases/latest) |
| [Fairchild Channel F](https://github.com/esp32-systems/fairchild-channel-f) | [Latest release](https://github.com/esp32-systems/fairchild-channel-f/releases/latest) |
| [Magnavox Odyssey 2 and Philips Videopac](https://github.com/esp32-systems/magnavox-odyssey2) | [Latest release](https://github.com/esp32-systems/magnavox-odyssey2/releases/latest) |
| [Mattel Intellivision](https://github.com/esp32-systems/mattel-intellivision) | [Latest release](https://github.com/esp32-systems/mattel-intellivision/releases/latest) |
| [VideoBrain Family Computer](https://github.com/esp32-systems/videobrain) | [Latest release](https://github.com/esp32-systems/videobrain/releases/latest) |
| [Vectrex](https://github.com/esp32-systems/vectrex) | [Latest release](https://github.com/esp32-systems/vectrex/releases/latest) |
| [RCA Studio II, III and Visicom COM-100](https://github.com/esp32-systems/rca-studio-ii) | [Latest release](https://github.com/esp32-systems/rca-studio-ii/releases/latest) |
| [RCA Studio IV](https://github.com/esp32-systems/rca-studio-iv) | [Latest release](https://github.com/esp32-systems/rca-studio-iv/releases/latest) |
| [Nintendo NES and Famicom](https://github.com/esp32-systems/nes) | [Latest release](https://github.com/esp32-systems/nes/releases/latest) |
| [Super NES and Super Famicom](https://github.com/esp32-systems/snes) | [Latest release](https://github.com/esp32-systems/snes/releases/latest) |
| [Sega Genesis and Master System](https://github.com/esp32-systems/genesis) | [Latest release](https://github.com/esp32-systems/genesis/releases/latest) |

### Modern machines

| System | Download |
| --- | --- |
| [Agon Light](https://github.com/esp32-systems/agon-light) | [Latest release](https://github.com/esp32-systems/agon-light/releases/latest) |
| [Aquarius+](https://github.com/esp32-systems/aquarius-plus) | [Latest release](https://github.com/esp32-systems/aquarius-plus/releases/latest) |
| [Commander X16](https://github.com/esp32-systems/commander-x16) | [Latest release](https://github.com/esp32-systems/commander-x16/releases/latest) |
| [Foenix F256K, F256Jr, F256K2 and F256Jr2](https://github.com/esp32-systems/foenix-f256) | [Latest release](https://github.com/esp32-systems/foenix-f256/releases/latest) |
| [GameTank](https://github.com/esp32-systems/gametank) | [Latest release](https://github.com/esp32-systems/gametank/releases/latest) |
| [Lisp machine, a new one](https://github.com/esp32-systems/lisp-machine) | [Latest release](https://github.com/esp32-systems/lisp-machine/releases/latest) |
| [Neo6502](https://github.com/esp32-systems/neo6502) | [Latest release](https://github.com/esp32-systems/neo6502/releases/latest) |
| [Oberon](https://github.com/esp32-systems/oberon) | [Latest release](https://github.com/esp32-systems/oberon/releases/latest) |
| [PICO-8](https://github.com/esp32-systems/pico-8) | [Latest release](https://github.com/esp32-systems/pico-8/releases/latest) |
| [X65](https://github.com/esp32-systems/x65) | [Latest release](https://github.com/esp32-systems/x65/releases/latest) |
| [ZX Spectrum Next](https://github.com/esp32-systems/spectrum-next) | [Latest release](https://github.com/esp32-systems/spectrum-next/releases/latest) |

## Using one

Each release has a file for the board, a Linux program and a Windows program. Its `install.md` says how to put it on the board, and its `usage.md` how to use it.

Most of them need ROMs from the original machine, which aren't included as they are copyright. `roms.md` in each release lists what it needs.

---

The board's picture is by [Olimex](https://github.com/OLIMEX/ESP32-P4-PC), under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
