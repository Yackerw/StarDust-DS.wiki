# Functions

This section will cover all the functions for sdcollision.h

MeshColliderFromMesh() - creates a mesh collider from a regular model. Argument is pointer to the model.

DestroyCollisionMesh() - frees a mesh collider from memory entirely. Argument is pointer to the mesh collider.

# Structs

## CollisionSphere

Used for spherical collisions. Unaffected by object scale.

position - pointer to a Vec3. Typically set to &object->position.

radius - f32 size value.

## CollisionBox

Used for box colliders. Unaffected by object scale.

position - pointer to a Vec3. Typically set to &object->position.

extents - a vec3 defining the boxes extents. Ex. a vec3 with values of 0.5,0.5,0.5 will have it extend out on all axes by 0.5 in both directions.

rotation - a quaternion defining the boxes rotation. Typically set to &object->rotation;