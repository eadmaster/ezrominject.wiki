
These are hacked BIOS with a [8x16 latin font](https://github.com/dshadoff/SYSCARD_Translatefont/blob/master/font8x16.bin) stored inside 16x16 SJIS Kanji tiles.

It allows to store 2x ASCII chars using a valid 16bit Sjis encoding.

It is easier to use than [SYSCARD_Translatefont](https://github.com/dshadoff/SYSCARD_Translatefont),
since you do not need to patch any text rendering routine, you only have to encode the text corectly ([table file](https://github.com/eadmaster/ezrominject/blob/main/pcecd_bios_font_ascii_hack/syscard3_patched.tbl)).

 - [PCECD syscard 3 BIOS hack](https://github.com/eadmaster/ezrominject/blob/main/pcecd_bios_font_ascii_hack/syscard3_patched.bin.xdelta)
   - 16x16 tile set
      - starts @ 0x1389e (corresponding to 889F=亜)
   - 12x12 tile set
      - starts @ 0x31FDA (corresponding to 889F=亜)
   - compatible emulators: [Mesen2](https://github.com/SourMesen/Mesen2) (menu "Settings->Emulation->Firmwares->Super CD-ROM²"), Mednafen,  [Retroarch Beetle PCE Fast Core](https://docs.libretro.com/library/beetle_pce_fast/) (replace `system/syscard3.pce`)
- [PS1 SCPH1001 BIOS hack](https://github.com/eadmaster/ezrominject/blob/main/ps1_bios_font_ascii_hack/SCPH1001_patched.xdelta)
   - 16x15 tiles
   - starts @ 0x69D68  (corresponding to 889F=亜)
   - compatible emulators: Duckstation (menu "Settings->Game Properties->BIOS->NTSC-J (Japan)")

Example in action:

<img width="256" height="239" alt="PopfulMail (English)_000" src="https://github.com/user-attachments/assets/bcccf689-aed7-48cc-adc6-dfe768a48e79" />

[Popful Mail (PCECD)](https://github.com/eadmaster/ezrominject/tree/main/examples/Popful%20Mail%20PCECD)

<img width="256" height="239" alt="demo" src="https://github.com/user-attachments/assets/172056ff-02f3-4f5e-beea-89dcf6f1641e" />

[In Magical Adventure - Fray CD - Xak Gaiden (PCECD)](https://github.com/eadmaster/ezrominject/tree/main/examples/Fray%20CD%20PCECD)

<img width="317" height="239" alt="potion" src="https://github.com/user-attachments/assets/80a0f55f-5ff8-416e-b2d2-4ab63f2cba55" />

[Namco Anthology 2 - Valkyrie No Bouken 2 (PS1)](https://github.com/eadmaster/ezrominject/tree/main/examples/Valkyrie%20No%20Bouken%202%20PS1)