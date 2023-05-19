# Global variables

This section will cover global variables regarding rendering.

cameraPosition - Vec3 position for the camera.

cameraRotation - Quaternion rotation for the camera.

cameraFOV - f32 angle16 FOV value for the camera.

cameraNear - f32 camera near plane value.

cameraFar - f32 camera far plane value.

# Functions

This second section will cover relevant functions for the rendering portion of StarDust, and document them.

SetupModelFromMemory() - function for loading a model from RAM, for if you want to ex. load files from an archive. Argument 1 is pointer to model to set up properly. Argument 2 is directory to load textures from--ensure this has a leading /. Argument 3 is whether or not to load the textures asynchronously. Argument 4 is asynchronous callback if you load textures asynchronously, with 1 argument: void* userData. Argument 5 is userData to be passed into the callback.

LoadModel() - function accepts a file path, in the form of "nitro:/" or "fat:/" to load a .sdm model. Returns pointer to Model. Will automatically load required textures if in the same directory. Be sure to DestroyModel() it when you're done.

LoadModelAsync() - functions asynchronously loads a model. Argument 1 is file path. Argument 2 is callback once the model is finished loading, with the following 2 arguments: void* userData, and Model* model. model will be NULL if it fails to load for any given reason. Argument 3 is pointer to userdata to be passed into the callback. Ensure this isn't on the stack. Returns int async identifier that can be cancelled (see: files section)

UpdateModel() - function for parity between PC and DS. Utilize for code generated models. Argument is pointer to Model.

RenderModel() - Renders model. Argument 1 is pointer to Model to render. Argument 2 is pointer to m4x4 matrix for rendering (see: math page). Third argument is array of materials to use for this model. Ensure this array is long enough for the model! If its set to NULL, will use default materials inside the model.

UploadTexture() - function for uploading texture to GPU. Utilize for textures that are not uploaded already. Only argument is pointer to texture.

LoadTextureFromRAM() - function for loading .sdi texture from RAM. Argument 1 is Texture* to set up. Argument 2 is whether or not to immediately upload the texture. Argument 3 is the textures "name", or "identifier" used to cache textures.

LoadTexture() - function for loading .sdi texture from file. See LoadModel. Argument 1 is the file path. Argument 2 is a bool for whether or not to upload the texture immediately upon loading. Textures are not usable until uploaded. Texture will automatically unload itself when no materials are using it. To circumvent this, increase texture->numReferences by 1 before using it for anything. Be sure to call UnloadTexture() when you're done with it if you do so. Returns pointer to Texture.

LoadTextureAsync() - function for loading .sdi texture from file, asynchronously. Argument 1 is file path. Argument 2 is a bool for whether or not to upload the texture immediately upon loading. See: LoadTexture(). Argument 3 is callback once the texture is finished loading, with the following 2 arguments: void* userData, and Texture* texture. texture will be NULL if it fails to load for any given reason. Argument 4 is pointer to userdata to be passed into the callback. Ensure this isn't on the stack. Note: unlike other async read functions, does NOT return a cancellable id. Textures can't be cancelled once they begin loading.

UnloadTexture() - function for destroying textures when done with them. See: LoadTexture. Argument is pointer to texture to unload. Completely free()s it.

SetLightDir() - sets light direction. Unlike most fixed point functions, this function exclusively takes fixed point integers, regardless of PC or DS. Arguments are x y z for the direction.

SetLightColor() - sets the light color with an RGB15 color.

SetAmbientColor() - sets the ambient color with an RGB15 color.

RenderModelRigged() - same as RenderModel, but for models you want to be animated. Argument 1 is pointer to model to be rendered. Argument 2 is pointer to m4x4 matrix for rendering (see: math page). Argument 3 is array of materials to use for this model. Ensure this array is long enough for the model! If its set to NULL, will use default materials inside the model. Argument 4 is a pointer to an animator for the model.

LoadAnimationFromRAM() - function for loading .sda animation from RAM. Argument is pointer to animation to properly set up.

LoadAnimation() - function for loading .sda animation from file. See LoadModel. Argument is file path. Returns pointer to newly loaded Animation. Be sure to free() it when you're done.

LoadAnimationAsync() - function for loading .sda animation file asynchronously. Argument 1 is file path. Argument 2 is callback once the animation is finished loading, with the following 2 arguments: void* userData, and Animation* animation. animation will be NULL if it fails to load for any given reason. Argument 3 is pointer to userdata to be passed into the callback. Ensure this isn't on the stack. Returns int asynchronous identifier.

CreateAnimator() - function for creating an animator for a model. Argument is pointer to Model to make an animator for. Returns pointer to animator.

UpdateAnimator() - function for updating an animator. Argument 1 is pointer to animator. Argument 2 is pointer to Model for the animator. Gets called automatically for objects that have one set as their animator.

PlayAnimation() - function for playing an animation on an animator. Argument 1 is pointer to animator. Argument 2 is pointer to Animation. Argument 3 is the time to smooth between the currently playing animation and the new one. Argument expects a value in respect of 60 FPS: i.e. Fixed32ToNative(60 * 4096) will smooth it for one second.

SetSDMaterialTexture() - function for setting a materials texture. Argument 1 is pointer to SDMaterial. Argument 2 is pointer to Texture. This should be the only method you use to set a material's texture!!

DestroyModel() - destroys model. Argument 1 is pointer to model. Completely free()s it. Do NOT use on models generated by code, only models loaded by LoadModel().

DestroyGeneratedModel() - destroys model generated by code.

