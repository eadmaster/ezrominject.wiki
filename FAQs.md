

## Can i use this tool to translate game X?

Generally, if [jstrings](https://github.com/drojaazu/jstrings) is able to extract the text, then yes. If jstrings can find the strings, it means the game uses standard Shift-JIS encoding and the text is uncompressed. This tool can then inject your translations back into those same offsets.


## Why the translated text is getting truncated?

This tool performs **in-place** injection. Because it does not rewrite pointers, each translated string must fit within the original character count of the corresponding Japanese string. If your translation exceeds the original length, it will be truncated to match the available space.

To avoid this:

 - Try the ASCII or BIOS hack injection methods. If supported they almost double the space available.
 - Keep translations equal to or shorter than the original length. Rephrase or use abbreviations where necessary.

If you need longer text or automatic pointer adjustment, you will need a different tool:

 - [Cartographer](https://www.romhacking.net/utilities/647/) + [Atlas](https://github.com/stevemonaco/Atlas) / [abcde](https://www.romhacking.net/utilities/1392/) (the "golden standard" tools for text extraction/insertion)
 - [RetroSubs](https://github.com/eadmaster/RetroSubs) (an emulator overlay script)


