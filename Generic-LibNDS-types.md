# f32

A new type is introduced: f32. This type casts to int on DS, and float on PC. (Almost) All functions that would use the DS' fixed 32 value will use this type.

## f32 helper functions

Fixed32ToNative will convert the fixed value to a float on PC, and do nothing on DS.

Angle16ToNative will convert the fixed 16 bit angle value to a float in radians on PC, and do nothing on DS.

NativeToFixed32 will convert the floating point value to a fixed 32 value on PC, and do nothing on DS. Useful primarily for generating meshes, as those utilize exclusively DS formats.

# LibNDS hold overs

m4x4 is maintained from LibNDS, using f32 values.

sinLerp, cosLerp, tanLerp, acosLerp, and asinLerp are all maintained, using f32 values.

f32tofloat and floattof32 do nothing on PC, if you need to convert to/from f32 or float on PC you should use the f32 helper functions instead.

All keys from libnds are carried over, along with the functions for scanKeys, keysDown, keysHeld, and keysUp.

mulf32 and divf32 are still the preferred methods of performing those math functions on the f32 data format.

RGB15 remains for colors.