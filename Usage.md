Ezrominject is meant to be [used from the commandline](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Environment_setup/Command_line).

Requisites:

 - a python interpreter
 - [jstrings](https://github.com/drojaazu/jstrings)
 - [sugoi-v4-ja-en-ctranslate2](https://huggingface.co/entai2965/sugoi-v4-ja-en-ctranslate2)

Example usage:

1. extract the jap script
````
$ jstrings  -l 2 -e shiftjis --cutoff 200  my_rom.bin  > my_rom_jap.txt
````

2. manually remove non-text lines with a text editor (patching them may cause crashes/glitches)
````
$ kate my_rom_jap.txt
````

3. generate a translation draft with sugoi
````
$ python jstringstxttranslate.py  my_rom_jap.txt   my_rom_eng.txt
````

4. manually revise the translation with a text editor.
````
$ kate  my_rom_eng.txt
````

5. inject the translated text
````
$ python ezrominject.py my_rom_jap.txt  my_rom_eng.txt  my_rom.bin
````

6. check the logged errors, fix them if necessary, then test the patched rom


> [!TIP]
> The default injection method Halfwidth2Fullwidth SJIS is the most compatible, but provides less space for text (1x SJIS char -> 1x ASCII char).
> To have more space, try `--ascii-mode` and `--ascii-bios-hack`, and check if they work correctly ingame.
> See the [examples listed in this page](https://github.com/eadmaster/ezrominject/wiki/Compatible-games).


# Credits

Even if not strictly required, if you publish a patch made with this tool, please include a link to this repository to give credits.
