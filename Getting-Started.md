Use the included main.c files for both arm7 and arm9, as they perform most of the necessary setup already.

You will need to add things to the arm9 main in order to achieve anything, such as setting up collision layers, objects, and/or lighting.

The default lighting is pure black, so be sure to call SetLightColor, SetAmbientColor, and SetLightDir in order to be able to see anything.

From here, I advise you check out the objects section, as well as the generic LibNDS section, as those contains most of the interface for the engine.