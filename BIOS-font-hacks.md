
These are hacked BIOS with 8x16 Latin bigrams stored inside 16x16 SJIS Kanji tiles ([shot](https://github.com/eadmaster/ezrominject/blob/main/pcecd_bios_font_ascii_hack/syscard3_patched.png)).

It allows to store 2x ASCII chars using a valid 16bit SJIS encoding.

It is easier to use than [SYSCARD_Translatefont](https://github.com/dshadoff/SYSCARD_Translatefont),
since you do not need to patch any text rendering routine, you only have to encode the text correctly ([table file](https://github.com/eadmaster/ezrominject/blob/main/pcecd_bios_font_ascii_hack/syscard3_patched.tbl)).

 - **PCECD syscard 3 BIOS hack** -> [Download patch](https://github.com/eadmaster/ezrominject/raw/refs/heads/main/pcecd_bios_font_ascii_hack/syscard3_patched.bin.xdelta)
   - 16x16 tile set
      - starts @ 0x1389e (corresponding to 889F=亜)
      - using [the 8x16 font from David Shadoff's BIOS hack](https://github.com/dshadoff/SYSCARD_Translatefont)
   - 12x12 tile set
      - starts @ 0x31FDA (corresponding to 889F=亜)
      - using [spleen-6x12 font](https://github.com/fcambus/spleen)
   - compatible emulators: [Mesen2](https://github.com/SourMesen/Mesen2) (menu "Settings->Emulation->Firmwares->Super CD-ROM²"), Mednafen, [Retroarch Beetle PCE Core](https://docs.libretro.com/library/beetle_pce_fast/) (replace `system/syscard3.pce`)
   - compatible flashcarts: [Turbo EverDrive PRO](https://krikzz.com/our-products/cartridges/turbo-everdrive-pro.html) (just place the patched BIOS file in the CD image folder).
- **PS1 SCPH5500 BIOS hack** -> [Download patch](https://github.com/eadmaster/ezrominject/raw/refs/heads/main/ps1_bios_font_ascii_hack/scph5500_patched.xdelta)
   - 16x15 tile set
     - starts @ 0x69D68  (corresponding to 889F=亜)
     - using [the 8x16 font from David Shadoff's BIOS hack](https://github.com/dshadoff/SYSCARD_Translatefont)
   - compatible emulators: Duckstation (menu "Settings->Game Properties->BIOS->NTSC-J (Japan)"), Mednafen, [PCSX ReARMed](https://docs.libretro.com/library/pcsx_rearmed/) (replace `system/scph5500.bin`)

Examples in action:

[![shot](https://github.com/eadmaster/ezrominject/blob/main/examples/Fray%20CD%20PCECD/demo1.png)](https://github.com/eadmaster/ezrominject/tree/main/examples/Fray%20CD%20PCECD)
[![shot](https://github.com/eadmaster/ezrominject/blob/main/examples/Popful%20Mail%20PCECD/demo1.png)](https://github.com/eadmaster/ezrominject/tree/main/examples/Popful%20Mail%20PCECD)
[![shot](https://github.com/eadmaster/ezrominject/blob/main/examples/Valkyrie%20No%20Bouken%202%20PS1/demo1.png)](https://github.com/eadmaster/ezrominject/tree/main/examples/Valkyrie%20No%20Bouken%202%20PS1)

