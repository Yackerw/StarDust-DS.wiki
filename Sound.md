# Functions

InitSound() - call this prior to using any sound.

UninitializeAudio() - frees audio resources. Call once you're done with the program.

PlayMusic() - plays a streamed wav file for background music. Argument 1 is the file path. Argument 2 is the offset into the song in samples to start playing at; set to 0 to play from the start.

StopMusic() - stops playing music.

GetMusicPosition() - gets the current offset of the currently playing music, in samples. Returns an int.

UpdateMusicBuffer() - must be called once per frame to update the music.

LoadWav() - loads a wav for sound effect playing. Argument is file path. Returns pointer to SoundEffect struct.

LoadWavAsync() - loads a wav for sound effect playing asynchronously. Argument 1 is file path. Argument 2 is callback once the wav is finished loading, with the following 2 arguments: void* userData, and SoundEffect* sound. sound will be NULL if it fails to load for any given reason. Argument 3 is pointer to userdata to be passed into the callback. Ensure this isn't on the stack. Returns int asynchronous file identifier.

DestroySound() - frees a SoundEffect from memory. Argument is pointer to SoundEffect. Completely free()s it.

PlaySound() - plays a sound effect. Argument is a pointer to a SoundData struct (see structs section). ENSURE THIS STRUCT IS EITHER ON THE HEAP OR IN THE EXECUTABLE, IT WILL NOT WORK IF IT'S ON THE STACK. Returns int identifier for the sound effect.

StopSoundEffect() - stops a sound effect. Argument is int identifier for the sound effect.

SetSoundPan() - sets a sound effects pan (its ratio of left ear to right ear). Argument 1 is identifier for sound effect. Argument 2 is the f32 pan value. 0.0 is completely in the left ear, 1.0 is completely in the right, 0.5 is in the middle.

SetSoundVolume() - sets a sound effects volume. Argument 1 is the identifier for sound effect. Argument 2 is the f32 volume value. 0.0 for silent, 1.0 for full volume.

# Structs

## SoundData

pan - f32 value for pan. 0.0 is completely in the left ear, 1.0 is completely in the right, 0.5 is in the middle.

volume - f32 value for volume. 0.0 is silent, 1.0 is full volume.

pitch - f32 value for pitch. 1.0 is normal pitch/speed.

loop - if true, sound effect will loop instead of playing once.

loopEnd - the last sample before looping.

loopStart - the sample it will loop back to upon looping.

sound - SoundEffect pointer to the sound to play.