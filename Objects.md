This page will document the functions relating to objects and how to use them.

# Functions

ProcessObjects() - used in the main game loop to update the engine state.

AddObjectType() - used to register new object types, to spawn later with CreateObject(). Returns an ID and takes arguments for the Update function, Start function, Collision function, LateUpdate function, and Destroy functions for the object type. All of the arguments are NULLable. All functions except Collision take a single argument, being the pointer to the object. Update is run once per frame. Start is run when an object is first created. Collision is run when an object collides with another, return false to cancel the collision or true to let it proceed. Its first argument should be the pointer to the object, and the second argument should be a pointer to a CollisionHit struct. See the structs section for more info.

Addendum to AddObjectType() - networking functions -
networkCreateSend - argument 1 is object, argument 2 is a void** pointer--set [0] to the pointer to the data you wish to send, argument 3 is an int* pointer--set [0] to the length of the data you wish to send.
networkCreateReceive - argument 1 is object, argument 2 is a void* pointer--this is a pointer to the received data, argument 3 is an int, indicating how much data was received.
networkPacketReceive - argument 1 is object, argument 2 is void* pointer--this is a pointer to the received data, argument 3 is an int, indicating how much data was received, argument 4 is the node of the player sending the packet, argument 5 is the packet type defined by the packet sender.
networked - indicates whether or not the object should be synced by the network. If true, then by default it will not spawn if attempted to be created by a client unless authorized by the server.

CreateObject() - spawns an object in the world. First argument is the type ID, returned by AddObjectType. Second argument is a pointer to a Vec3 position the object will spawn at. Third argument is whether or not to force the object to spawn regardless of network & client status--primarily used by the networking segment of stardust. See: Math section, structs for more information.

DestroyObject() - destroys an object from the world. Argument is Object pointer. Do note that this function will not fully destroy the object until end of frame.

GetObjectsOfType() - Argument 1 is the type ID returned by AddObjectType, argument 2 is a pointer to an array of pointers of Objects, the third argument is the size of the array. Returns how many objects it found. Use this function sparingly, as it's not very fast. Either track objects yourself or cache the results.

GetObjectPtr() - argument 1 is the object to get a pointer to, argument 2 is a pointer to the ObjectPtr to store the output to. See structs section for more information on ObjectPtrs.

FreeObjectPtr() - argument is pointer to ObjectPtr to free the reference to. Note: if you have this allocated on the heap, it does not literally call free() on it.

AddCollisionBetweenLayers() - both arguments are the two layers to add collision between. Layers must be 1-32, inclusive. Layers <=0 and >32 are invalid.

RaycastWorld() - raycasts against all solid objects in the current game state. Argument 1 is a pointer to the Vec3 position it starts at. Argument 2 is a pointer to the Vec3 direction it points at. Argument 3 is the length of the raycast. Argument 4 is the layermask - an unsigned int that each bit corresponds to a layer - to determine what layers to collide with. Argument 5 is a pointer to an f32 value to output the raycasts final length once it hits something, NULLable. Argument 6 is a pointer to a CollisionHit struct to give collision info upon successful hit, NULLable. Returns true if it hits something, it returns false otherwise.

SphereCollisionCheck() - performs a sphere collision check in the world against solid objects. Argument 1 is a pointer to the CollisionSphere (see: collision, structs section). Argument 2 is a layermask for determining what layers to collide with. Argument 3 is an array of CollisionHit structs, for getting output. Argument 4 is the size of argument 3. If argument 4 is 0, it will always return 0. Returns the number of collisions recorded.

# Structs

## Object

contains information regarding objects. Will not document variables used for internal purposes.

position - the objects position, in a Vec3.

rotation - the objects rotation, in a Quaternion.

scale - the objects scale, in a Vec3.

velocity - the objects velocity, in a Vec3. Only applicable if "moves" is set to true.

data - a void ptr unused by the internal systems. Intended for you to place a pointer to custom object data here.

objectType - the type of the object.

mesh - pointer to the objects 3D model. Model ptr. (not to be confused with a Mesh ptr, which is an internal type used by the PC renderer) See: LoadModel (rendering page)

sphereCol - objects sphere collider. CollisionSphere ptr. Unaffected by objects scale.

meshCol - objects mesh collider. MeshCollider ptr. Affected by objects scale. See: MeshColliderFromMesh (collision page)

boxCol - objects box collider. CollisionBox ptr. Unaffected by objects scale.

flags - an unsigned int, not used by the internal systems. Intended for custom use by objects.

solid - indicates whether or not the object should respect collision detection.

moves - indicates whether or not the object should utilize the velocity variable for moving around. Use in conjunction with solid to move around with collision automatically applied.

culled - when set to true, will not render model.

dirtyTransform - set to true to update the models rendering position. This is here because generating matrices is expensive, so you don't want to regenerate them every frame for static objects. Automatically set by objects with moves set to true.

active - set to true to prevent the object from executing Update or LateUpdate.

animator - pointer to the objects animator. Used in conjunction with 3D rendering. See: CreateAnimator (rendering page)

layer - the objects collision layer. Used to determine what it can and can't collide with.



## ObjectPtr

contains a self-NULLing pointer to an object. See: GetObjectPtr, FreeObjectPtr

object - pointer to the object. Is set to NULL if object is destroyed.



## CollisionHit

contains collision information from an intersection.

hitPos - the Vec3 position the intersection occurred at.

normal - the Vec3 normal of the surface the intersection occurred with.

hitObject - pointer to the Object that was hit.

hitTri - the triangle ID that was hit. Only applicable to type COLLIDER_MESH

colliderType - the type of collider that was hit. Valid types are COLLIDER_SPHERE and COLLIDER_MESH.

penetration - the f32 penetration between the two objects. Not applicable to raycasts.