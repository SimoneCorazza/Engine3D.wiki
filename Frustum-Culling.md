# Frustum Culling

The frustum culling is an algorithm that can detect the actors (meshes) that are outside of the field of view of the camera. In that way we can avoid rendering them, saving CPU and GPU time.

## Implementation

To implement it we need two thing (apart from the algorithm itself):
* Information about the **camera**
* Information about the **meshes**

Everey `Mesh` has a bounding box that is calculated once the mesh is loaded. Then the `RenderingEngine` uses the `Camera` matrix to calculate the frustum and checks each `Actor` if is contained in the frustum. Then if the actor is in the frustum of the camera then the actor is rendered.