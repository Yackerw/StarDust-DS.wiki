This section will cover appropriate usage of tools, since some things aren't immediately apparent.

# Blender model export
To export a model, select the model you want to export, then go to File->Export->Stardust model export (.sdm). In here you have some further options:

-Auto transform: Having this ticked will automatically adjust the models vertices for optimal range utilization. Disabling this will retain the models original vertex positions and have the defaultoffset and defaultscale set to 0 and 1 respectively. However, if the models vertices fall out of the DS' capable range (Roughly -8 to 7) exporting may fail entirely. It's usually recommended to keep this on and perform a bit of extra math at runtime to get your models appearing where you want.

-Backface culling: having this ticked will omit any polygons not facing the camera from being rendered. This is highly recommended to keep on unless you have a good reason for it, as this can save on polygons rendered substantially.

-Polygon export type: you can choose between strictly exporting triangles, or export both quads and triangles here. It is recommended to keep as quads as the DS renders 1 quad more efficiently than it renders 2 triangles.

# Blender animation export
To preface, there are some expectations for animations:

-Animations are always considered to be 60 FPS, when delta timed (which you should be using). Blenders view defaults to 24 FPS. To adjust how blender views the animations to get a better idea of how it'll look once exported, go to "Render" on the sidebar (left most option, has a little camera icon), then under "Dimensions" you can change the Frame Rate to 60 FPS.

To export an animation, select the model with the animation you want to export, set the timelines start to 1 and end position to the position of the last keyframe, and go to File->Export->Stardust animation export (.sda). In here you have some further options:

-Auto transform: this is included to ensure export parity with the model exporter. Keep this as the same value as what ever you exported your model as.

-Encode rotation: if this is ticked, the animation will export rotational values for the bones. Disable it for smaller animation sizes for animations where this isn't needed.

-Encode position: if this is ticked, the animation will export positional values for bones. Disable it for smaller animation sizes for animations where this isn't needed.

-Encode scale: if this is ticked, the animation will export scale values for bones. Disable it for smaller animation sizes for animations where this isn't needed.

-Keyframes per second: this does not adjust how fast the animation is played back (see above: it's always considered 60 FPS), but rather how frequently keyframes are generated to be exported. Higher number = more detail to the animation, but also larger file size.

# Image converter

The image converter is expected to be called either from .bat file or from command line. The arguments should be input in the form of:

sdimageconverter.exe [format] <mapping> <retain> [input file]

Included is a .bat file to easily convert an entire folder of images to a specific format. Just edit it to your needs.

There should only be one input for format and input file, up to 2 for mapping (one for U, one for V) and optionally retain (not implemented in engine as of yet!). The arguments are as follows:

## Format:

-pc4: 3D texture, 16 color palette.

-pc8: 3D texture, 256 color palette.

-pc16: 3D texture, 16 bit direct color.

-pc32: 3D texture, 32 color palette with 3 bits alpha.

-t8: 256 color palette, tiled format intended to be used for backgrounds.

-s4: 16 color palette sprite format. NOT SUPPORTED BY STARDUST AS OF YET

-s8: 256 color palette sprite format. NOT SUPPORTED BY STARDUST AS OF YET

-s16: 16 bit direct color sprite format.

## Mapping:

-uc: when sampling this 3D texture, clamp on the horizontal (U) axis when overflowing.

-um: when sampling this 3D texture, mirror on the horizontal (U) axis when overflowing.

-vc: when sampling this 3D texture, clamp on the vertical (V) axis when overflowing.

-vm: when sampling this 3D texture, mirror on the vertical (V) axis when overflowing.

Defeault behaviour is to repeat the texture when overflowing.

## Retain:

-retain: when loading this texture into memory, keep it in memory after uploading it to vram. Generally only use if you need to either modify the texture at runtime or plan on dynamically unloading and reloading it from memory to vram. (This is not currently implemented into StarDust--this is the behaviour all textures currently use. Once it is implemented properly, though, in theory all textures should have this applied retroactively.)