# General

Use the included main.c files for both arm7 and arm9, as they perform most of the necessary setup already.

You will need to add things to the arm9 main in order to achieve anything, such as setting up collision layers, objects, and/or lighting.

The default lighting is pure black, so be sure to call SetLightColor, SetAmbientColor, and SetLightDir in order to be able to see anything.

From here, I advise you check out the objects section, as well as the generic LibNDS section, as those contains most of the interface for the engine.

For windows builds, please ensure to copy the "shaders" folder to the output, and the relevant dll files from VSDeps.

Check out the example project for an easier time understanding the basics: https://github.com/Yackerw/StarDust-Example

# Files

All code for loading files anticipates it to be in the format the DS would expect; i.e. it should begin with either "nitro:/" for nitroFS, "fat:/" for the flash card SD card, or "sd:/" for the DSi SD.

The NitroFS will redirect to a folder titled "data" in the PC versions files, while "fat:/" and "sd:/" will redirect to an "addons" folder.

Should you want to open files yourself in this fashion, utilize the DirToNative function (see: files section) to convert a DS directory when needed. Note: you should free() the output of DirToNative.