AABBInCamera() - checks if axis aligned bounding box is inside the camera's frustum. Useful for occlusion culling, but largely shouldn't be called yourself because it gets called automatically for models attached to objects. Argument 1 is pointer to Vec3 AABB min. Argument 2 is pointer to Vec3 AABB max. Argument 3 is pointer to camera m4x4 matrix. Returns true if it's in the frustum, false otherwise.

QueueAnimation() - queues an animation to be played by an animator after the current one is finished. Argument 1 is pointer to the animator. Argument 2 is pointer to the animation. Argument 3 is f32 smoothing time. See: PlayAnimation

DestroyAnimator() - destroys an animator created by CreateAnimator(). Argument 1 is pointer to animator. Completely free()s it.

InitializeSubBG() - call this during initialization.

UploadSprite() - uploads a sprite to the GPU for use. Argument 1 is pointer to Sprite. Argument 2 is a bool that, when set to true, will make the sprite be registered for use with the bottom screen. Otherwise it will be for the top screen. Argument 3 is for indicating whether or not it's for the background--this is an internal argument, set to false when using.

LoadSpriteFromRAM() - sets up a sprite from RAM to use. Does not upload it.

LoadSprite() - loads a sprite from a file for use. Argument 1 is file path to load (see: LoadModel). Argument 2, when true, will register the sprite for the bottom screen. Otherwise it will be for the top screen. Argument 3, when true, will immediately upload the sprite for use. NOTE: CURRENTLY ONLY s16 AND t8 SPRITES ARE SUPPORTED. DO NOT UPLOAD t8 BACKGROUNDS IMMEDIATELY. t8 IS ONLY FOR USE WITH BACKGROUNDS.

LoadSpriteAsync() - loads a sprite from file asynchronously. Argument 1 is file path to load. Argument 2, when true, will register the sprite for the bottom screen. Otherwise it will be for the top screen. Argument 3, when true, will immediately upload the sprite for use once done. Argument 4 is callback once the sprite is finished loading, with the following 2 arguments: void* userData, and Sprite* sprite. sprite will be NULL if it fails to load for any given reason. Argument 5 is pointer to userdata to be passed into the callback. Ensure this isn't on the stack. Returns int asynchronous identifier. See: LoadSprite() for more info.

LoadBGTexture() - loads a t8 format sprite into the bottom screen background. Argument is pointer to sprite.

UnloadSprite() - unloads a sprite from ram & vram. Argument is pointer to sprite. Completely free()s it. BACKGROUNDS WILL STAY LOADED ON DS, BUT WILL CAUSE UNDEFINED BEHAVIOUR ON PC. REPLACE YOUR BACKGROUND IF YOU CALL THIS.

RenderSprite() - simple sprite rendering function. Argument 1 is pointer to sprite. Argument 2 is X offset to render it at, integer. Argument 3 is Y offset to render it at, integer. Argument 4 will flip the sprite horizontally when set to true. Argument 5 will flip the sprite vertically when set to true. Argument 6 should be SpriteAlignLeft, SpriteAlignCenter, or SpriteAlignRight. It determines the "start" offset of the sprite. Argument 7 should be SpriteAlignTop, SpriteAlignCenter, or SpriteAlignBottom. It determines the "start" offset of the sprite. i.e. if you want a sprite to be around the top right of the screen, you should use SpriteAlignRight and SpriteAlignTop with negative X and Y offsets, so it remains in the same general location regardless of screen ratio on PC.

RenderSpriteScaled() - see: RenderSprite. Additional arguments inserted in argument 6 & 7 (with the old 6 & 7 being bumped up to 8 & 9) being f32 xScale and f32 yScale.

FinalizeSprites() - call this in your main loop.

SetBackgroundTile() - sets background tile for rendering. Argument 1 is x integer offset for the tile. Argument 2 is y integer offset for the tile. Argument 3 is the tile ID to set there.

SetupCameraMatrix() - updates the camera for the current values. Usually not necessary to be called unless you're rendering models outside of objects.

CacheModel() - optimizes model for DS rendering. Called natively on .sdm models, only necessary for code generated models.

FreeModelKeepCache() - frees a models assets but returns a new model that only consists of the cache and other necessary rendering components, saving on RAM. NOTE: WILL NOT FREE ANYTHING BUT THE MODEL ITSELF FOR CODE GENERATED MODELS

# Structs

These cover all structs relating to rendering with data meant to be exposed to the user.

## Animator

This struct is used for controlling animations for models, and rendering them animated.

speed - set this to adjust the animations speed. f32 value.

currAnimation - the currently playing animation. Don't set this manually!

loop - boolean that determines whether or not the current/last queued animation will loop.

paused - boolean that pauses the animator.

## SDMaterial

This struct is used for data regarding rendering meshes.

color - while technically a Vec3i, only values 0-31 are properly supported.

alpha - while technically an int, only values 0-31 are properly supported.

texture - do NOT set this manually, instead use SetSDMaterialTexture().

backFaceCulling - when set to true, back faces will cull out. This allows for more efficient rendering.

lit - when set to true, obeys the lighting system. When set to false, ignores lighting.

specular - unused.

texOffsX - currently unimplemented

texOffsY - currently unimplemented

texScaleX - currently unimplemented

texScaleY - currently unimplemented

emission - sets emissive color for the material. Currently unimplemented on PC.

## Model

defaultOffset - Vec3, used to restore object positioning to how it was before exporting.

defaultScale - f32, used to restore object scale to how it was before exporting.