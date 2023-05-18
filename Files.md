# Functions

DirToNative() - converts a DS specific file path to one for PC, if on a PC. Argument is file path. Return value is new string that's been converted. Return value must be free()d. "nitro:/" for NitroFS will be redirected to a "data" folder on PC. "fat:/" and "sd:/" for flashcard SD card and DSi SD card respectively will be redirected to an "addons" folder for PC.

fread_MusicYielding() - reads a file while yielding for music updating. Useful for long loading screens where you want music to continue. Arguments are same as fread.

InitializeAsyncFiles() - initializes necessary information for asynchronous file loading.

AsyncFileHandler() - should be called instead of glFlush() and swiWaitForVBlank(). Handles async file loading.

fread_Async() - reads from a file asynchronously. Arguments are the same as fread, plus argument 5 is a callback function to be called once the read is either finished or cancelled, with two arguments: one for user data, and one bool indicating whether the data was read successfully or cancelled, is NULLable. Argument 6 is the user data pointer to the callback in argument 5. Ensure this is NOT on the stack. Returns int identifier.

CheckAsyncReadRunning() - returns true if given async read identifier hasn't finished yet.

CancelAsyncRead() - cancels async read of given async read identifier if it hasn't finished yet. Will invoke the callback (if applicable) with the second argument set to false.