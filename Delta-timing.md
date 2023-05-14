# About delta timing

Delta timing is a method to make your game run at the same speed regardless of framerate. Typically this means multiplying values that are added over time by deltaTime, and values that are multiplied over time are multiplied by Pow(value, deltaTime).

# Global variables

deltaTime - this is the delta time for the current frame. f32.

deltaTimeEngine - when this bool is set to true, engine layer things such as movement of objects are automatically delta timed.

# Functions

InitDeltaTime() - initializes delta time for use. Must be called at some point to use delta time properly.

UpdateDeltaTime() - updated the delta time for the current frame. Advised to be called at the start of your main loop.

StartBenchmark() - helper function to benchmark code.

StopBenchmark() - helper function to benchmark code. Returns value in terms of cycles on both DS and PC.