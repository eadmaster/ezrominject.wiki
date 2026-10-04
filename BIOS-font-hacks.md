
These are hacked BIOS with 8x16 Latin bigrams stored inside 16x16 SJIS Kanji tiles ([shot](https://github.com/eadmaster/ezrominject/blob/main/pcecd_bios_font_ascii_hack/syscard3_patched.png)).

It allows to store 2x ASCII chars using a valid 16bit SJIS encoding.

It is easier to use than [SYSCARD_Translatefont](https://github.com/dshadoff/SYSCARD_Translatefont),
since you do not need to patch any text rendering routine, you only have to encode the text correctly ([table file](https://github.com/eadmaster/ezrominject/blob/main/pcecd_bios_font_ascii_hack/syscard3_patched.tbl)).

## PCECD syscard 3 BIOS hack

**[Download patch](https://github.com/eadmaster/ezrominject/raw/refs/heads/main/pcecd_bios_font_ascii_hack/syscard3_patched.bin.xdelta)**

Patched:
   - 16x16 tile set
      - starting @ 0x1389e (corresponding to 889F=亜)
      - using [the 8x16 font from David Shadoff's BIOS hack](https://github.com/dshadoff/SYSCARD_Translatefont)
   - 12x12 tile set
      - starting @ 0x31FDA (corresponding to 889F=亜)
      - using [spleen-6x12 font](https://github.com/fcambus/spleen)

Compatible emulators:
 - [Mesen2](https://github.com/SourMesen/Mesen2) (menu "Settings->Emulation->Firmwares->Super CD-ROM²")
 - Mednafen (replace `firmware/syscard3.pce`)
 - [Retroarch Beetle PCE core](https://docs.libretro.com/library/beetle_pce_fast/) (replace `system/syscard3.pce`)

Compatible flashcarts/hardware:
 - [Turbo EverDrive PRO](https://krikzz.com/our-products/cartridges/turbo-everdrive-pro.html) (place the patched BIOS file in the CD image folder. Make sure the data track is MODE1/2352).
 - [Turbo EverDrive](https://krikzz.com/our-products/cartridges/turbo-everdrive-v2.html) + burned disc (use [TEOS](https://github.com/jbrandwood/teos) to load the BIOS. [Burned discs are less reliable than flash storage](https://www.reddit.com/r/TurboGrafx/comments/5qtrpq/my_pc_engine_duo_r_is_really_picky_with_burned_cd/))
 - [MiSTer FPGA PCE core](https://github.com/MiSTer-devel/TurboGrafx16_MiSTer) (copy as `cd_bios.rom` inside the CD image's folder.  Make sure the data track is MODE1/2352)

## PS1 SCPH5500 BIOS hack

**[Download patch](https://github.com/eadmaster/ezrominject/raw/refs/heads/main/ps1_bios_font_ascii_hack/scph5500_patched.xdelta)**

Patched:
   - 16x15 tile set
     - starting @ 0x69D68  (corresponding to 889F=亜)
     - using [the 8x16 font from David Shadoff's BIOS hack](https://github.com/dshadoff/SYSCARD_Translatefont)

Compatible emulators: 
 - Duckstation (menu "Settings->Game Properties->BIOS->NTSC-J (Japan)")
 - Mednafen (replace `firmware/scph5500.bin`)
 - [Retroarch PCSX ReARMed core](https://docs.libretro.com/library/pcsx_rearmed/) (replace `system/scph5500.bin`. Old core builds will give precedence to `system/psxonpsp660.bin` instead).

Compatible flashcarts/hardware:
 - [POPStarter on PlayStation 2](https://www.psx-place.com/threads/popstarter.19139/) (copy to `mass:/POPS/<GAME_NAME>/BIOS.BIN`.)
 - [MiSTer FPGA PSX core](https://github.com/MiSTer-devel/PSX_MiSTer) (copy as `cd_bios.rom` inside the CD image's folder.  Make sure the data track is MODE1/2352.)

Examples in action:

[![shot](https://github.com/eadmaster/ezrominject/blob/main/examples/Fray%20CD%20PCECD/demo1.png)](https://github.com/eadmaster/ezrominject/tree/main/examples/Fray%20CD%20PCECD)
[![shot](https://github.com/eadmaster/ezrominject/blob/main/examples/Popful%20Mail%20PCECD/demo1.png)](https://github.com/eadmaster/ezrominject/tree/main/examples/Popful%20Mail%20PCECD)
[![shot](https://github.com/eadmaster/ezrominject/blob/main/examples/Valkyrie%20No%20Bouken%202%20PS1/demo1.png)](https://github.com/eadmaster/ezrominject/tree/main/examples/Valkyrie%20No%20Bouken%202%20PS1)

