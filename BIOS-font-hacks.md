
These are hacked BIOS with a [8x16 latin font](https://github.com/dshadoff/SYSCARD_Translatefont/blob/master/font8x16.bin) stored inside 16x16 SJIS Kanji tiles.

It allows to store 2x ASCII chars using a valid 16bit Sjis encoding.

It is easier to use than [SYSCARD_Translatefont](https://github.com/dshadoff/SYSCARD_Translatefont),
since you do not need to patch any text rendering routine, you only have to encode the text corectly ([table file](https://github.com/eadmaster/ezrominject/blob/main/pcecd_bios_font_ascii_hack/syscard3_patched.tbl)).

 - [PCECD syscard 3 BIOS hack](https://github.com/eadmaster/ezrominject/tree/main/pcecd_bios_font_ascii_hack)
   - 16x16 tile set
      - starts @ 0x1389e (corresponding to 889F=亜)
   - 12x12 tile set
      - starts @ 0x31FDA (corresponding to 889F=亜)
- [PS1 SCPH1001 BIOS hack](https://github.com/eadmaster/ezrominject/tree/main/ps1_bios_font_ascii_hack)
   - 16x15 tiles
   - starts @ 0x69D68   (corresponding to 889F=亜)

Example in action:

<img width="256" height="239" alt="demo" src="https://github.com/user-attachments/assets/172056ff-02f3-4f5e-beea-89dcf6f1641e" />

