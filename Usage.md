Ezrominject is meant to be [used from the commandline](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Environment_setup/Command_line).

Requisites:

 - a python interpreter
 - [jstrings](https://github.com/drojaazu/jstrings)
 - [sugoi-v4-ja-en-ctranslate2](https://huggingface.co/entai2965/sugoi-v4-ja-en-ctranslate2)

Example usage:

1. Extract the Japanese script:
````
$ jstrings  -l 2 -e shiftjis --cutoff 200  my_rom.bin  > my_rom_jap.txt
````

2. Manually remove all non-text lines with a text editor (patching them may cause crashes/glitches):
````
$ kate my_rom_jap.txt
````

3. Generate a placeholder/draft translation  with Sugoi:
````
$ python jstringstxttranslate.py  my_rom_jap.txt   my_rom_eng.txt
````

4. Manually revise the translation with a text editor:
````
$ kate  my_rom_eng.txt
````

5. Inject the translated text:
````
$ python ezrominject.py my_rom_jap.txt  my_rom_eng.txt  my_rom.bin
````

6. Check the logged errors, fix them if necessary, then test the patched ROM.


> [!TIP]
> The default injection method Halfwidth2Fullwidth SJIS is the most compatible, but provides less space for text (1x SJIS char -> 1x ASCII char).
> To have more space, try `--ascii-mode` and `--ascii-bios-hack`, and check if they work correctly ingame.
> If they are not, try to find the internal font file, and patch it with the bigrams for `--ascii-bios-hack` with a [script like this](https://github.com/eadmaster/ezrominject/blob/main/ps1_bios_font_ascii_hack/patch_kanji2latin_letters_only.py).


> [!TIP]
> If the ROM is a disk image dump, it is a good idea to strip all ECC data with [this tool](https://github.com/eadmaster/ezrominject/tree/main/bchunk-bin2iso), to avoid broken strings and compatibility issues.


# Credits

If you publish a patch made with this tool, please include a link to this repository to give credits.
