# Functions

DirToNative - converts a DS specific file path to one for PC, if on a PC. Argument is file path. Return value is new string that's been converted. Return value must be free()d. "nitro:/" for NitroFS will be redirected to a "data" folder on PC. "fat:/" and "sd:/" for flashcard SD card and DSi SD card respectively will be redirected to an "addons" folder for PC.

fread_MusicYielding - reads a file while yielding for music updating. Useful for long loading screens where you want music to continue. Arguments are same as fread.